# Part 1.3: Concurrency and Modules

## What you'll learn

- Goroutines: lightweight concurrency compared to JS async/await and Python asyncio
- `context.Context` as the universal cancellation/deadline/value carrier
- `context.WithValue()` for request-scoped data (trace IDs, user identity)
- Channels for goroutine communication
- Signal handling for graceful shutdown
- `sync.RWMutex` for thread-safe shared state
- Go modules: `go.mod`, `go.sum`, `go mod tidy`
- The `internal/` convention for encapsulation
- `cmd/` vs `internal/` project layout
- Package naming and import paths in the monorepo

---

## Goroutines: lightweight concurrency

### The mental model

In JS, you have a single thread with an event loop. `async/await` lets you write
code that looks synchronous but yields to the event loop on I/O. In Python, `asyncio`
is similar but bolted on top of threads.

Go takes a fundamentally different approach: **goroutines** are lightweight threads
managed by the Go runtime. You can have thousands running simultaneously. The Go runtime
multiplexes them onto OS threads (M:N scheduling).

### Starting a goroutine

```go
// Just prefix any function call with "go"
go someFunction()

// Or with an anonymous function (like JS arrow functions)
go func() {
    fmt.Println("I'm running concurrently")
}()
```

From the BFF, the HTTP server starts in a goroutine:

```go
// From: distributions/core-bff/bff/cmd/main.go:L172-187
go func() {
    logger.Info("starting server", "addr", srv.Addr)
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
```

> **JS comparison**
>
> ```javascript
> // In JS, the server already runs in the event loop -- no explicit concurrency needed
> const server = app.listen(4000, () => {
>   console.log("Server started on :4000");
> });
> ```
>
> **Python comparison**
>
> ```python
> # Python asyncio
> import asyncio
>
> async def start_server():
>     server = await asyncio.start_server(handler, '', 4000)
>     async with server:
>         await server.serve_forever()
>
> asyncio.run(start_server())
> ```

### Key differences from async/await

| Feature | JS async/await | Python asyncio | Go goroutines |
|---|---|---|---|
| Creation | Automatic with `async` | `asyncio.create_task()` | `go func()` |
| Waiting | `await` | `await` | Channels or `sync.WaitGroup` |
| Return values | `Promise<T>` | `asyncio.Future` | Channels (no built-in future) |
| Error handling | `try/catch` | `try/except` | Error sent via channel or shared state |
| Cancellation | `AbortController` | `task.cancel()` | `context.Context` |
| Thread safety | Single-threaded (no issue) | GIL (mostly safe) | You must handle it (mutexes, channels) |

The biggest surprise: **goroutines are truly concurrent**. Unlike JS which is
single-threaded, two goroutines can execute simultaneously on different CPU cores.
This means shared state needs protection (mutexes or channels).

---

## context.Context

`context.Context` is Go's Swiss Army knife for request-scoped data. It carries:

1. **Cancellation signals** -- "stop what you're doing, the request was cancelled"
2. **Deadlines** -- "you have 30 seconds to finish"
3. **Values** -- "here's the user identity for this request"

Every function that does I/O or might take a while accepts `ctx context.Context` as
its first parameter. This is a universal convention, not optional.

### Comparison to JS AbortController

```
// ---- JavaScript ----
const controller = new AbortController();
const signal = controller.signal;

setTimeout(() => controller.abort(), 5000);  // cancel after 5s

fetch(url, { signal })
  .then(resp => resp.json())
  .catch(err => {
    if (err.name === 'AbortError') { /* cancelled */ }
  });
```

```go
// ---- Go ----
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

resp, err := http.NewRequestWithContext(ctx, "GET", url, nil)
// If 5 seconds pass, ctx is cancelled and the request fails
```

### context.WithValue() for request-scoped data

The BFF uses `context.WithValue()` to store per-request data that flows through the
middleware chain and into handlers.

**Trace ID injection:**

```go
// From: distributions/core-bff/bff/internal/api/middleware.go:L54-67
func (app *App) EnableTelemetry(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        traceID := uuid.NewString()
        ctx := context.WithValue(r.Context(), constants.TraceIDKey, traceID)

        if app.logger != nil {
            traceLogger := app.logger.With(slog.String("trace_id", traceID))
            ctx = context.WithValue(ctx, constants.TraceLoggerKey, traceLogger)
        }
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

**User identity injection:**

```go
// From: distributions/core-bff/bff/internal/api/middleware_auth.go:L46
ctx := context.WithValue(r.Context(), constants.RequestIdentityKey, identity)
next.ServeHTTP(w, r.WithContext(ctx))
```

**Reading values from context (downstream):**

```go
// From: distributions/core-bff/bff/internal/integrations/kubernetes/factory.go:L91-92
identityVal := ctx.Value(constants.RequestIdentityKey)
if identityVal == nil {
    return nil, fmt.Errorf("missing RequestIdentity in context")
}

identity, ok := identityVal.(*RequestIdentity)
if !ok || identity.Token.Raw() == "" {
    return nil, fmt.Errorf("invalid or missing identity token")
}
```

> **JS comparison**
>
> This is similar to Express middleware setting `req.user`:
>
> ```javascript
> // Express middleware
> app.use((req, res, next) => {
>   req.traceId = uuid();
>   req.user = extractIdentity(req.headers);
>   next();
> });
>
> // Handler
> app.get('/api/foo', (req, res) => {
>   console.log(req.user);  // set by middleware
> });
> ```
>
> **Python comparison**
>
> ```python
> # Flask uses g (global context) or contextvars
> from flask import g
>
> @app.before_request
> def inject_identity():
>     g.user = extract_identity(request.headers)
>     g.trace_id = str(uuid4())
> ```

### The type assertion pattern

When reading from context, you need a **type assertion** because `ctx.Value()` returns
`any` (interface{}):

```go
identity, ok := ctx.Value(constants.RequestIdentityKey).(*RequestIdentity)
if !ok || identity == nil {
    // type assertion failed -- value was nil or wrong type
}
```

The `.(Type)` syntax is Go's type assertion. The two-value form `value, ok := x.(Type)`
is safe -- it returns `false` instead of panicking if the assertion fails.

---

## Channels

Channels are Go's primitive for communication between goroutines. Think of them as
typed, thread-safe queues.

### The probeSemaphore

The BFF uses a channel as a concurrency limiter (semaphore):

```go
// From: distributions/core-bff/bff/internal/api/app.go:L58
probeSemaphore chan struct{}
```

`chan struct{}` is a channel that carries empty values -- it is used purely for
signaling, not data transfer. `struct{}` takes zero bytes of memory.

A semaphore channel limits how many goroutines can run concurrently:

```go
// Acquire: send into the channel (blocks if channel is full)
app.probeSemaphore <- struct{}{}

// Do work...

// Release: receive from the channel (unblocks one waiter)
<-app.probeSemaphore
```

### Signal handling with channels

The BFF uses a channel to wait for OS shutdown signals:

```go
// From: distributions/core-bff/bff/cmd/main.go:L192-211
func awaitShutdown(srv *http.Server, app *api.App, logger *slog.Logger) {
    shutdownCh := make(chan os.Signal, 1)
    signal.Notify(shutdownCh, syscall.SIGINT, syscall.SIGTERM, syscall.SIGHUP)

    <-shutdownCh  // BLOCKS here until a signal arrives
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

Let's trace the flow:

1. `make(chan os.Signal, 1)` creates a buffered channel (capacity 1) for OS signals
2. `signal.Notify(shutdownCh, ...)` tells the OS to send SIGINT/SIGTERM/SIGHUP to this
   channel
3. `<-shutdownCh` **blocks** the goroutine until a signal arrives (Ctrl+C, `kill`, etc.)
4. Once unblocked, perform graceful shutdown: stop accepting new requests, finish
   in-flight requests (30s timeout), clean up resources

> **JS comparison**
>
> ```javascript
> // Node.js process signal handling
> process.on('SIGINT', async () => {
>   console.log('Shutting down...');
>   await server.close();
>   process.exit(0);
> });
> ```
>
> **Python comparison**
>
> ```python
> import signal, sys
>
> def handler(signum, frame):
>     print("Shutting down...")
>     server.close()
>     sys.exit(0)
>
> signal.signal(signal.SIGINT, handler)
> ```

### Channel directions

Channel parameters can be restricted to send-only or receive-only:

```go
func producer(ch chan<- int) { ch <- 42 }      // can only send
func consumer(ch <-chan int) { x := <-ch }      // can only receive
func both(ch chan int) { ch <- 1; <-ch }        // can send and receive
```

This catches bugs at compile time -- a consumer function cannot accidentally write to
a channel it should only read from.

---

## sync.RWMutex

When multiple goroutines access shared state, you need synchronization. Go provides
`sync.Mutex` (exclusive lock) and `sync.RWMutex` (read-write lock).

### When to use what

| Scenario | Tool |
|---|---|
| Single goroutine writes, many read | `sync.RWMutex` |
| Multiple goroutines read and write | `sync.Mutex` |
| Pass data between goroutines | Channels |
| Limit concurrency | Channel semaphore |

### The pattern

The MaaS BFF uses `sync.RWMutex` to protect a URL that can be updated at runtime while
many goroutines read it concurrently:

```go
// Conceptual example (MaaS pattern):
type URLHolder struct {
    mu  sync.RWMutex
    url string
}

func (h *URLHolder) Get() string {
    h.mu.RLock()         // multiple readers allowed simultaneously
    defer h.mu.RUnlock()
    return h.url
}

func (h *URLHolder) Set(newURL string) {
    h.mu.Lock()          // exclusive -- blocks all readers and writers
    defer h.mu.Unlock()
    h.url = newURL
}
```

> **JS comparison**
>
> JavaScript is single-threaded, so you never need mutexes. This is a Go-specific
> concern because goroutines run truly concurrently.
>
> **Python comparison**
>
> ```python
> import threading
>
> class URLHolder:
>     def __init__(self):
>         self._lock = threading.RLock()
>         self._url = ""
>
>     def get(self) -> str:
>         with self._lock:
>             return self._url
>
>     def set(self, url: str):
>         with self._lock:
>             self._url = url
> ```

### defer for cleanup

`defer` schedules a function to run when the enclosing function returns. It is commonly
used for cleanup (closing files, releasing locks, cancelling contexts):

```go
func doWork() {
    mu.Lock()
    defer mu.Unlock()  // Unlock runs when doWork returns, even on panic

    // ... do work while holding the lock ...
}
```

```go
// From: distributions/core-bff/bff/cmd/main.go:L199-200
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()  // cancel runs when awaitShutdown returns
```

> **JS comparison**
>
> `defer` is like a `finally` block, but for individual statements:
>
> ```javascript
> // JS has no direct equivalent. Closest is try/finally:
> const lock = await mutex.acquire();
> try {
>   // do work
> } finally {
>   lock.release();
> }
> ```

---

## Go modules: go.mod and go.sum

### What they are

| File | Purpose | Analogous to |
|---|---|---|
| `go.mod` | Declares module path and dependencies | `package.json` |
| `go.sum` | Checksums for all dependency versions | `package-lock.json` |

### go.mod structure

A `go.mod` file declares the module's import path and its dependencies:

```
module github.com/opendatahub-io/odh-dashboard/distributions/core-bff/bff

go 1.25

require (
    github.com/google/uuid v1.6.0
    github.com/julienschmidt/httprouter v1.3.0
    k8s.io/client-go v0.32.1
    sigs.k8s.io/controller-runtime v0.20.1
)
```

Key differences from `package.json`:

- The module path (`module ...`) is also the import path other Go code uses
- Versions use semantic versioning (`v1.6.0`)
- There is no `devDependencies` vs `dependencies` split -- all dependencies are equal
- Go downloads dependencies to a global cache (`$GOPATH/pkg/mod`), not a local
  `node_modules`

### Essential commands

```bash
# Install dependencies (like npm install)
go mod download

# Add missing and remove unused dependencies (like npm prune)
go mod tidy

# Add a new dependency (like npm install <pkg>)
go get github.com/some/package@v1.2.3

# Update a dependency
go get -u github.com/some/package

# List all dependencies
go list -m all
```

### Multiple Go modules in the monorepo

This repository has **separate** Go modules -- they are not connected through a
workspace like npm packages. Each has its own `go.mod`:

```
dashboard-operator/go.mod               # Kubernetes operator
distributions/core-bff/bff/go.mod       # Core BFF
packages/gen-ai/bff/go.mod              # Gen AI BFF
packages/maas/bff/go.mod                # MaaS BFF
packages/model-registry/bff/go.mod      # Model Registry BFF
packages/automl/bff/go.mod              # AutoML BFF
packages/autorag/bff/go.mod             # AutoRAG BFF
packages/mlflow/bff/go.mod              # MLflow BFF
packages/eval-hub/bff/go.mod            # Eval Hub BFF
```

> **Key insight**: Unlike npm workspaces where packages can import from each other
> through the workspace, these Go modules are fully independent. They do not import
> each other. Code sharing between BFFs happens through shared Go libraries published
> as separate modules (like `odh-platform-utilities`).

---

## The internal/ convention

Go has a built-in encapsulation mechanism: any package path containing the segment
`internal/` can only be imported by code rooted at the parent of `internal/`.

```
distributions/core-bff/bff/
  cmd/main.go                    # CAN import from bff/internal/...
  internal/
    api/app.go                   # CAN import from bff/internal/config/...
    config/config.go
    integrations/kubernetes/     # CAN import from bff/internal/...

packages/gen-ai/bff/
  internal/api/                  # CANNOT import from core-bff/bff/internal/...
                                 # (different module root)
```

This is **enforced by the compiler**, not just convention. If you try to import an
`internal/` package from outside its tree, the build fails.

> **Python comparison**
>
> Python uses `_private` naming as a convention, but nothing prevents importing:
>
> ```python
> # Python -- convention only, not enforced
> from mypackage._internal import _helper  # works, just frowned upon
> ```
>
> **TypeScript comparison**
>
> TypeScript has no built-in equivalent. The closest is:
> - Package `exports` field in `package.json` (Node.js resolution)
> - `@internal` JSDoc tag (TypeScript 4.7+, enforced by `stripInternal`)

---

## cmd/ vs internal/ layout

The standard Go project layout uses two top-level directories:

```
bff/
  cmd/
    main.go              # Entry point -- minimal, wires things together
    helpers.go           # CLI flag helpers
  internal/
    api/                 # HTTP handlers, middleware, routing
      app.go             # App struct, constructor, routes
      middleware.go       # RecoverPanic, CORS, Telemetry
      middleware_auth.go  # Authentication, authorization
      errors.go          # Error response helpers
      helpers.go         # JSON read/write, URL template
      *_handler.go       # Per-endpoint handlers
    config/              # Configuration types
      config.go          # EnvConfig struct
    constants/           # Constants (paths, headers, context keys)
    integrations/        # External service clients
      kubernetes/        # K8s client factory, SAR, identity
      bffclient/         # Inter-BFF communication
      httpclient/        # Generic HTTP client
    repositories/        # Business logic layer
    models/              # Data transfer objects
    mocks/               # Mock implementations
```

### The BFF entry point

The `cmd/main.go` file is deliberately thin. It parses configuration, creates the App,
starts the server, and waits for shutdown:

```go
// From: distributions/core-bff/bff/cmd/main.go:L28-56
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

### The operator entry point

The operator follows the same pattern but with controller-runtime:

```
dashboard-operator/
  cmd/manager/
    main.go              # Entry point -- scheme setup, manager start
  internal/controller/
    dashboard_reconciler.go  # Main reconcile loop
    actions.go               # Manifest rendering, URL extraction
    modules.go               # Module registry, status resolution
    support.go               # Kustomize helpers, image mapping
  api/v1alpha1/
    dashboard_types.go       # CRD type definitions
```

> **Express/FastAPI comparison**
>
> The Go layout is more structured than typical JS/Python projects:
>
> ```
> // Typical Express layout        // Go BFF layout
> src/                              cmd/
>   index.js  (entry point)           main.go  (entry point)
>   routes/                         internal/
>     users.js                        api/
>   middleware/                         users_handler.go
>     auth.js                          middleware_auth.go
>   services/                        integrations/
>     k8s.js                           kubernetes/
>   models/                          models/
>     user.js                          user.go
> ```

---

## Package naming and imports

### Naming conventions

Go packages are named with short, lowercase, single-word names:

```go
package api        // not "apiHandlers" or "httpApi"
package config     // not "configuration"
package kubernetes // not "k8sIntegration"
```

> **Comparison**: In JS you might have `utils/httpHelpers.js` or
> `services/kubernetesService.ts`. Go favors shorter, flatter names.

### Import paths

Import paths are the full module path + package path:

```go
import (
    // Standard library -- no domain prefix
    "context"
    "fmt"
    "log/slog"
    "net/http"

    // Third-party -- domain prefix
    "github.com/google/uuid"
    "github.com/julienschmidt/httprouter"

    // Kubernetes client libraries
    "k8s.io/client-go/dynamic"
    "sigs.k8s.io/controller-runtime/pkg/client"

    // Internal to this module
    "github.com/opendatahub-io/odh-dashboard/distributions/core-bff/bff/internal/api"
    "github.com/opendatahub-io/odh-dashboard/distributions/core-bff/bff/internal/config"
)
```

### Import aliases

When two packages have the same name, use an alias:

```go
import (
    // From: distributions/core-bff/bff/internal/api/middleware_auth.go:L13
    k8s "github.com/opendatahub-io/odh-dashboard/distributions/core-bff/bff/internal/integrations/kubernetes"
)

// Now use k8s.KubernetesClientFactory instead of kubernetes.KubernetesClientFactory
```

```go
import (
    // From: distributions/core-bff/bff/internal/api/errors.go:L8
    k8serrors "k8s.io/apimachinery/pkg/api/errors"
)

// Prevents collision with the standard "errors" package
```

### Import grouping convention

Go imports are grouped (separated by blank lines) in this order:

1. Standard library
2. Third-party packages
3. Internal packages (same module)

`goimports` (run by the linter) enforces this automatically.

### The blank import

Sometimes you import a package only for its `init()` side effects:

```go
import (
    _ "github.com/lib/pq"  // registers PostgreSQL driver
)
```

The `_` tells the compiler "I know I'm not using this package's exports directly."
You will see this in CRD registration:

```go
// From: dashboard-operator/api/v1alpha1/dashboard_types.go:L253-254
func init() {
    SchemeBuilder.Register(&Dashboard{}, &DashboardList{})
}
```

The `init()` function runs automatically when the package is imported.

---

## Configuration: flag + environment variables

The BFF uses Go's `flag` package combined with environment variable fallbacks. This
is a common Go pattern:

```go
// From: distributions/core-bff/bff/cmd/main.go:L62-65
flag.IntVar(&cfg.Port, "port", getEnvAsInt("PORT", 4000), "API server port")
flag.StringVar(&certFile, "cert-file", "", "Path to TLS certificate file")
flag.StringVar(&keyFile, "key-file", "", "Path to TLS key file")
flag.BoolVar(&cfg.MockK8Client, "mock-k8s-client", false, "Use mock Kubernetes client")
```

Each flag has:
1. A pointer to the variable to fill (`&cfg.Port`)
2. The flag name (`"port"`)
3. A default value (`getEnvAsInt("PORT", 4000)` -- env var with fallback)
4. A description for `--help`

> **JS comparison**
>
> ```javascript
> // JS typically uses dotenv + process.env
> const port = parseInt(process.env.PORT || '4000');
>
> // Or a library like yargs/commander
> const argv = yargs
>   .option('port', { type: 'number', default: 4000 })
>   .argv;
> ```
>
> **Python comparison**
>
> ```python
> # Python uses argparse + os.environ
> parser = argparse.ArgumentParser()
> parser.add_argument('--port', type=int,
>                     default=int(os.environ.get('PORT', 4000)))
> ```

---

## Putting it all together: the BFF startup flow

Now that you understand all the pieces, here is how the BFF starts:

```
main()                                          # cmd/main.go:L28
  |
  +-- parseFlags()                              # Parse CLI flags + env vars
  |     returns (EnvConfig, certFile, keyFile)
  |
  +-- slog.New(...)                             # Create structured logger
  |
  +-- api.NewApp(cfg, logger)                   # internal/api/app.go:L70
  |     |
  |     +-- initRootCAs(...)                    # Load TLS CA bundles
  |     +-- initKubernetesClients(cfg, logger)  # Create K8s client factory
  |     |     |                                 # (mock via envtest OR real via kubeconfig)
  |     |     returns (k8sSetupResult, error)
  |     |
  |     +-- initStartupClusterInfo(...)         # Detect platform (OpenShift/XKS)
  |     +-- initBFFClientFactory(...)           # Create inter-BFF client factory
  |     +-- NewOpenAPIHandler(logger)           # Set up Swagger UI
  |     +-- app.initK8sProxy(...)               # K8s API passthrough proxy
  |     +-- app.initModelServingProxy()         # Model serving proxy
  |     |
  |     returns (*App, error)
  |
  +-- newHTTPServer(app, cfg, ...)              # Start HTTP(S) server in goroutine
  |
  +-- awaitShutdown(srv, app, logger)           # Block on OS signals, then clean up
        |
        +-- <-shutdownCh                        # Block until SIGINT/SIGTERM
        +-- srv.Shutdown(ctx)                   # Stop accepting, drain connections
        +-- app.Shutdown()                      # Stop envtest, WebSocket tracker
        +-- os.Exit(0)
```

This flow demonstrates every concept from this section:

- **Goroutines**: The HTTP server runs in a goroutine (`go func() { srv.ListenAndServe() }()`)
- **Channels**: `shutdownCh` receives OS signals
- **Context**: `context.WithTimeout` gives the server 30 seconds to drain
- **defer**: `defer cancel()` cleans up the timeout context
- **Error handling**: Every fallible step checks `if err != nil`
- **internal/**: All business logic lives under `internal/`
- **cmd/**: The entry point is thin -- it just wires dependencies together

---

## Key takeaways

1. **Goroutines are cheap** -- start them freely with `go func()`. They are not OS
   threads.

2. **`context.Context` is mandatory** -- pass it as the first parameter to any function
   that does I/O. It carries cancellation, deadlines, and request-scoped values.

3. **`context.WithValue()` replaces `req.user`** -- middleware stores data in context,
   handlers retrieve it with `ctx.Value()`.

4. **Channels are typed queues** between goroutines. Use `chan struct{}` for signaling,
   `chan T` for data passing.

5. **`defer` is your `finally`** -- use it for cleanup (unlock mutexes, cancel contexts,
   close files). It runs when the function returns, even on panic.

6. **`sync.RWMutex` protects shared state** -- needed because goroutines run truly
   concurrently (unlike JS's single thread).

7. **`go.mod` is `package.json`** -- one per Go module. This monorepo has ~9 independent
   Go modules that do not import each other.

8. **`internal/` is enforced privacy** -- the compiler prevents imports from outside the
   module subtree. This is stronger than Python's `_convention` or TypeScript's lack of
   enforcement.

9. **`cmd/` is thin, `internal/` is thick** -- entry points wire dependencies; all logic
   lives in internal packages.

10. **Package names are short** -- `api`, `config`, `kubernetes`. Use import aliases when
    names collide.

---

## Next

Choose your path:

- **BFF track**: Continue to Part 2.1: HTTP Routing and Handlers
  (`part2-bff-pattern/04-http-routing.md`)
- **Operator track**: Continue to Part 3.1: Kubernetes Client-Go
  (`part3-client-go/07-client-go.md`)
- **Full track**: Continue to Part 2.1: HTTP Routing and Handlers
  (`part2-bff-pattern/04-http-routing.md`)
