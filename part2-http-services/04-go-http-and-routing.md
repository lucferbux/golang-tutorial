# Part 2.4 -- Go HTTP Services and Routing

## What you'll learn

- How Go's `net/http` package provides HTTP primitives (Handler, HandlerFunc, ServeMux)
- How `julienschmidt/httprouter` works as the router for all BFFs in this codebase
- The request lifecycle: ResponseWriter (write to it) vs Request (read from it)
- JSON reading/writing helpers used across every BFF
- Middleware composition -- Go's elegant pattern for wrapping handlers
- Combining API routers with static file servers and proxies
- Server setup with timeouts, TLS, and graceful shutdown
- Structured logging with `log/slog`

## Prerequisites

You should be comfortable with Express.js middleware chains and FastAPI dependency injection. This chapter maps those concepts to their Go equivalents.

---

## 1. Go's net/http package -- the foundation

Unlike Express.js, which is a framework sitting on top of Node's `http` module, Go's standard library `net/http` is powerful enough to build production HTTP servers without any framework at all. Every Go HTTP library -- including the ones used in this codebase -- is built on top of two core interfaces.

### The Handler interface

```go
// This is the entire interface. One method.
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}
```

Anything that implements `ServeHTTP` can handle HTTP requests. This is like Express's `(req, res, next) => {}` but without `next` -- Go handles composition differently (we'll get to middleware).

### HandlerFunc -- the adapter

Writing a full struct just to implement one method is verbose. `HandlerFunc` is a type adapter that turns any function with the right signature into a `Handler`:

```go
type HandlerFunc func(ResponseWriter, *Request)

// HandlerFunc implements Handler by calling itself
func (f HandlerFunc) ServeHTTP(w ResponseWriter, r *Request) {
    f(w, r)
}
```

This is a pattern you'll see throughout Go: a function type that satisfies an interface. In Express terms, it's like being able to pass either a class with a `handle()` method or a plain function -- Go makes both work through the same interface.

### ServeMux -- the built-in router

`http.ServeMux` is Go's built-in request multiplexer (router). It matches URL patterns to handlers:

```go
mux := http.NewServeMux()
mux.HandleFunc("/healthcheck", healthHandler)  // exact match
mux.Handle("/api/", apiRouter)                  // prefix match (trailing /)
mux.Handle("/", staticFileHandler)              // catch-all
```

**Key differences from Express:**
- Patterns with a trailing `/` match that path AND all sub-paths (prefix matching)
- Patterns without a trailing `/` match only that exact path
- No built-in path parameters (no `/users/:id`) -- that's why we use httprouter
- Longest match wins, not first-registered wins

Go 1.22 added method-based routing (`mux.HandleFunc("GET /api/items", handler)`) and path parameters, but this codebase uses `httprouter` which predates that addition.

---

## 2. httprouter -- the router used by all BFFs

Every BFF in this codebase uses `julienschmidt/httprouter` for API routing. It provides path parameters and method-based routing that `ServeMux` historically lacked.

### Express.js comparison

```javascript
// Express.js
app.get('/api/v1/users/:id', (req, res) => {
    const id = req.params.id;
    res.json({ id });
});
```

```go
// Go with httprouter
router.GET("/api/v1/users/:id", func(w http.ResponseWriter, r *http.Request, ps httprouter.Params) {
    id := ps.ByName("id")
    json.NewEncoder(w).Encode(map[string]string{"id": id})
})
```

The key difference is the handler signature. httprouter handlers take three parameters:

```go
func(w http.ResponseWriter, r *http.Request, ps httprouter.Params)
```

Compare to the standard library's two-parameter signature:

```go
func(w http.ResponseWriter, r *http.Request)
```

That extra `ps httprouter.Params` parameter is how you access path parameters. This is different from Express where params are attached to the request object -- in Go, they're a separate argument.

### Route registration in the Core BFF

Look at how the Core BFF sets up its router in `distributions/core-bff/bff/internal/api/routes.go`:

```go
func (app *App) newServiceMux() *http.ServeMux {
    apiRouter := httprouter.New()
    apiRouter.NotFound = http.HandlerFunc(app.notFoundResponse)
    apiRouter.MethodNotAllowed = http.HandlerFunc(app.methodNotAllowedResponse)

    app.registerBaseRoutes(apiRouter)
    app.registerConfigRoutes(apiRouter)
    app.registerConnectionTypeRoutes(apiRouter)
    app.registerModelServingRoutes(apiRouter)

    mux := http.NewServeMux()
    mux.Handle(APIPathPrefix+"/", apiRouter)
    mux.Handle(PathPrefix+APIPathPrefix+"/", http.StripPrefix(PathPrefix, apiRouter))
    // ...
    return mux
}
```

Notice the pattern: `httprouter` handles the API routes with method matching and path params, then gets mounted onto a standard `http.ServeMux` which handles the broader URL space (API prefix, static files, proxies). This layered approach is common in Go -- use specialized routers where you need them, standard mux for the top-level structure.

### Auth wrapping with secureRoute

Route-level auth is applied by wrapping handlers. From `distributions/core-bff/bff/internal/api/middleware_auth.go` (lines 94-103):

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

`secureRoute` takes an `httprouter.Handle` (the three-parameter function) and returns a new one that first validates the token. If auth fails, it writes an error response and returns without calling `next`. This is how Go does what Express does with `next()` -- but instead of calling a callback to continue, you just call the wrapped function directly.

A typical route registration looks like:

```go
apiRouter.GET("/api/v1/cluster-settings",
    app.secureRoute(app.ClusterSettingsHandler))
```

For admin-only routes (lines 108-131):

```go
func (app *App) secureAdminRoute(next httprouter.Handle) httprouter.Handle {
    return func(w http.ResponseWriter, r *http.Request, ps httprouter.Params) {
        username, client, identity, ok := app.resolveRequestAuth(w, r, true)
        if !ok {
            return
        }

        isAdmin, err := client.IsUserAdmin(r.Context(), identity)
        if err != nil {
            app.logger.Warn("admin SAR check failed", slog.Any("error", err))
            app.emitAuditLogWithAdminCheckError(username, r, err)
            app.serverErrorResponse(w, r, fmt.Errorf("failed to evaluate admin status: %w", err))
            return
        }
        if !isAdmin {
            app.emitAuditLog(username, r, true, false)
            app.forbiddenResponse(w, r, fmt.Errorf("insufficient permissions to make this request"))
            return
        }

        app.emitAuditLog(username, r, true, true)
        next(w, r, ps)
    }
}
```

This performs token validation AND a Kubernetes SubjectAccessReview to check admin status. In Express terms, this is like stacking two middleware: `[authenticate, requireAdmin]`.

---

## 3. Request lifecycle: ResponseWriter and Request

Go's HTTP request handling is built around two objects:

### http.ResponseWriter -- you WRITE to it

```go
type ResponseWriter interface {
    Header() http.Header        // Get response headers (call before WriteHeader)
    Write([]byte) (int, error)  // Write body bytes
    WriteHeader(statusCode int) // Set status code (call before Write)
}
```

**Critical ordering rule**: You must call methods in this order: `Header()` -> `WriteHeader()` -> `Write()`. Once you call `Write()`, the status code is implicitly 200. Once you call `WriteHeader()`, headers are locked.

This is different from Express, where you can do `res.status(200).json(data)` and the framework handles ordering. In Go, you manage the order yourself.

### http.Request -- you READ from it

```go
r.Method          // "GET", "POST", etc.
r.URL.Path        // "/api/v1/users/123"
r.URL.Query()     // URL query parameters
r.Header          // HTTP headers
r.Body            // io.ReadCloser -- the request body
r.Context()       // Context for cancellation, deadlines, request-scoped values
r.WithContext()   // Create a new request with a different context
```

The `Context()` is particularly important -- it's how Go passes request-scoped values (like user identity, trace IDs) through the handler chain. More on this in the middleware section.

### Express/FastAPI comparison

| Express.js | FastAPI | Go |
|---|---|---|
| `req.params.id` | `path_param: str` | `ps.ByName("id")` |
| `req.query.page` | `query_param: str` | `r.URL.Query().Get("page")` |
| `req.body` (parsed) | `body: Model` | `json.NewDecoder(r.Body)` |
| `req.headers` | `request.headers` | `r.Header.Get("X-Custom")` |
| `res.status(200).json(data)` | `return data` | `w.WriteHeader(200); json.NewEncoder(w).Encode(data)` |

---

## 4. JSON helpers

Every BFF uses a pair of JSON helper methods on the `App` struct. These are defined in `distributions/core-bff/bff/internal/api/helpers.go`.

### WriteJSON (lines 23-46)

```go
func (app *App) WriteJSON(w http.ResponseWriter, status int, data any, headers http.Header) error {
    js, err := json.Marshal(data)
    if err != nil {
        return err
    }

    js = append(js, '\n')

    for key, value := range headers {
        w.Header()[key] = value
    }

    w.Header().Set(constants.HeaderContentType, constants.ContentTypeJSON)
    w.WriteHeader(status)
    _, err = w.Write(js)
    if err != nil {
        return err
    }

    return nil
}
```

This follows the correct ordering: set headers, set status, write body. The trailing newline (`'\n'`) is a nice touch for curl-friendliness.

In Express, you'd just call `res.json(data)`. In Go, you build this helper once and use it everywhere.

### ReadJSON (lines 48-100)

```go
func (app *App) ReadJSON(w http.ResponseWriter, r *http.Request, dst any) error {
    maxBytes := 1_048_576  // 1MB limit
    r.Body = http.MaxBytesReader(w, r.Body, int64(maxBytes))

    dec := json.NewDecoder(r.Body)
    dec.DisallowUnknownFields()

    err := dec.Decode(dst)
    if err != nil {
        var syntaxError *json.SyntaxError
        var unmarshalTypeError *json.UnmarshalTypeError
        var invalidUnmarshalError *json.InvalidUnmarshalError
        var maxBytesError *http.MaxBytesError

        switch {
        case errors.As(err, &syntaxError):
            return fmt.Errorf("body contains badly-formed JSON (at character %d)", syntaxError.Offset)
        case errors.Is(err, io.ErrUnexpectedEOF):
            return errors.New("body contains badly-formed JSON")
        case errors.As(err, &unmarshalTypeError):
            if unmarshalTypeError.Field != "" {
                return fmt.Errorf("body contains incorrect JSON type for field %q", unmarshalTypeError.Field)
            }
            return fmt.Errorf("body contains incorrect JSON type (at character %d)", unmarshalTypeError.Offset)
        case errors.Is(err, io.EOF):
            return errors.New("body must not be empty")
        case errors.As(err, &maxBytesError):
            return fmt.Errorf("body must not be larger than %d bytes", maxBytesError.Limit)
        case strings.HasPrefix(err.Error(), "json: unknown field "):
            fieldName := strings.TrimPrefix(err.Error(), "json: unknown field ")
            return fmt.Errorf("body contains unknown key %s", fieldName)
        case errors.As(err, &invalidUnmarshalError):
            return err
        default:
            return err
        }
    }

    // Ensure only one JSON value in the body
    err = dec.Decode(&struct{}{})
    if !errors.Is(err, io.EOF) {
        return errors.New("body must only contain a single JSON value")
    }

    return nil
}
```

Several defensive measures here that Express/FastAPI handle automatically:

1. **1MB body limit** via `http.MaxBytesReader` -- prevents memory exhaustion from huge payloads
2. **Unknown field rejection** via `dec.DisallowUnknownFields()` -- like Pydantic's `extra = "forbid"`
3. **Detailed error messages** via the `switch` block -- each JSON parsing failure produces a clear, user-facing message
4. **Single-value enforcement** -- the second `Decode` call ensures the body doesn't contain multiple JSON objects

### The Envelope pattern

The generic `Envelope` type wraps all API responses:

```go
type Envelope[D any, M any] struct {
    Data     D `json:"data"`
    Metadata M `json:"metadata,omitempty"`
}

type None *struct{}
```

Usage: `app.WriteJSON(w, http.StatusOK, Envelope[[]Model, None]{Data: models}, nil)`

This gives every endpoint a consistent response structure. `None` is a nil pointer to an empty struct -- it serializes to nothing, so responses without metadata omit the field entirely.

---

## 5. Middleware composition

Go middleware follows a simple pattern: a function that takes a handler and returns a new handler that wraps it. No framework needed.

### The pattern

```go
func (app *App) SomeMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Do something before
        next.ServeHTTP(w, r)
        // Do something after
    })
}
```

Compare to Express:

```javascript
function someMiddleware(req, res, next) {
    // Do something before
    next();
    // Do something after (but careful -- res might already be sent)
}
```

The key difference: in Go, middleware wraps handlers by returning new handlers. In Express, middleware calls `next()` to pass control forward. Go's approach is more explicit -- you can see the full call chain just by reading the composition.

### Real middleware from the codebase

All middleware lives in `distributions/core-bff/bff/internal/api/middleware.go`.

**RecoverPanic** (lines 18-30) -- catches panics so the server doesn't crash:

```go
func (app *App) RecoverPanic(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                w.Header().Set(constants.HeaderConnection, constants.ConnectionClose)
                app.serverErrorResponse(w, r, fmt.Errorf("%s", err))
                app.logger.Error("Recovered from panic",
                    slog.String("stack_trace", string(debug.Stack())))
            }
        }()

        next.ServeHTTP(w, r)
    })
}
```

The `defer` + `recover()` pattern is Go's equivalent of a try/catch around the entire handler. Setting `Connection: close` tells the client to establish a new connection since the current one may be in a bad state.

**EnableCORS** (lines 32-52) -- conditional CORS using `rs/cors`:

```go
func (app *App) EnableCORS(next http.Handler) http.Handler {
    if len(app.config.AllowedOrigins) == 0 {
        return next  // No CORS needed -- passthrough
    }

    c := cors.New(cors.Options{
        AllowedOrigins:     app.config.AllowedOrigins,
        AllowCredentials:   true,
        AllowedMethods:     []string{"GET", "PUT", "POST", "PATCH", "DELETE"},
        AllowedHeaders:     allowedHeaders,
        Debug:              app.config.LogLevel == slog.LevelDebug,
        OptionsPassthrough: false,
    })

    return c.Handler(next)
}
```

Notice the early return when no origins are configured -- the middleware removes itself from the chain entirely. This is a common Go pattern: conditional middleware that becomes a no-op passthrough when not needed.

**EnableTelemetry** (lines 54-67) -- injects a trace ID via context:

```go
func (app *App) EnableTelemetry(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        traceID := uuid.NewString()
        ctx := context.WithValue(r.Context(), constants.TraceIDKey, traceID)

        if app.logger != nil {
            traceLogger := app.logger.With(slog.String("trace_id", traceID))
            ctx = context.WithValue(ctx, constants.TraceLoggerKey, traceLogger)

            traceLogger.Debug("Incoming HTTP request",
                slog.Any("request", helpers.RequestLogValuer{Request: r}))
        }
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

This shows the context value pattern: `context.WithValue` creates a new context with the trace ID, then `r.WithContext(ctx)` creates a new request with that context. Downstream handlers retrieve the trace ID via `ctx.Value(constants.TraceIDKey)`.

This is Go's equivalent of Express's `req.traceId = uuid()` but type-safe and immutable -- you create new contexts rather than mutating the request.

**AttachNamespace** (lines 69-82) -- extracts a query parameter into context:

```go
func (app *App) AttachNamespace(
    next func(http.ResponseWriter, *http.Request, httprouter.Params),
) httprouter.Handle {
    return func(w http.ResponseWriter, r *http.Request, ps httprouter.Params) {
        namespace := strings.TrimSpace(
            r.URL.Query().Get(string(constants.NamespaceHeaderParameterKey)))
        if namespace == "" {
            app.badRequestResponse(w, r,
                fmt.Errorf("missing required query parameter: %s",
                    constants.NamespaceHeaderParameterKey))
            return
        }

        ctx := context.WithValue(r.Context(),
            constants.NamespaceHeaderParameterKey, namespace)
        r = r.WithContext(ctx)

        next(w, r, ps)
    }
}
```

Note how this middleware operates on the `httprouter.Handle` signature (three parameters) rather than the standard `http.Handler` (two parameters). This is because it wraps route-level handlers that need access to path params.

### Inside-out composition

Middleware composes inside-out. The `publicRoute` helper at `middleware_auth.go` line 176-178 shows the full chain:

```go
func (app *App) publicRoute(next http.Handler) http.Handler {
    return app.RecoverPanic(app.EnableTelemetry(app.EnableCORS(next)))
}
```

Reading inside-out: the request first hits `RecoverPanic`, then `EnableTelemetry`, then `EnableCORS`, then reaches the actual handler.

For authenticated routes, the `newCombinedMux` method in `routes.go` (lines 86-106) shows a longer chain:

```go
authedHandler := app.RecoverPanic(
    app.EnableTelemetry(
        app.EnableCORS(
            app.InjectRequestIdentity(serviceMux))))
```

This adds `InjectRequestIdentity` which extracts the bearer token from headers and places the user identity into the request context.

**Express equivalent:**

```javascript
app.use(recoverPanic);
app.use(enableTelemetry);
app.use(enableCORS);
app.use(injectRequestIdentity);
```

The difference: Express applies middleware in the order you register it (top-down), while Go wraps handlers inside-out. The execution order is the same, but the mental model is different.

---

## 6. Combining API routes with static files and proxies

The `Routes()` method in `routes.go` (lines 23-27) shows how everything fits together:

```go
func (app *App) Routes() http.Handler {
    serviceMux := app.newServiceMux()
    staticHandler := app.newStaticHandler()
    return app.newCombinedMux(serviceMux, staticHandler)
}
```

Three layers:

1. **serviceMux** -- API routes (httprouter) + K8s proxy + WebSocket proxy + model-serving proxy
2. **staticHandler** -- SPA file server with index.html fallback
3. **combinedMux** -- top-level mux that routes traffic to the right layer and applies middleware

### Static file serving with SPA fallback

From `routes.go` (lines 68-82):

```go
func (app *App) newStaticHandler() http.Handler {
    staticDir := http.Dir(app.config.StaticAssetsDir)
    fileServer := http.FileServer(staticDir)
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ctxLogger := helpers.GetContextLoggerFromReq(r)
        if f, err := staticDir.Open(r.URL.Path); err == nil {
            f.Close()
            ctxLogger.Debug("Serving static file", slog.String("path", r.URL.Path))
            fileServer.ServeHTTP(w, r)
            return
        }
        ctxLogger.Debug("Static asset not found, serving index.html",
            slog.String("path", r.URL.Path))
        http.ServeFile(w, r, path.Join(app.config.StaticAssetsDir, "index.html"))
    })
}
```

This implements the classic SPA pattern: try to serve the requested file; if it doesn't exist, serve `index.html` and let the React router handle it. This is what `express.static()` + a catch-all route does in Express.

### The combined mux -- public vs authenticated

From `routes.go` (lines 86-106):

```go
func (app *App) newCombinedMux(serviceMux *http.ServeMux, staticHandler http.Handler) *http.ServeMux {
    authedHandler := app.RecoverPanic(
        app.EnableTelemetry(
            app.EnableCORS(
                app.InjectRequestIdentity(serviceMux))))

    mux := http.NewServeMux()

    // Public routes (no auth)
    app.registerPublicHealthcheckRoute(mux)
    app.registerPublicNIMRoutes(mux)
    app.registerPublicOpenAPIRoutes(mux)
    mux.Handle("/", app.publicRoute(staticHandler))

    // Authenticated routes (token required)
    mux.Handle(APIPathPrefix+"/", authedHandler)
    mux.Handle(PathPrefix+"/", authedHandler)
    mux.Handle(proxy.WssProxyPrefix, authedHandler)

    return mux
}
```

This is the top-level routing decision: health checks, OpenAPI docs, and static files are public; everything under `/api/` requires authentication. The `http.ServeMux` longest-match rule ensures `/api/v1/users` matches the authenticated handler, not the static file handler at `/`.

---

## 7. Server setup -- timeouts and graceful shutdown

### Creating the server

From `distributions/core-bff/bff/cmd/main.go` (lines 162-190):

```go
func newHTTPServer(app *api.App, cfg config.EnvConfig, certFile, keyFile string, logger *slog.Logger) *http.Server {
    srv := &http.Server{
        Addr:         fmt.Sprintf(":%d", cfg.Port),
        Handler:      app.Routes(),
        IdleTimeout:  time.Minute,
        ReadTimeout:  30 * time.Second,
        WriteTimeout: 60 * time.Second,
        ErrorLog:     slog.NewLogLogger(logger.Handler(), slog.LevelError),
    }

    go func() {
        logger.Info("starting server", "addr", srv.Addr,
            "TLS enabled", (certFile != "" && keyFile != ""))
        var err error
        if certFile != "" && keyFile != "" {
            tlsConfig := &tls.Config{
                MinVersion: tls.VersionTLS13,
            }
            srv.TLSConfig = tlsConfig
            err = srv.ListenAndServeTLS(certFile, keyFile)
        } else {
            err = srv.ListenAndServe()
        }
        if err != nil && err != http.ErrServerClosed {
            logger.Error("HTTP server ListenAndServe", "error", err)
        }
    }()

    return srv
}
```

Key points:

- **Timeouts are essential**: Without them, slow clients can hold connections open indefinitely. Express has similar settings via `server.timeout` and `server.keepAliveTimeout`.
- **The server runs in a goroutine**: `ListenAndServe` blocks, so we launch it in `go func()` and return the server handle for shutdown control.
- **TLS is opt-in**: The BFF supports both plain HTTP (local dev) and TLS (production with cert-manager certs).

### Graceful shutdown

From `cmd/main.go` (lines 192-212):

```go
func awaitShutdown(srv *http.Server, app *api.App, logger *slog.Logger) {
    shutdownCh := make(chan os.Signal, 1)
    signal.Notify(shutdownCh, syscall.SIGINT, syscall.SIGTERM, syscall.SIGHUP)

    <-shutdownCh
    logger.Info("shutting down gracefully...")

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := srv.Shutdown(ctx); err != nil {
        logger.Error("server shutdown failed", "error", err)
    }

    if err := app.Shutdown(); err != nil {
        logger.Error("failed to shutdown Kubernetes manager", "error", err)
    }

    logger.Info("server stopped")
    os.Exit(0)
}
```

This is a classic Go pattern:

1. Create a buffered channel for OS signals
2. Register for SIGINT (Ctrl+C), SIGTERM (Kubernetes pod termination), SIGHUP
3. Block on `<-shutdownCh` until a signal arrives
4. `srv.Shutdown(ctx)` stops accepting new connections and waits up to 30 seconds for in-flight requests to complete
5. `app.Shutdown()` cleans up resources (envtest environments, WebSocket trackers, mock processes)

Compare to Express:

```javascript
process.on('SIGTERM', () => {
    server.close(() => { process.exit(0); });
});
```

Go's version is more explicit about the timeout and separates server shutdown from application cleanup.

---

## 8. Structured logging with log/slog

Go 1.21 added `log/slog` to the standard library. It provides structured, leveled logging similar to Python's `logging` module or JS's `pino`/`winston`.

### Setup

From `cmd/main.go`:

```go
logger := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
    Level: cfg.LogLevel,
}))
slog.SetDefault(logger)
```

`TextHandler` produces human-readable output. `JSONHandler` is also available for machine-parseable logs in production.

### Usage throughout the codebase

```go
// Basic info message with key-value pairs
logger.Info("starting server", "addr", srv.Addr)

// Error with structured fields
logger.Error("HTTP server ListenAndServe", "error", err)

// Warning with typed attributes
logger.Warn("dev-mode identity fallback activated",
    slog.String("user", identity.UserID))

// Debug with complex values
app.logger.Debug("Initializing app with config", slog.Any("config", cfg))
```

### Per-request logging via context

The telemetry middleware injects a trace-aware logger into each request's context:

```go
traceLogger := app.logger.With(slog.String("trace_id", traceID))
ctx = context.WithValue(ctx, constants.TraceLoggerKey, traceLogger)
```

Downstream handlers retrieve it:

```go
ctxLogger := helpers.GetContextLoggerFromReq(r)
ctxLogger.Debug("Serving static file", slog.String("path", r.URL.Path))
```

Every log line from that request automatically includes the `trace_id` field, making it easy to correlate logs across a single request's journey.

### Comparison to Express/Python

| Go slog | Express (pino) | Python logging |
|---|---|---|
| `slog.Info("msg", "key", val)` | `logger.info({ key: val }, "msg")` | `logger.info("msg", extra={"key": val})` |
| `slog.With("trace_id", id)` | `logger.child({ traceId: id })` | `LoggerAdapter(logger, {"trace_id": id})` |
| `slog.NewTextHandler(os.Stdout, opts)` | `pino({ level: "info" })` | `logging.basicConfig(level=logging.INFO)` |

The Go approach is more verbose but type-safe -- `slog.String("key", val)` won't compile if `val` isn't a string.

---

## 9. Putting it all together -- the main() function

The entry point at `distributions/core-bff/bff/cmd/main.go` (lines 28-56) ties everything together:

```go
func main() {
    cfg, certFile, keyFile := parseFlags()

    logger := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
        Level: cfg.LogLevel,
    }))

    if cfg.AuthMethod != config.AuthMethodDisabled && cfg.AuthMethod != config.AuthMethodUser {
        logger.Error("invalid auth method", "authMethod", cfg.AuthMethod)
        os.Exit(1)
    }

    slog.SetDefault(logger)

    if cfg.MockK8Client {
        if cleanup := startMockPrometheus(&cfg, logger); cleanup != nil {
            defer cleanup()
        }
    }

    app, err := api.NewApp(cfg, slog.New(logger.Handler()))
    if err != nil {
        logger.Error(err.Error())
        os.Exit(1)
    }

    srv := newHTTPServer(app, cfg, certFile, keyFile, logger)
    awaitShutdown(srv, app, logger)
}
```

The flow:
1. Parse CLI flags and environment variables into a config struct
2. Create a structured logger
3. Validate configuration
4. Start mock services if in test mode
5. Create the `App` (initializes K8s clients, repositories, proxies, OpenAPI handler)
6. Create and start the HTTP server
7. Block until shutdown signal

This is simpler than the equivalent Express setup because Go doesn't have an event loop to start -- the server runs in a goroutine and the main goroutine just waits for signals.

---

## Key takeaways

1. **Go's `net/http` is production-ready out of the box** -- you don't need a framework. The standard library provides Handler, ServeMux, and server management. httprouter adds path params and method routing.

2. **Middleware is just function wrapping** -- a function that takes a handler and returns a handler. Compose inside-out: `RecoverPanic(EnableTelemetry(EnableCORS(handler)))`. No `next()` callback; you call the wrapped handler directly.

3. **Context is your request-scoped state** -- instead of mutating `req.user = ...` like in Express, Go uses `context.WithValue` to create immutable, type-safe request contexts that flow through the handler chain.

4. **JSON helpers are explicit** -- Go doesn't auto-parse request bodies or auto-serialize responses. You build helpers like `ReadJSON`/`WriteJSON` once with proper error handling, body limits, and unknown field rejection.

5. **Server lifecycle is explicit** -- you configure timeouts, start the server in a goroutine, and handle shutdown signals yourself. This gives you full control over graceful shutdown and resource cleanup.

6. **Structured logging is built-in** -- `log/slog` provides leveled, structured logging with context propagation. Per-request loggers include trace IDs automatically.

## Next

[Part 2.5 -- BFF Patterns Deep Dive](./05-bff-patterns-deep-dive.md) explores how these HTTP building blocks compose into the BFF architecture: the App struct as a DI container, the K8s client factory, the 4-tier security model, and inter-BFF communication.
