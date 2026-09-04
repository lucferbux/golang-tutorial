# Part 1.2: Error Handling and Interfaces

## What you'll learn

- Go's error handling philosophy: errors as values, not exceptions
- The `if err != nil {}` pattern and why it exists
- Multi-return values compared to Python tuples and JS destructuring
- Error wrapping with `fmt.Errorf("context: %w", err)` for chain inspection
- Sentinel errors for known conditions (from the operator)
- `errors.As()` for typed error extraction (from the BFF)
- Interfaces: implicit satisfaction and structural typing
- The `KubernetesClientFactory` interface as a real-world example
- Zero values and nil

---

## Error handling philosophy

This is the biggest mental shift from JS/Python. Go has no `try/catch/except`. Errors
are **values** returned from functions, and the caller must explicitly handle them.

### The core pattern

```go
result, err := someFunction()
if err != nil {
    // handle the error
    return fmt.Errorf("context about what we were doing: %w", err)
}
// use result
```

This is not a suggestion or a best practice -- it is the **only** way to handle errors
in Go. There is no `try` keyword, no `catch` block, no `except` clause.

### Comparison with JS and Python

```
// ---- JavaScript ----
try {
    const app = await createApp(config);
    const server = startServer(app);
} catch (err) {
    console.error("Failed to start:", err);
    process.exit(1);
}
```

```
# ---- Python ----
try:
    app = create_app(config)
    server = start_server(app)
except Exception as err:
    logger.error(f"Failed to start: {err}")
    sys.exit(1)
```

```go
// ---- Go ----
app, err := api.NewApp(cfg, logger)
if err != nil {
    logger.Error(err.Error())
    os.Exit(1)
}
srv := newHTTPServer(app, cfg, certFile, keyFile, logger)
```

From the actual BFF entry point:

```go
// From: distributions/core-bff/bff/cmd/main.go:L48-52
app, err := api.NewApp(cfg, slog.New(logger.Handler()))
if err != nil {
    logger.Error(err.Error())
    os.Exit(1)
}
```

### Why no exceptions?

The Go designers believe that exceptions create **invisible control flow**. In JS/Python,
any function call might throw, and the exception might be caught ten stack frames up (or
not at all). In Go, the error path is always visible in the code:

```go
// Every error is visible. You can trace the flow by reading line by line.
k8sResult, err := initKubernetesClients(cfg, logger)
if err != nil {
    return nil, fmt.Errorf("failed to create Kubernetes client: %w", err)
}

ci, resolvedPlatform := initStartupClusterInfo(cfg, k8sResult, logger)
bffFactory := initBFFClientFactory(cfg, rootCAs, logger)

openAPIHandler, err := NewOpenAPIHandler(logger)
if err != nil {
    return nil, fmt.Errorf("failed to initialize OpenAPI handler: %w", err)
}
```

Yes, it is verbose. That is the trade-off: verbosity for explicitness.

---

## Multi-return values

Go functions can return multiple values. The most common pattern is `(result, error)`.

### The pattern

```go
func NewApp(cfg config.EnvConfig, logger *slog.Logger) (*App, error) {
    // success: return the app and nil error
    return app, nil

    // failure: return nil app and the error
    return nil, fmt.Errorf("failed: %w", err)
}
```

> **Python comparison**
>
> Python can return tuples, but does not conventionally use them for errors:
>
> ```python
> # Python -- tuple return (not idiomatic for errors)
> def new_app(cfg, logger):
>     return app, None    # success
>     return None, error  # failure
>
> # Python -- idiomatic (uses exceptions)
> def new_app(cfg, logger):
>     if bad:
>         raise RuntimeError("failed")
>     return app
> ```
>
> **JS comparison**
>
> ```javascript
> // JS has no multi-return. Closest patterns:
> // 1. Throw (idiomatic)
> function newApp(cfg, logger) {
>     if (bad) throw new Error("failed");
>     return app;
> }
>
> // 2. Return object (less common)
> function newApp(cfg, logger) {
>     return { app, error: null };
> }
> ```

### Ignoring return values

Use `_` to explicitly ignore a return value:

```go
// Ignore the error (only do this when you genuinely don't care)
result, _ := someFunction()

// Ignore the result (only care about whether it succeeded)
_, err := someFunction()
```

From the codebase -- ignoring the Shutdown error during cleanup because we are already
handling a different error:

```go
// From: distributions/core-bff/bff/internal/api/app.go:L116
_ = app.Shutdown()
```

---

## Error wrapping

### The problem

When an error propagates up through several function calls, you lose context about
where it originated. Error wrapping adds context at each level.

### fmt.Errorf with %w

The `%w` verb wraps an error, preserving the original for later inspection:

```go
// From: distributions/core-bff/bff/internal/api/app.go:L77
return nil, fmt.Errorf("failed to create Kubernetes client: %w", err)
```

This creates a chain: the new error's message is
`"failed to create Kubernetes client: <original error message>"`, and the original
error is still accessible via `errors.Is()` and `errors.As()`.

### Building an error chain

Watch how errors accumulate context as they propagate through the BFF startup:

```go
// Level 3 (deepest): Kubernetes client creation fails
return result, fmt.Errorf("failed to setup envtest: %w", err)

// Level 2: initKubernetesClients wraps it
return nil, fmt.Errorf("failed to create Kubernetes client: %w", err)

// Level 1: main() logs the full chain
// Output: "failed to create Kubernetes client: failed to setup envtest: <root cause>"
```

> **Python comparison**
>
> ```python
> # Python uses "raise ... from ..." for similar chaining
> try:
>     setup_envtest()
> except Exception as e:
>     raise RuntimeError("failed to create Kubernetes client") from e
> ```
>
> **JS comparison**
>
> ```javascript
> // JS Error.cause (ES2022+) is the closest equivalent
> try {
>     setupEnvtest();
> } catch (err) {
>     throw new Error("failed to create Kubernetes client", { cause: err });
> }
> ```

### errors.Is() -- checking for specific errors

After wrapping, you can check if an error chain contains a specific error:

```go
import "errors"

if errors.Is(err, io.EOF) {
    // err is (or wraps) io.EOF
}

if errors.Is(err, io.ErrUnexpectedEOF) {
    // err is (or wraps) io.ErrUnexpectedEOF
}
```

From the BFF JSON reader:

```go
// From: distributions/core-bff/bff/internal/api/helpers.go:L68-69
case errors.Is(err, io.ErrUnexpectedEOF):
    return errors.New("body contains badly-formed JSON")
```

---

## Sentinel errors

A **sentinel error** is a package-level variable of type `error` that represents a
known condition. The name comes from "sentinel value" -- a special value that signals
a specific situation.

### Operator sentinel errors

The dashboard operator defines four sentinel errors:

```go
// From: dashboard-operator/internal/controller/actions.go:L27-32
var (
    ErrDashboardRouteNotReady = errors.New("dashboard route not yet ready")
    ErrPersesCRDNotFound      = errors.New("PersesDashboard CRD not installed")
    ErrObservabilityDisabled  = errors.New("observability is not enabled")
    ErrPersesServiceRequired  = errors.New("observability is enabled but PersesService is not configured")
)
```

These are used to communicate specific, expected conditions -- not bugs. For example,
the route not being ready yet is a normal transient state during deployment:

```go
// From: dashboard-operator/internal/controller/actions.go:L139
return "", ErrDashboardRouteNotReady
```

The reconciler checks for this sentinel and requeues instead of treating it as a failure:

```go
if errors.Is(err, ErrDashboardRouteNotReady) {
    // Not an error -- just not ready yet. Check again in 10 seconds.
    return ctrl.Result{RequeueAfter: 10 * time.Second}, nil
}
```

> **JS comparison**
>
> ```javascript
> // JS would typically use custom error classes
> class RouteNotReadyError extends Error {
>   constructor() { super("dashboard route not yet ready"); }
> }
>
> // Check with instanceof
> if (err instanceof RouteNotReadyError) { ... }
> ```
>
> **Python comparison**
>
> ```python
> # Python uses custom exception classes
> class RouteNotReadyError(Exception):
>     pass
>
> try:
>     url = extract_dashboard_url(...)
> except RouteNotReadyError:
>     return Result(requeue_after=timedelta(seconds=10))
> ```

### Naming convention

Sentinel errors are always named `Err<Description>` and declared at package level with
`errors.New()`. Never create them inside functions.

---

## errors.As() -- typed error extraction

While `errors.Is()` checks for exact error matches, `errors.As()` extracts a specific
**type** of error from the chain. This is critical for the BFF's Kubernetes error
handling.

### The k8sErrorResponse pattern

```go
// From: distributions/core-bff/bff/internal/api/errors.go:L81-95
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
            Error: ErrorPayload{Code: string(reason), Message: sanitizeK8sReason(reason)},
        }
        app.LogError(r, err)
        app.errorResponse(w, r, httpError)
        return
    }
    app.serverErrorResponse(w, r, err)
}
```

Let's break this down:

1. `var statusErr *k8serrors.StatusError` -- declare a variable of the target type
2. `errors.As(err, &statusErr)` -- try to find a `*k8serrors.StatusError` in the error
   chain. If found, `statusErr` is set to it and the function returns `true`.
3. If found, extract the HTTP status code and reason from the K8s error
4. If not found, fall back to a generic 500 response

### The ReadJSON error handling

The BFF's JSON reader demonstrates both `errors.As()` and `errors.Is()` in a single
switch statement:

```go
// From: distributions/core-bff/bff/internal/api/helpers.go:L58-91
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

    case errors.As(err, &invalidUnmarshalError):
        return err

    default:
        return err
    }
}
```

Notice the pattern:

- `errors.As()` is used when you need to **extract information** from the error (offset,
  field name, limit)
- `errors.Is()` is used when you just need to **identify** the error (EOF,
  ErrUnexpectedEOF)

> **TypeScript comparison**
>
> ```typescript
> // TS would use instanceof in a catch block
> try {
>   JSON.parse(body);
> } catch (err) {
>   if (err instanceof SyntaxError) {
>     return new Error(`badly-formed JSON at ${err.offset}`);
>   }
>   throw err;
> }
> ```
>
> The key difference: Go's `errors.As()` walks the entire **wrapped error chain**,
> while `instanceof` only checks the immediate error.

---

## Interfaces

Go interfaces are the most powerful concept in the language. If you understand
TypeScript interfaces, you are 80% of the way there -- but Go interfaces have one
critical difference.

### Implicit satisfaction (structural typing)

In TypeScript, a class explicitly `implements` an interface. In Go, a type satisfies
an interface **automatically** if it has all the required methods. No `implements`
keyword needed.

```go
// Define an interface
type Writer interface {
    Write(p []byte) (n int, err error)
}

// Any type with a Write method satisfies Writer -- no declaration needed
type MyLogger struct{}

func (l *MyLogger) Write(p []byte) (int, error) {
    fmt.Println(string(p))
    return len(p), nil
}

// MyLogger satisfies Writer automatically. This compiles:
var w Writer = &MyLogger{}
```

> **TypeScript comparison**
>
> ```typescript
> // TS interfaces are also structural, but explicit `implements` is conventional:
> interface Writer {
>   write(p: Uint8Array): number;
> }
>
> class MyLogger implements Writer {
>   write(p: Uint8Array): number { ... }
> }
> ```
>
> Go is closer to TypeScript's structural typing than Java's nominal typing.
> The difference: TS developers still write `implements` even though it is optional.
> Go developers never do (there is no syntax for it).
>
> **Python comparison**
>
> ```python
> # Python Protocol (3.8+) is the closest equivalent
> from typing import Protocol
>
> class Writer(Protocol):
>     def write(self, p: bytes) -> int: ...
>
> class MyLogger:
>     def write(self, p: bytes) -> int:  # Satisfies Writer automatically
>         print(p.decode())
>         return len(p)
> ```

### The KubernetesClientFactory interface

This is a production interface from the BFF that demonstrates the real-world value of
Go interfaces:

```go
// From: distributions/core-bff/bff/internal/integrations/kubernetes/factory.go:L17-21
type KubernetesClientFactory interface {
    GetClient(ctx context.Context) (KubernetesClientInterface, error)
    ExtractRequestIdentity(httpHeader http.Header) (*RequestIdentity, error)
    ValidateRequestIdentity(identity *RequestIdentity) error
}
```

This interface defines **what** a client factory must do, without specifying **how**.
Any struct with these three methods satisfies the interface.

### A concrete implementation

`TokenClientFactory` satisfies `KubernetesClientFactory` by implementing all three
methods:

```go
// From: distributions/core-bff/bff/internal/integrations/kubernetes/factory.go:L39-46
type TokenClientFactory struct {
    Logger                     *slog.Logger
    Header                     string
    Prefix                     string
    NewTokenKubernetesClientFn func(token string, logger *slog.Logger) (KubernetesClientInterface, error)
}
```

The methods (defined later in the file):

```go
// From: factory.go:L58
func (f *TokenClientFactory) ExtractRequestIdentity(httpHeader http.Header) (*RequestIdentity, error) { ... }

// From: factory.go:L77
func (f *TokenClientFactory) ValidateRequestIdentity(identity *RequestIdentity) error { ... }

// From: factory.go:L90
func (f *TokenClientFactory) GetClient(ctx context.Context) (KubernetesClientInterface, error) { ... }
```

There is no `implements KubernetesClientFactory` anywhere. The compiler knows
`TokenClientFactory` satisfies the interface because it has all three methods with the
correct signatures.

### Why interfaces matter: testing and mocking

The factory function returns the interface type, not the concrete type:

```go
// From: factory.go:L49
func NewTokenClientFactory(logger *slog.Logger, cfg config.EnvConfig) KubernetesClientFactory {
    return &TokenClientFactory{
        Logger:                     logger,
        Header:                     cfg.AuthTokenHeader,
        Prefix:                     cfg.AuthTokenPrefix,
        NewTokenKubernetesClientFn: NewTokenKubernetesClient,
    }
}
```

And the `App` struct stores the interface, not the concrete type:

```go
// From: distributions/core-bff/bff/internal/api/app.go:L34
kubernetesClientFactory k8s.KubernetesClientFactory  // interface, not *TokenClientFactory
```

This means tests can substitute a mock implementation without changing any App code:

```go
// In test code:
mockFactory := &MockKubernetesClientFactory{
    // ... configure mock behavior
}
app := &App{
    kubernetesClientFactory: mockFactory,  // same interface, different implementation
}
```

> **JS comparison**
>
> This is the same dependency injection pattern you use in TypeScript:
>
> ```typescript
> interface KubernetesClientFactory {
>   getClient(ctx: Context): Promise<KubernetesClient>;
> }
>
> class App {
>   constructor(private factory: KubernetesClientFactory) {}
> }
>
> // Production:
> new App(new TokenClientFactory(logger, config));
>
> // Test:
> new App(new MockClientFactory());
> ```

### Function fields as DI

Notice the `NewTokenKubernetesClientFn` field in `TokenClientFactory`:

```go
// From: factory.go:L44-45
NewTokenKubernetesClientFn func(token string, logger *slog.Logger) (KubernetesClientInterface, error)
```

This is a function stored as a struct field -- a common Go pattern for dependency
injection at the function level. In production, it points to
`NewTokenKubernetesClient`. In tests, it can point to a mock function.

> **JS/Python comparison**
>
> ```javascript
> // JS -- function as constructor parameter
> class TokenClientFactory {
>   constructor(logger, config, createClientFn = defaultCreateClient) {
>     this.createClientFn = createClientFn;
>   }
> }
> ```

---

## The error interface

Go's `error` is itself an interface with a single method:

```go
// Built into the language:
type error interface {
    Error() string
}
```

Any type with an `Error() string` method is an error. This is why custom error types
work seamlessly:

```go
// From: distributions/core-bff/bff/internal/api/errors.go:L13-22
type HTTPError struct {
    StatusCode int          `json:"-"`
    Error      ErrorPayload `json:"error"`
}

type ErrorPayload struct {
    Code    string `json:"code"`
    Message string `json:"message"`
}
```

Note: `HTTPError` is not itself an `error` (it does not have an `Error() string`
method). It is a **data structure** for HTTP error responses. The BFF uses both the
`error` interface (for internal error propagation) and `HTTPError` (for HTTP response
serialization) -- they serve different purposes.

---

## Zero values and nil

Every type in Go has a **zero value** -- the value it holds when declared without
initialization. This replaces the `undefined`/`null`/`None` confusion you know from
JS/Python.

### Zero value table

| Type | Zero value | Usable? |
|---|---|---|
| `int`, `float64` | `0`, `0.0` | Yes |
| `string` | `""` (empty string) | Yes |
| `bool` | `false` | Yes |
| `*T` (pointer) | `nil` | No -- dereferencing panics |
| `[]T` (slice) | `nil` | Yes -- `len()` returns 0, `append()` works |
| `map[K]V` | `nil` | Reads return zero value; **writes panic** |
| `interface` | `nil` | Calling methods panics |
| `error` | `nil` | Means "no error" (success) |

### The nil-as-success pattern

In Go, `nil` error means success. This is the most fundamental convention:

```go
func (app *App) Shutdown() error {
    // ...
    if app.testEnv == nil {
        return nil   // nil error = success = "nothing went wrong"
    }
    return app.testEnv.Stop()   // may return nil (success) or an error
}
```

### nil map gotcha

This is the single most common Go bug for newcomers:

```go
var m map[string]int   // m is nil
x := m["key"]          // OK! Returns zero value (0)
m["key"] = 42          // PANIC: assignment to entry in nil map
```

Always initialize maps before writing:

```go
m := make(map[string]int)  // now safe to write
m["key"] = 42              // OK
```

The codebase initializes maps in constructors:

```go
// From: dashboard-operator/internal/controller/modules.go:L82
result := make(map[string]v1alpha1.ModuleStatus, len(moduleRegistry))
```

---

## Common interface patterns in the codebase

### The empty interface: `any`

`any` is an alias for `interface{}` (the interface with zero methods). Every type
satisfies it. Use it when you genuinely don't know the type:

```go
// From: distributions/core-bff/bff/internal/api/helpers.go:L23
func (app *App) WriteJSON(w http.ResponseWriter, status int, data any, headers http.Header) error {
    js, err := json.Marshal(data)
    // ...
}
```

This accepts any type for `data` -- similar to TypeScript's `unknown` or Python's
`Any`.

### The io.Reader and io.Writer interfaces

These are Go's most pervasive interfaces. Every file, network connection, HTTP body,
and buffer satisfies them:

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}
```

The HTTP request body (`r.Body`) is an `io.ReadCloser` (Reader + Closer). The response
writer (`w`) is an `http.ResponseWriter` (Writer + header methods).

### The http.Handler interface

The most important interface for BFF work:

```go
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}
```

Every middleware in the BFF works with this interface. The `http.HandlerFunc` type
adapter lets you use a plain function as a Handler:

```go
// From: distributions/core-bff/bff/internal/api/middleware.go:L18-30
func (app *App) RecoverPanic(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                w.Header().Set(constants.HeaderConnection, constants.ConnectionClose)
                app.serverErrorResponse(w, r, fmt.Errorf("%s", err))
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

---

## The sanitizeK8sReason security pattern

One more important pattern from the BFF that combines error handling with security:

```go
// From: distributions/core-bff/bff/internal/api/errors.go:L97-120
func sanitizeK8sReason(reason metav1.StatusReason) string {
    switch reason {
    case metav1.StatusReasonNotFound:
        return "the requested resource could not be found"
    case metav1.StatusReasonAlreadyExists:
        return "the resource already exists"
    case metav1.StatusReasonConflict:
        return "the resource was modified by another request"
    case metav1.StatusReasonForbidden:
        return "insufficient permissions for this operation"
    case metav1.StatusReasonUnauthorized:
        return "authentication required"
    // ... more cases
    default:
        return "the server encountered an error processing your request"
    }
}
```

This function deliberately replaces raw Kubernetes error messages with safe,
user-friendly text. The comments on lines 77-80 of `errors.go` explain why:

> The client-facing message is derived from the Reason, not the raw Status.Message,
> to avoid leaking resource names, RBAC details, or service account identifiers.

This is a security pattern: never leak internal details through error messages.

---

## Key takeaways

1. **Errors are values, not exceptions.** Every function that can fail returns `error`
   as its last return value. The caller checks with `if err != nil`.

2. **Wrap errors with `%w`** to build context chains:
   `fmt.Errorf("what I was doing: %w", err)`

3. **`errors.Is()` checks identity** -- "is this error (or any error it wraps) equal
   to this sentinel?"

4. **`errors.As()` extracts type** -- "is there a `*StatusError` somewhere in this
   chain? If so, give it to me."

5. **Sentinel errors** (`var ErrX = errors.New(...)`) represent known, expected
   conditions -- not bugs.

6. **Interfaces are implicit.** A type satisfies an interface by having the right
   methods. No `implements` keyword.

7. **Program to interfaces, not implementations.** Store `KubernetesClientFactory`
   (interface), not `*TokenClientFactory` (struct). This enables testing and
   future flexibility.

8. **`nil` means success** for errors, but **`nil` is dangerous** for pointers, maps,
   and interfaces. Always initialize before use.

9. **The `error` type is itself an interface** -- any type with `Error() string`
   is an error.

---

## Next

[Part 1.3: Concurrency and Modules](03-concurrency-and-modules.md)
