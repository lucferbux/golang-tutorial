# Part 2.5 -- BFF Patterns Deep Dive

## What you'll learn

- Why BFFs exist in this architecture and how they fit between React and Kubernetes
- The `App` struct pattern as a dependency injection container, compared across three BFFs
- How the K8s client factory creates per-user clients from bearer tokens
- The 4-tier security model: public, secure, admin, platform-gated
- Handler file conventions and the repository layer
- Inter-BFF communication via the bffclient package
- Error handling with K8s reason sanitization
- Testing patterns across BFFs: standard testing vs Ginkgo/Gomega
- The 3-stage Dockerfile that produces a ~30MB distroless image

## Prerequisites

You should have read Part 2.4 (Go HTTP and Routing). This chapter assumes familiarity with `httprouter`, middleware composition, and the JSON helpers.

---

## 1. Why BFFs exist

The architecture follows this flow:

```
React Frontend --> Go BFF --> Kubernetes API Server
                         \--> External Services (LlamaStack, NeMo, MaaS API, MLflow, Prometheus)
```

The BFF (Backend-for-Frontend) exists because the React frontend cannot talk directly to the Kubernetes API. The BFF handles:

1. **Authentication** -- extracts bearer tokens from HTTP headers, validates them against K8s
2. **Authorization** -- performs SubjectAccessReview (SAR) checks to enforce RBAC
3. **API translation** -- converts K8s resource CRUD into REST endpoints the frontend understands
4. **Security boundary** -- sanitizes K8s error messages to prevent leaking internal details
5. **Client management** -- creates per-user K8s clients so each request operates with the user's permissions
6. **Aggregation** -- combines data from multiple K8s resources and external services into single API responses

In Express.js terms, the BFF is like a dedicated API server that sits between your React app and your database/services. In Python terms, it's like a FastAPI backend that wraps your ORM calls and handles auth middleware.

---

## 2. The App struct -- central DI container

Every BFF has an `App` struct that holds all dependencies. This is Go's version of dependency injection -- no framework, just a struct with fields. Compare it to Express where you'd attach services to `app.locals` or use a DI container like `awilix`.

### Core BFF App

From `distributions/core-bff/bff/internal/api/app.go` (lines 31-59):

```go
type App struct {
    config                  config.EnvConfig
    logger                  *slog.Logger
    kubernetesClientFactory k8s.KubernetesClientFactory
    repositories            *repositories.Repositories
    testEnv                 *envtest.Environment      // used only in mock mode
    rootCAs                 *x509.CertPool
    bffClientFactory        bffclient.BFFClientFactory
    openAPI                 *OpenAPIHandler
    clusterInfo             clusterInfo
    k8sProxy                http.Handler
    wsTracker               *proxy.ConnectionTracker
    wsProxy                 http.Handler
    modelServingProxy       http.Handler
    devFallbackToken        string
    probeSemaphore          chan struct{}
}
```

The Core BFF is the "hub" -- it handles dashboard-level concerns like cluster settings, connection types, namespaces, user management, and serves as a gateway for K8s API proxy, WebSocket proxy, model-serving proxy, and inter-BFF communication with other module BFFs.

### Gen AI BFF App

From `packages/gen-ai/bff/internal/api/app.go` (lines 64-85):

```go
type App struct {
    config                  config.EnvConfig
    logger                  *slog.Logger
    repositories            *repositories.Repositories
    openAPI                 *OpenAPIHandler
    kubernetesClientFactory k8s.KubernetesClientFactory
    llamaStackClientFactory llamastack.LlamaStackClientFactory
    nemoClientFactory       nemopkg.NemoClientFactory
    mcpClientFactory        mcp.MCPClientFactory
    mlflowClientFactory     mlflowpkg.MLflowClientFactory
    mlflowExternalURL       string
    nemoGuardrailsURL       string
    bffClientFactory        bffclient.BFFClientFactory
    httpClient              *http.Client
    dashboardNamespace      string
    memoryStore             cache.MemoryStore
    rootCAs                 *x509.CertPool
    clusterDomain           string
    fileUploadJobTracker    *services.FileUploadJobTracker
    cleanupFuncs            []func()
}
```

The Gen AI BFF is feature-rich -- it adds client factories for LlamaStack, NeMo (guardrails), MCP (model context protocol), and MLflow. It also has inter-BFF communication to call the MaaS BFF for model and token management. The `cleanupFuncs` slice is a shutdown hook pattern: mock processes (envtest, MLflow server) register their cleanup functions during initialization, and `Shutdown()` calls them in reverse order.

### MaaS BFF App

From `packages/maas/bff/internal/api/app.go` (lines 62-76):

```go
type App struct {
    config                  config.EnvConfig
    logger                  *slog.Logger
    kubernetesClientFactory k8s.KubernetesClientFactory
    repositories            *repositories.Repositories
    testEnv                 *envtest.Environment
    maasFakeServer          *httptest.Server
    rootCAs                 *x509.CertPool
    maasApiURL              *helper.MaasApiURLHolder
    discoveryCancel         context.CancelFunc
}
```

The MaaS BFF is leaner -- it focuses on the MaaS API integration. The `MaasApiURLHolder` is interesting: it's a thread-safe URL holder that gets populated either from config or from a background discovery retry loop. If the MaaS API isn't available at startup, the BFF starts in "degraded mode" and keeps retrying in a background goroutine:

```go
if startDiscoveryRetry {
    discoveryCtx, cancel := context.WithCancel(context.Background())
    discoveryCancel = cancel
    app.discoveryCancel = discoveryCancel
    helper.StartMaasApiDiscoveryLoop(
        discoveryCtx, cfg, logger, rootCAs, maasApiURL,
        app.wireMaasApiURL, nil,
    )
}
```

### Pattern comparison

| Aspect | Express.js | FastAPI | Go BFF |
|---|---|---|---|
| DI container | `app.locals` / awilix | `Depends()` | `App` struct fields |
| Initialization | `app.use()` in order | Lifespan events | `NewApp()` constructor |
| Cleanup | `process.on('exit')` | Lifespan shutdown | `app.Shutdown()` method |
| Config | `dotenv` / `config` pkg | Pydantic Settings | `flag` + env vars |
| Middleware state | Closure over shared vars | Middleware deps | Method on `App` receiver |

The key insight: in Go, the `App` struct IS the DI container. Methods on `App` (handlers, middleware) access dependencies through the receiver `app.logger`, `app.kubernetesClientFactory`, etc. No injection framework needed.

---

## 3. K8s client factory -- per-user clients from bearer tokens

This is the most important pattern to understand. In Express, you might have a single database pool that all requests share. In this codebase, each user gets their own K8s client created from their bearer token, so every K8s operation runs with that user's RBAC permissions.

### The interface

From `distributions/core-bff/bff/internal/integrations/kubernetes/factory.go` (lines 17-21):

```go
type KubernetesClientFactory interface {
    GetClient(ctx context.Context) (KubernetesClientInterface, error)
    ExtractRequestIdentity(httpHeader http.Header) (*RequestIdentity, error)
    ValidateRequestIdentity(identity *RequestIdentity) error
}
```

Three responsibilities:
1. **ExtractRequestIdentity** -- pulls the token from HTTP headers (called by `InjectRequestIdentity` middleware)
2. **ValidateRequestIdentity** -- checks the identity has required fields
3. **GetClient** -- creates a K8s client from the identity stored in context (called by handlers)

### The TokenClientFactory implementation

From `factory.go` (lines 38-46, 90-106):

```go
type TokenClientFactory struct {
    Logger *slog.Logger
    Header string
    Prefix string
    NewTokenKubernetesClientFn func(token string, logger *slog.Logger) (KubernetesClientInterface, error)
}
```

The `NewTokenKubernetesClientFn` field is a function reference -- this allows tests to inject mock client creation functions. In production, it points to `NewTokenKubernetesClient` which creates a real K8s client from a bearer token.

`GetClient` extracts the identity from context and creates a per-request client:

```go
func (f *TokenClientFactory) GetClient(ctx context.Context) (KubernetesClientInterface, error) {
    identityVal := ctx.Value(constants.RequestIdentityKey)
    if identityVal == nil {
        return nil, fmt.Errorf("missing RequestIdentity in context")
    }

    identity, ok := identityVal.(*RequestIdentity)
    if !ok || identity.Token.Raw() == "" {
        return nil, fmt.Errorf("invalid or missing identity token")
    }

    if identity.DevFallback {
        return NewKubeconfigKubernetesClient(f.Logger)
    }

    return f.NewTokenKubernetesClientFn(identity.Token.Raw(), f.Logger)
}
```

The flow:
1. `InjectRequestIdentity` middleware extracts the token from the `x-forwarded-access-token` header
2. It stores a `RequestIdentity` in the request context
3. When a handler needs to talk to K8s, it calls `app.kubernetesClientFactory.GetClient(ctx)`
4. The factory reads the identity from context and creates a K8s client configured with that user's token
5. All K8s operations through that client run as that user

In dev mode (`DevFallback: true`), it falls back to using the local kubeconfig instead of the token -- this lets you develop without running behind an auth proxy.

### Express equivalent

```javascript
// Express: single shared pool
const pool = new Pool(connectionString);
app.use((req, res, next) => {
    req.db = pool;  // Same pool for everyone
    next();
});

// Go BFF: per-user client
// Each user gets their own K8s client with their permissions
```

This is a fundamental architectural difference. In most web apps, the backend has elevated permissions and uses its own credentials. In the BFF pattern, the backend impersonates the user -- if the user can't access a namespace in K8s, the BFF can't access it on their behalf either.

---

## 4. The 4-tier security model

The Core BFF defines four security tiers in `distributions/core-bff/bff/internal/api/middleware_auth.go`. Each route uses exactly one tier.

### Tier 1: publicRoute (line 176-178)

```go
func (app *App) publicRoute(next http.Handler) http.Handler {
    return app.RecoverPanic(app.EnableTelemetry(app.EnableCORS(next)))
}
```

No auth at all. Used for: health checks, OpenAPI docs, static file serving. The handler still gets panic recovery and telemetry (trace IDs), but no identity extraction.

### Tier 2: secureRoute (lines 94-103)

```go
func (app *App) secureRoute(next httprouter.Handle) httprouter.Handle {
    return func(w http.ResponseWriter, r *http.Request, ps httprouter.Params) {
        username, _, _, ok := app.resolveRequestAuth(w, r, false)
        if !ok {
            return
        }

        app.emitAuditLog(username, r, false, false)
        next(w, r, ps)
    }
}
```

Validates the bearer token and resolves the username via `SelfSubjectReview`. Returns 401 if invalid. This is the default for most API endpoints.

### Tier 3: secureAdminRoute (lines 108-131)

```go
func (app *App) secureAdminRoute(next httprouter.Handle) httprouter.Handle {
    return func(w http.ResponseWriter, r *http.Request, ps httprouter.Params) {
        username, client, identity, ok := app.resolveRequestAuth(w, r, true)
        if !ok {
            return
        }

        isAdmin, err := client.IsUserAdmin(r.Context(), identity)
        if err != nil {
            app.serverErrorResponse(w, r, fmt.Errorf("failed to evaluate admin status: %w", err))
            return
        }
        if !isAdmin {
            app.forbiddenResponse(w, r, fmt.Errorf("insufficient permissions to make this request"))
            return
        }

        app.emitAuditLog(username, r, true, true)
        next(w, r, ps)
    }
}
```

Validates the token AND checks admin status via a `SubjectAccessReview`. Returns 401 for bad tokens, 403 for non-admins. Used for operations that modify cluster-wide resources.

### Tier 4: requirePlatform (lines 137-145)

```go
func (app *App) requirePlatform(platform config.PlatformType, next httprouter.Handle) httprouter.Handle {
    return func(w http.ResponseWriter, r *http.Request, ps httprouter.Params) {
        if app.config.PlatformType != platform {
            app.notFoundResponse(w, r)
            return
        }
        next(w, r, ps)
    }
}
```

Gates routes by platform type (OpenShift vs XKS/vanilla Kubernetes). Returns 404 for routes that don't exist on the current platform. Composes with other tiers:

```go
apiRouter.GET(path, app.secureRoute(app.requirePlatform(config.PlatformOpenShift, handler)))
```

### Security tier summary

| Tier | Auth | RBAC Check | Use Case |
|---|---|---|---|
| `publicRoute` | None | None | Health, docs, static files |
| `secureRoute` | Token validation | None | Most API endpoints |
| `secureAdminRoute` | Token + SAR | IsUserAdmin | Admin-only operations |
| `requirePlatform` | Composable | N/A | Platform-specific routes |

---

## 5. Handler file conventions

Each BFF organizes handlers by domain entity, with one `*_handler.go` file per entity. The Core BFF has these handler files:

```
distributions/core-bff/bff/internal/api/
    allowed_users_handler.go
    cluster_settings_handler.go
    components_handler.go
    config_handler.go
    connection_test_handler.go
    connection_type_handler.go
    dashboard_config_handler.go
    healthcheck_handler.go
    namespace_mutation_handler.go
    namespaces_handler.go
    nim_integration_handler.go
    nim_serving_handler.go
    openapi_handler.go
    prometheus_handler.go
    serving_runtime_handler.go
    status_handler.go
    user_handler.go
```

Each handler is a method on `App`:

```go
// In cluster_settings_handler.go
func (app *App) ClusterSettingsHandler(w http.ResponseWriter, r *http.Request, ps httprouter.Params) {
    // 1. Extract parameters (namespace from context, path params from ps)
    // 2. Get K8s client from factory
    // 3. Call repository method
    // 4. Write JSON response or error
}
```

### The repository layer

Business logic is separated from HTTP concerns into the repository layer. The Core BFF's repository directory has ~20 files covering auth, cluster settings, components, connection types, dashboard config, namespaces, NIM, Prometheus, serving runtimes, status, and users:

```
distributions/core-bff/bff/internal/repositories/
    auth.go
    cluster_settings.go
    components.go
    connection_type.go
    dashboard_config.go
    health_check.go
    namespace.go
    nim.go
    prometheus.go
    serving_runtime.go
    status.go
    user.go
    repositories.go          # Aggregates all repositories
    helpers.go               # Shared utilities
```

The `repositories.go` file aggregates all repositories into a single struct that gets injected into `App`:

```go
repos := repositories.NewRepositories(repositories.RepositoriesConfig{
    Platform:    resolvedPlatform,
    SADynClient: k8sResult.saDynClient,
    SAClientset: k8sResult.saClientset,
    Namespace:   cfg.Namespace,
    // ...
})
```

This separation means handlers stay thin -- they extract HTTP parameters, call a repository method, and format the response. The repository handles K8s client calls, business logic, and data transformation.

---

## 6. Inter-BFF communication

BFFs don't just talk to K8s -- they also talk to each other. The Gen AI BFF calls the MaaS BFF for model catalog and token management. The Core BFF can call any module BFF.

### The bffclient package

From `distributions/core-bff/bff/internal/integrations/bffclient/`:

```
bffclient/
    client.go          # HTTPBFFClient implementation
    config.go          # Service discovery configuration
    errors.go          # Typed error types
    factory.go         # BFFClientFactory interface + implementations
    middleware.go      # Request middleware for client attachment
    bffmocks/          # Mock implementations for testing
```

The `BFFClientInterface` defines the contract:

```go
type BFFClientInterface interface {
    Call(ctx context.Context, method, path string, body any, response any) error
    IsAvailable(ctx context.Context) bool
    GetBaseURL() string
    GetTarget() BFFTarget
}
```

### The HTTPBFFClient

The real implementation uses standard HTTP with JSON serialization:

```go
func (c *HTTPBFFClient) Call(ctx context.Context, method, path string, body any, response any) error {
    req, err := c.buildRequest(ctx, method, path, body)
    if err != nil {
        return err
    }

    statusCode, respBody, err := c.executeRequest(req)
    if err != nil {
        return err
    }

    if statusCode >= 400 {
        return c.handleErrorResponse(statusCode, respBody)
    }

    if response != nil && len(respBody) > 0 {
        if err := json.Unmarshal(respBody, response); err != nil {
            return NewInvalidResponseError(c.target, ...)
        }
    }

    return nil
}
```

Key design decisions:
- **Token forwarding**: The user's auth token is forwarded to the target BFF via the `x-forwarded-access-token` header, maintaining user identity across BFF calls
- **Service discovery via K8s DNS**: In production, BFFs find each other using K8s service names (e.g., `maas-ui.opendatahub.svc.cluster.local:8243`)
- **TLS with custom CA bundles**: Inter-BFF calls use the same root CA pool for TLS verification
- **Typed errors**: Connection failures, auth errors, and server errors each have their own error type for proper handling

### Factory pattern

The `BFFClientFactory` creates clients based on configuration:

```go
// In production
bffFactory = bffclient.NewRealClientFactory(bffConfig, rootCAs, cfg.InsecureSkipVerify, logger)

// In testing
bffFactory = bffmocks.NewMockClientFactory(logger)
```

The Gen AI BFF shows how service configuration overrides work:

```go
if maasConfig := bffConfig.GetServiceConfig(bffclient.BFFTargetMaaS); maasConfig != nil {
    if cfg.BFFMaaSServiceName != "" {
        maasConfig.ServiceName = cfg.BFFMaaSServiceName
    }
    if cfg.BFFMaaSServicePort > 0 {
        maasConfig.Port = cfg.BFFMaaSServicePort
    }
    maasConfig.TLSEnabled = cfg.BFFMaaSTLSEnabled
    maasConfig.DevOverrideURL = cfg.BFFMaaSDevURL
}
```

This lets you override service discovery for local development (use `localhost:8243` instead of the K8s service name).

---

## 7. Error handling patterns

### The HTTPError envelope

From `distributions/core-bff/bff/internal/api/errors.go` (lines 13-22):

```go
type HTTPError struct {
    StatusCode int          `json:"-"`
    Error      ErrorPayload `json:"error"`
}

type ErrorPayload struct {
    Code    string `json:"code"`
    Message string `json:"message"`
}
```

The `StatusCode` has `json:"-"` so it's not serialized in the response body -- it's only used to set the HTTP status code. The client sees:

```json
{
    "error": {
        "code": "NOT_FOUND",
        "message": "the requested resource could not be found"
    }
}
```

### K8s error sanitization

From `errors.go` (lines 81-120):

```go
func (app *App) k8sErrorResponse(w http.ResponseWriter, r *http.Request, err error) {
    var statusErr *k8serrors.StatusError
    if errors.As(err, &statusErr) {
        code := int(statusErr.Status().Code)
        if code == 0 {
            code = http.StatusInternalServerError
        }
        reason := statusErr.Status().Reason
        httpError := &HTTPError{
            StatusCode: code,
            Error: ErrorPayload{
                Code:    string(reason),
                Message: sanitizeK8sReason(reason),
            },
        }
        app.LogError(r, err)
        app.errorResponse(w, r, httpError)
        return
    }
    app.serverErrorResponse(w, r, err)
}

func sanitizeK8sReason(reason metav1.StatusReason) string {
    switch reason {
    case metav1.StatusReasonNotFound:
        return "the requested resource could not be found"
    case metav1.StatusReasonForbidden:
        return "insufficient permissions for this operation"
    case metav1.StatusReasonUnauthorized:
        return "authentication required"
    // ... other reasons
    default:
        return "the server encountered an error processing your request"
    }
}
```

This is critical for security. K8s error messages often contain internal details like:

```
configmaps "odh-dashboard-config" is forbidden: User "system:serviceaccount:..." cannot get resource "configmaps" in API group "" in the namespace "opendatahub"
```

The `sanitizeK8sReason` function replaces these with generic, user-safe messages. The original error is still logged server-side for debugging.

### Error response helpers

Each error type has its own response method:

```go
app.badRequestResponse(w, r, err)     // 400
app.unauthorizedResponse(w, r, err)   // 401
app.forbiddenResponse(w, r, err)      // 403
app.notFoundResponse(w, r)            // 404
app.serverErrorResponse(w, r, err)    // 500
```

Note that `unauthorizedResponse` intentionally does NOT include the error details in the response body -- it always returns `"Access unauthorized"` to avoid leaking information about why auth failed.

---

## 8. Testing patterns

This codebase has two different testing philosophies across its BFFs.

### Core BFF: standard testing + testify

The Core BFF uses Go's built-in `testing` package with `testify` assertions and `httptest`:

```go
func TestClusterSettingsHandler(t *testing.T) {
    tests := []struct {
        name       string
        setup      func(*App)
        wantStatus int
        wantBody   string
    }{
        {
            name: "returns cluster settings",
            setup: func(app *App) { /* configure mocks */ },
            wantStatus: http.StatusOK,
        },
        // more test cases...
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            app := newTestApp(t)
            if tt.setup != nil {
                tt.setup(app)
            }

            req := httptest.NewRequest(http.MethodGet, "/api/v1/cluster-settings", nil)
            rec := httptest.NewRecorder()

            app.ClusterSettingsHandler(rec, req, nil)

            assert.Equal(t, tt.wantStatus, rec.Code)
        })
    }
}
```

Key patterns:
- **Table-driven tests**: Each test case is a struct in a slice
- **httptest.NewRecorder**: Captures the HTTP response without a real server
- **httptest.NewRequest**: Creates a request without a real connection
- **TestMain with envtest**: Integration tests use `envtest.Environment` for a real K8s API server

### Gen AI BFF: Ginkgo/Gomega BDD-style

The Gen AI BFF uses Ginkgo (BDD test framework) and Gomega (matcher library):

```go
var _ = Describe("Models Handler", func() {
    var (
        app *App
        rec *httptest.ResponseRecorder
    )

    BeforeEach(func() {
        app = newTestApp()
        rec = httptest.NewRecorder()
    })

    Context("when listing models", func() {
        It("returns models from LlamaStack", func() {
            req := httptest.NewRequest(http.MethodGet, "/api/v1/models", nil)
            app.LlamaStackModelsHandler(rec, req, nil)

            Expect(rec.Code).To(Equal(http.StatusOK))
        })
    })
})
```

The Gen AI BFF uses `BeforeSuite` with `envtest` to start a real K8s API server, plus mock LlamaStack/NeMo/MCP processes. The `cleanupFuncs` pattern in the `App` struct manages shutdown of all these mock processes.

### MaaS BFF: Ginkgo + interface-based mocking

The MaaS BFF also uses Ginkgo/Gomega but takes a different approach to mocking. Instead of `envtest`, it uses interface-based repository mocks:

```go
// Production
subscriptionsRepo = repositories.NewSubscriptionsRepository(logger, k8sFactory, namespace)

// Test
subscriptionsRepo = repositories.NewMockSubscriptionsRepository(logger)
```

Each repository has a mock implementation that returns canned data. This is faster than `envtest` (no real K8s API server) but less realistic.

### Testing summary

| BFF | Framework | K8s Mocking | External Services |
|---|---|---|---|
| Core | `testing` + testify | envtest | Mock HTTP servers |
| Gen AI | Ginkgo/Gomega | envtest + mock processes | Mock factories per service |
| MaaS | Ginkgo/Gomega | Interface-based mocks | httptest fake servers |

---

## 9. The 3-stage Dockerfile

From `distributions/core-bff/Dockerfile`:

```dockerfile
# Stage 1: Build the React frontend
FROM ${NODE_BASE_IMAGE} AS ui-builder
WORKDIR /usr/src/app
COPY ${UI_SOURCE_CODE} /usr/src/app
RUN npm cache clean --force
RUN npm ci --omit=optional
RUN npm run build:prod

# Stage 2: Build the Go BFF binary
FROM ${GOLANG_BASE_IMAGE} AS bff-builder
WORKDIR /usr/src/app
COPY ${BFF_SOURCE_CODE}/go.mod ${BFF_SOURCE_CODE}/go.sum ./
RUN go mod download
COPY ${BFF_SOURCE_CODE}/cmd/ cmd/
COPY ${BFF_SOURCE_CODE}/internal/ internal/
COPY ${BFF_SOURCE_CODE}/openapi/ openapi/
RUN CGO_ENABLED=0 GOOS=${TARGETOS:-linux} GOARCH=${TARGETARCH} go build -a -o bff ./cmd

# Stage 3: Minimal runtime image
FROM ${DISTROLESS_BASE_IMAGE}
WORKDIR /
COPY --from=bff-builder /usr/src/app/bff ./
COPY --from=bff-builder /usr/src/app/openapi/ ./openapi/
COPY --from=ui-builder /usr/src/app/dist ./static/
USER 65532:65532
EXPOSE 8080
ENTRYPOINT ["/bff"]
```

Three stages, each serving a specific purpose:

### Stage 1: Node.js frontend build (~1GB, discarded)

Installs npm dependencies, builds the React app with Webpack. The `dist/` directory (compiled JS/CSS/HTML) is the only artifact carried forward.

### Stage 2: Go binary build (~800MB, discarded)

Downloads Go dependencies, compiles the BFF into a single static binary. Key flags:
- `CGO_ENABLED=0` -- produces a fully static binary with no C library dependencies
- `GOOS=${TARGETOS:-linux}` -- cross-compile for the target OS
- `GOARCH=${TARGETARCH}` -- cross-compile for the target architecture (amd64, arm64)

The `go mod download` layer is cached separately from the `COPY` + `go build` layers, so dependency downloads are cached unless `go.mod`/`go.sum` change.

### Stage 3: Distroless runtime (~30-50MB total)

Uses `gcr.io/distroless/static:nonroot` -- a minimal container image with no shell, no package manager, no OS utilities. Contains only:
- The Go binary (`/bff`)
- The OpenAPI spec files (`/openapi/`)
- The compiled frontend assets (`/static/`)
- CA certificates (from the distroless base)

The `USER 65532:65532` directive runs the process as the `nonroot` user for security.

### Size comparison

| Image Type | Approximate Size |
|---|---|
| Full Node.js + Go image | ~1.5 GB |
| Alpine-based runtime | ~100-150 MB |
| Distroless runtime | ~30-50 MB |
| The Go binary alone | ~20-30 MB |

The distroless approach eliminates the entire OS attack surface. There's no `sh`, no `apt-get`, no `curl` -- if an attacker compromises the process, there are no tools to escalate with.

---

## 10. How it all fits together

Here's the complete request flow through the Core BFF:

```
1. Client sends:  GET /api/v1/cluster-settings
                  x-forwarded-access-token: <bearer-token>

2. newCombinedMux routes /api/* to authedHandler

3. Middleware chain (inside-out):
   RecoverPanic     -- catches panics
   EnableTelemetry  -- generates trace ID, creates per-request logger
   EnableCORS       -- handles CORS headers
   InjectRequestIdentity  -- extracts token, stores identity in context

4. newServiceMux routes /api/v1/* to httprouter

5. httprouter matches GET /api/v1/cluster-settings to:
   app.secureRoute(app.ClusterSettingsHandler)

6. secureRoute:
   - Calls resolveRequestAuth()
   - Extracts identity from context
   - Creates K8s client via factory.GetClient(ctx)
   - Validates token via client.GetUser() (SelfSubjectReview)
   - Emits audit log
   - Calls ClusterSettingsHandler

7. ClusterSettingsHandler:
   - Gets K8s client from factory
   - Calls repository method (which calls K8s API)
   - Writes JSON response via app.WriteJSON()

8. Response: 200 OK
   {"data": {...}, "metadata": null}
```

---

## Key takeaways

1. **The App struct IS your DI container** -- no framework needed. All dependencies are fields, all handlers are methods. `NewApp()` wires everything, `Shutdown()` tears it down.

2. **Per-user K8s clients enforce RBAC at the BFF level** -- the `KubernetesClientFactory` creates a client from each user's bearer token. The BFF never has more K8s permissions than the user making the request.

3. **Four security tiers, one per route** -- `publicRoute` (no auth), `secureRoute` (token validation), `secureAdminRoute` (token + SAR admin check), `requirePlatform` (platform gating). Compose them: `secureRoute(requirePlatform(OpenShift, handler))`.

4. **Handlers are thin, repositories are thick** -- handlers extract HTTP parameters and call repositories. Repositories contain the business logic and K8s client calls. This separation makes both easier to test.

5. **Inter-BFF communication preserves user identity** -- the `bffclient` package forwards the user's token to downstream BFFs, maintaining RBAC enforcement across the entire call chain.

6. **Error sanitization prevents information leakage** -- K8s errors contain internal details (service account names, namespace paths). The `sanitizeK8sReason` function replaces them with generic messages while preserving the original error in server logs.

7. **Distroless containers minimize attack surface** -- the 3-stage Dockerfile produces a ~30MB image with no shell, no package manager, and no OS utilities.

## Next

[Part 3.6 -- Kubernetes for Go Developers](../part3-kubernetes-concepts/06-kubernetes-for-go-developers.md) covers the K8s concepts you need to work with the operator and BFFs: CRDs with kubebuilder markers, RBAC, finalizers, Server-Side Apply, and the two different K8s client libraries used in this codebase.
