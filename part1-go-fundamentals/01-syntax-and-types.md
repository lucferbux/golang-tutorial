# Part 1.1: Syntax and Types

## What you'll learn

- How Go variable declarations (`var`, `:=`, `const`) compare to JS `let`/`const` and
  Python assignments
- Go's basic types and how they map to JS/Python equivalents
- Structs as Go's replacement for classes -- with a real example from the BFF
- Pointers (`*`, `&`) and why Go needs them
- Slices and maps -- Go's dynamic collections
- Type aliases and named types for domain modeling
- Struct embedding as Go's composition mechanism (instead of inheritance)
- Generics in Go -- simpler than you think

---

## Variable declarations

Go has three ways to declare variables. If you know JS, the mapping is intuitive.

### The comparison

```
// ---- JavaScript ----              // ---- Go ----
let count = 0;                       var count int = 0      // explicit type
let name = "dashboard";              var name = "dashboard"  // type inferred
const version = "1.0.0";             const version = "1.0.0"

// Short declaration (most common in Go)
// No JS equivalent -- closest is `let`
                                     count := 0             // := declares AND assigns
                                     name := "dashboard"    // type inferred from value
```

```
# ---- Python ----                   // ---- Go ----
count = 0                            count := 0
name = "dashboard"                   name := "dashboard"
VERSION = "1.0.0"  # convention      const VERSION = "1.0.0"  # enforced by compiler
```

### Key differences from JS/Python

| Feature | JS/Python | Go |
|---|---|---|
| Type required? | No (dynamic) | Sometimes -- inferred with `:=` and `var x = ...` |
| Reassignment | `let` yes, `const` no / Python always | `var` and `:=` yes, `const` no |
| Unused variables | Allowed | **Compiler error** -- Go refuses to compile |
| Zero values | `undefined` / `None` | Every type has a zero value (`0`, `""`, `false`, `nil`) |
| Block scoping | `let`/`const` are block-scoped | Same -- `{}` blocks create scope |

### The unused variable rule

This is the single most surprising thing for JS/Python developers:

```go
func example() {
    x := 42   // COMPILER ERROR: x declared and not used
}
```

Go treats unused variables as bugs. This catches dead code at compile time. If you need
to ignore a value, use the blank identifier `_`:

```go
result, _ := someFunction()  // explicitly ignore the second return value
```

### Const blocks

Go uses `const` blocks to group related constants. You will see this pattern throughout
the codebase:

```go
// From: distributions/core-bff/bff/internal/api/app.go:L25-28
const (
    Version = "1.0.0"
)
```

Constants in Go are truly compile-time values -- they cannot be computed at runtime
(unlike JS `const` which just prevents reassignment).

---

## Basic types

### Type mapping

| Go type | JS equivalent | Python equivalent | Zero value | Notes |
|---|---|---|---|---|
| `string` | `string` | `str` | `""` | Immutable, UTF-8 |
| `int` | `number` | `int` | `0` | Platform-dependent size (32 or 64 bit) |
| `int32` | `number` | `int` | `0` | Exactly 32 bits |
| `int64` | `BigInt` | `int` | `0` | Exactly 64 bits |
| `float64` | `number` | `float` | `0.0` | IEEE 754 double |
| `bool` | `boolean` | `bool` | `false` | |
| `byte` | `number` (0-255) | `int` (0-255) | `0` | Alias for `uint8` |
| `[]byte` | `Uint8Array` | `bytes` | `nil` | Byte slice |
| `error` | `Error` | `Exception` | `nil` | Interface, not a class |

### Why sized integers matter

In JS, `number` is always a 64-bit float. Python's `int` is arbitrary precision. Go
makes you choose:

```go
// From: dashboard-operator/internal/controller/modules.go:L16
Port int32   // Kubernetes uses int32 for ports -- Go matches the K8s API types exactly

// From: distributions/core-bff/bff/internal/api/helpers.go:L50
maxBytes := 1_048_576  // int literal, type inferred as int
```

When interfacing with Kubernetes APIs, you will use `int32` and `int64` because that is
what the K8s Go types require. Inside your own code, plain `int` is usually fine.

### String formatting

Go uses `fmt.Sprintf` instead of template literals or f-strings:

```
// JS:     `Hello ${name}, port ${port}`
// Python: f"Hello {name}, port {port}"
// Go:     fmt.Sprintf("Hello %s, port %d", name, port)
```

Format verbs: `%s` string, `%d` integer, `%v` any value, `%w` error (for wrapping --
covered in Part 1.2).

---

## Structs: Go's replacement for classes

Go has no classes. Instead, it uses **structs** (data) + **methods** (functions attached
to a struct) + **interfaces** (behavioral contracts). This is closer to how TypeScript
interfaces work than Python classes.

### The App struct -- a real example

This is the central struct of the Core BFF. It holds all application state and
dependencies, similar to an Express `app` object or a FastAPI application instance.

```go
// From: distributions/core-bff/bff/internal/api/app.go:L31-59
type App struct {
    config                  config.EnvConfig
    logger                  *slog.Logger
    kubernetesClientFactory k8s.KubernetesClientFactory
    repositories            *repositories.Repositories
    testEnv                 *envtest.Environment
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

> **JS/Python comparison**
>
> ```javascript
> // JavaScript -- you would write this as a class
> class App {
>   constructor(config, logger, k8sFactory) {
>     this.config = config;
>     this.logger = logger;
>     this.k8sFactory = k8sFactory;
>   }
> }
> ```
>
> ```python
> # Python -- similar pattern
> class App:
>     def __init__(self, config, logger, k8s_factory):
>         self.config = config
>         self.logger = logger
>         self.k8s_factory = k8s_factory
> ```

Notice that all fields in the `App` struct start with **lowercase letters**. This is
Go's visibility system:

- **Lowercase** = unexported (like `private` in JS/TS, or `_private` in Python)
- **Uppercase** = exported (like `export` in JS, or public in Python)

This applies to struct fields, functions, types, constants -- everything.

### Constructor functions

Go has no `constructor` keyword. By convention, you write a function named `New<Type>`
that returns a pointer to the struct:

```go
// From: distributions/core-bff/bff/internal/api/app.go:L70
func NewApp(cfg config.EnvConfig, logger *slog.Logger) (*App, error) {
    // ... initialization logic ...
    app := &App{
        config:                  cfg,
        logger:                  logger,
        kubernetesClientFactory: k8sResult.factory,
        // ... more fields ...
    }
    return app, nil
}
```

> **JS/Python comparison**
>
> The `(*App, error)` return type is Go's way of saying "this constructor can fail."
> In JS you would `throw` from the constructor. In Python you would `raise`. In Go,
> the caller checks the error:
>
> ```go
> app, err := api.NewApp(cfg, logger)
> if err != nil {
>     logger.Error(err.Error())
>     os.Exit(1)
> }
> ```

### Methods

Methods are functions with a **receiver** -- the struct instance they operate on:

```go
// From: distributions/core-bff/bff/internal/api/app.go:L177-187
func (app *App) Shutdown() error {
    app.logger.Info("shutting down app...")
    if app.wsTracker != nil {
        app.wsTracker.Stop()
    }
    if app.testEnv == nil {
        return nil
    }
    app.logger.Info("shutting env test...")
    return app.testEnv.Stop()
}
```

The `(app *App)` part is the receiver. Think of it as Go's version of `this` or `self`:

```
// JS:     class App { shutdown() { this.logger.info(...) } }
// Python: class App: def shutdown(self): self.logger.info(...)
// Go:     func (app *App) Shutdown() error { app.logger.Info(...) }
```

The receiver name is conventionally a short abbreviation of the type (`app` for `App`,
`r` for `DashboardReconciler`, `f` for `TokenClientFactory`).

---

## Pointers

Pointers are the concept that trips up JS/Python developers the most. Here is the
minimum you need to know.

### What is a pointer?

A pointer holds the **memory address** of a value, not the value itself. Two operators:

- `&x` -- "address of x" -- creates a pointer to x
- `*p` -- "value at p" -- follows the pointer to get/set the value

```go
x := 42
p := &x    // p is a *int (pointer to int), holds the address of x
fmt.Println(*p)  // 42 -- follow the pointer to read x
*p = 100         // change x through the pointer
fmt.Println(x)   // 100
```

### Why Go uses pointers

In JS and Python, objects are always passed by reference. In Go, structs are passed
**by value** (copied) unless you use a pointer. Pointers serve two purposes:

1. **Mutability**: A method that modifies the struct needs a pointer receiver
2. **Efficiency**: Copying a large struct on every function call is wasteful

```go
// Pointer receiver -- can modify the struct, no copy made
func (app *App) Shutdown() error { ... }

// Value receiver -- gets a COPY, cannot modify the original
func (s ModuleStatus) String() string { ... }
```

**Rule of thumb**: Almost all methods in this codebase use pointer receivers (`*App`,
`*DashboardReconciler`). Use pointer receivers unless you have a specific reason not to.

### Reading pointer types in the codebase

When you see `*slog.Logger` in a struct field or function parameter, read it as
"pointer to slog.Logger":

```go
// From: distributions/core-bff/bff/internal/api/app.go:L33
logger *slog.Logger   // This field holds a pointer to a Logger, not a copy
```

The `&` operator creates the pointer when constructing:

```go
// From: distributions/core-bff/bff/cmd/main.go:L48
app, err := api.NewApp(cfg, slog.New(logger.Handler()))
// NewApp receives a *slog.Logger -- slog.New returns a *slog.Logger already
```

### nil pointers

A pointer that points to nothing is `nil`. Dereferencing a nil pointer causes a panic
(like a NullPointerException). Always check before dereferencing:

```go
if app.testEnv == nil {
    return nil  // safe -- don't try to call .Stop() on nil
}
return app.testEnv.Stop()
```

---

## Slices and maps

### Slices (dynamic arrays)

Go slices are like JS arrays or Python lists, but typed:

```go
// Declaration and initialization
names := []string{"alice", "bob", "carol"}   // literal
counts := make([]int, 0, 10)                 // empty with capacity 10
var empty []string                           // nil slice (zero value)

// Operations
names = append(names, "dave")    // like JS push() or Python append()
first := names[0]                // indexing
sub := names[1:3]                // slicing (like Python)
length := len(names)             // like JS .length or Python len()
```

A real example from the codebase -- building a sorted list from a map:

```go
// From: dashboard-operator/internal/controller/modules.go:L238-247
func ModuleNames() []string {
    names := make([]string, 0, len(moduleRegistry))
    for name := range moduleRegistry {
        names = append(names, name)
    }
    sort.Strings(names)
    return names
}
```

### Maps (dictionaries/objects)

Go maps are like JS objects/Maps or Python dicts, but strongly typed:

```go
// Declaration
ages := map[string]int{"alice": 30, "bob": 25}  // literal
scores := make(map[string]float64)               // empty map
var empty map[string]int                         // nil map (reads OK, writes panic!)

// Operations
ages["carol"] = 28              // set
age := ages["alice"]            // get (returns zero value if missing)
age, ok := ages["dave"]         // "comma ok" idiom -- ok is false if missing
delete(ages, "bob")             // remove

// Iteration (order is NOT guaranteed -- unlike Python 3.7+ dicts)
for key, value := range ages {
    fmt.Printf("%s is %d\n", key, value)
}
```

The module registry is the most important map in the operator:

```go
// From: dashboard-operator/internal/controller/modules.go:L24-71
var moduleRegistry = map[string]ModuleDefinition{
    "modelRegistry": {
        Name: "modelRegistry", ContainerName: "model-registry-ui", Port: 8043,
        ImageEnvVar:           "RELATED_IMAGE_ODH_MOD_ARCH_MODEL_REGISTRY_IMAGE",
        RequiredDSCComponents: []string{"modelregistry"},
        ManifestSlug:          "model-registry",
    },
    "genAi": {
        Name: "genAi", ContainerName: "gen-ai-ui", Port: 8143,
        ImageEnvVar:  "RELATED_IMAGE_ODH_MOD_ARCH_GEN_AI_IMAGE",
        ManifestSlug: "gen-ai",
    },
    // ... 6 more modules
}
```

> **JS comparison**
>
> This is conceptually similar to:
> ```javascript
> const moduleRegistry = new Map([
>   ["modelRegistry", { name: "modelRegistry", containerName: "model-registry-ui", port: 8043 }],
>   ["genAi", { name: "genAi", containerName: "gen-ai-ui", port: 8143 }],
> ]);
> ```

### The "comma ok" idiom

This pattern is everywhere in Go and has no direct JS/Python equivalent:

```go
// Check if a key exists in a map
if override, ok := spec.Modules[name]; ok && override.State == v1alpha1.ModuleDisabled {
    // key exists AND module is disabled
}

// Compare to JS:
// if (spec.modules.has(name) && spec.modules.get(name).state === "Disabled")

// Compare to Python:
// if name in spec.modules and spec.modules[name].state == "Disabled":
```

The second return value (`ok`) is a `bool` that tells you whether the key was found.
Without it, you cannot distinguish "key not found" from "key found with zero value."

---

## Type aliases and named types

Go lets you create new types from existing ones. This is used extensively for
domain modeling -- especially for "enum-like" constants.

### Named string types (Go's enums)

Go has no `enum` keyword. Instead, you define a named type and a set of constants:

```go
// From: dashboard-operator/api/v1alpha1/dashboard_types.go:L16-21
type ModuleOverrideState string

const (
    ModuleEnabled  ModuleOverrideState = "Enabled"
    ModuleDisabled ModuleOverrideState = "Disabled"
)
```

```go
// From: dashboard-operator/api/v1alpha1/dashboard_types.go:L24-31
type ModulePhase string

const (
    ModulePhaseDeployed    ModulePhase = "Deployed"
    ModulePhaseNotDeployed ModulePhase = "NotDeployed"
    ModulePhaseDegraded    ModulePhase = "Degraded"
    ModulePhaseDisabled    ModulePhase = "Disabled"
)
```

```go
// From: dashboard-operator/api/v1alpha1/dashboard_types.go:L34-39
type DeploymentMode string

const (
    DeploymentModeSidecar    DeploymentMode = "Sidecar"
    DeploymentModeStandalone DeploymentMode = "Standalone"
)
```

> **TypeScript comparison**
>
> ```typescript
> // These Go type definitions are similar to:
> type ModulePhase = "Deployed" | "NotDeployed" | "Degraded" | "Disabled";
>
> // Or the enum version:
> enum ModulePhase {
>   Deployed = "Deployed",
>   NotDeployed = "NotDeployed",
>   Degraded = "Degraded",
>   Disabled = "Disabled",
> }
> ```
>
> **Python comparison**
>
> ```python
> from enum import Enum
> class ModulePhase(str, Enum):
>     DEPLOYED = "Deployed"
>     NOT_DEPLOYED = "NotDeployed"
>     DEGRADED = "Degraded"
>     DISABLED = "Disabled"
> ```

The advantage of Go's approach: `ModulePhase` is a distinct type from `string`. You
cannot accidentally pass a random string where a `ModulePhase` is expected:

```go
var phase ModulePhase = "Deployed"            // OK
var phase ModulePhase = ModulePhaseDeployed   // Better -- uses the constant
var phase ModulePhase = "typo"                // Compiles but will fail validation
```

### Struct tags

Struct fields can have **tags** -- metadata strings that tools read at runtime. The most
common is `json:` for JSON serialization:

```go
// From: dashboard-operator/api/v1alpha1/dashboard_types.go:L131-144
type ModuleStatus struct {
    Phase              ModulePhase `json:"phase"`
    Reason             string      `json:"reason,omitempty"`
    Message            string      `json:"message,omitempty"`
    LastTransitionTime metav1.Time `json:"lastTransitionTime,omitempty"`
}
```

> **JS/Python comparison**
>
> Struct tags serve a similar purpose to:
> - TypeScript: Decorators like `@JsonProperty("phase")` in class-transformer
> - Python: `dataclasses.field(metadata=...)` or Pydantic `Field(alias="phase")`
>
> The `omitempty` option is like `JSON.stringify` skipping `undefined` fields, or
> Pydantic's `exclude_none=True`.

---

## Struct embedding (composition over inheritance)

Go has no inheritance. Instead, it uses **embedding** -- including one struct inside
another. The embedded struct's fields and methods are "promoted" to the outer struct.

### The DashboardReconciler

```go
// From: dashboard-operator/internal/controller/dashboard_reconciler.go:L81-88
type DashboardReconciler struct {
    client.Client                    // EMBEDDED -- promotes .Get(), .List(), .Update(), etc.
    Scheme                *runtime.Scheme
    ManifestsBasePath     string
    Platform              cluster.Platform
    Namespace             string
    ApplicationsNamespace string
}
```

Because `client.Client` is embedded (no field name, just the type), you can call its
methods directly on the reconciler:

```go
// These are equivalent:
r.Get(ctx, key, obj)           // promoted method from embedded client.Client
r.Client.Get(ctx, key, obj)    // explicit access to the embedded field
```

> **JS/Python comparison**
>
> This is closest to composition with delegation, which you would write manually:
>
> ```javascript
> // JavaScript -- you would have to manually delegate
> class DashboardReconciler {
>   constructor(client) {
>     this.client = client;
>   }
>   // No automatic promotion -- you would wrap each method:
>   get(ctx, key, obj) { return this.client.get(ctx, key, obj); }
>   list(ctx, list) { return this.client.list(ctx, list); }
> }
> ```
>
> Go does this delegation automatically through embedding.

### The DashboardStatus embedding

Status types embed shared types from the platform utilities library:

```go
// From: dashboard-operator/api/v1alpha1/dashboard_types.go:L184-201
type DashboardStatus struct {
    common.Status                 `json:",inline"`    // embeds phase, conditions, observedGeneration
    common.ComponentReleaseStatus `json:",inline"`    // embeds version, release info
    URL                           string              `json:"url,omitempty"`
    ModuleStatuses                map[string]ModuleStatus `json:"moduleStatuses,omitempty"`
    Distribution                  *Distribution       `json:"distribution,omitempty"`
}
```

The `json:",inline"` tag tells the JSON serializer to flatten the embedded struct's
fields into the parent, rather than nesting them. This is how Kubernetes CRD types
compose shared status fields.

---

## Generics

Go added generics in Go 1.18. They are used sparingly in this codebase -- much less
than in TypeScript. The BFF has one clean example.

### The Envelope type

```go
// From: distributions/core-bff/bff/internal/api/helpers.go:L14-21
type Envelope[D any, M any] struct {
    Data     D `json:"data"`
    Metadata M `json:"metadata,omitempty"`
}

type None *struct{}
```

This is a generic response wrapper. `D` is the data type, `M` is the metadata type.
`None` is a type alias for "no metadata" (a pointer to an empty struct).

> **TypeScript comparison**
>
> ```typescript
> interface Envelope<D, M = null> {
>   data: D;
>   metadata?: M;
> }
>
> // Usage:
> const response: Envelope<User[]> = { data: users };
> const response: Envelope<User[], PaginationMeta> = { data: users, metadata: { page: 1 } };
> ```
>
> **Python comparison**
>
> ```python
> from typing import Generic, TypeVar, Optional
>
> D = TypeVar("D")
> M = TypeVar("M")
>
> class Envelope(Generic[D, M]):
>     data: D
>     metadata: Optional[M] = None
> ```

### Usage in the codebase

```go
// When writing a JSON response with data and no metadata:
app.WriteJSON(w, http.StatusOK, Envelope[[]User, None]{Data: users}, nil)

// With metadata:
app.WriteJSON(w, http.StatusOK, Envelope[[]Model, PaginationMeta]{
    Data:     models,
    Metadata: PaginationMeta{Page: 1, Total: 100},
}, nil)
```

### When to use generics

In this codebase, generics are rare. Most Go code uses interfaces instead. Use generics
when you need:

- Type-safe containers (like `Envelope[D, M]`)
- Utility functions that work on multiple types (like `slices.Contains[T]`)

Do **not** use generics to replicate TypeScript's heavy generic patterns. Go's philosophy
is to keep things simple.

---

## Key takeaways

1. **`:=` is your default** -- use short declarations inside functions. Use `var` only
   at package level or when you need to declare without initializing.

2. **Unused variables are errors** -- Go's compiler is strict. Use `_` to ignore values.

3. **Structs + methods = classes** -- Go does not have classes, but `type App struct`
   with `func (app *App) Method()` is functionally equivalent.

4. **Uppercase = public, lowercase = private** -- this applies to everything: fields,
   functions, types, constants.

5. **Pointers (`*`, `&`) enable mutation** -- methods that modify state use pointer
   receivers. Most methods in this codebase use pointer receivers.

6. **Maps and slices are reference types** -- they behave like JS objects/arrays
   (pass by reference), unlike structs which are copied.

7. **Named types create domain vocabulary** -- `type ModulePhase string` is better than
   raw `string` because it prevents mixing up different string categories.

8. **Embedding is composition** -- `DashboardReconciler` embeds `client.Client` to get
   all its methods. This replaces inheritance.

9. **Generics are used sparingly** -- `Envelope[D, M]` is a good use case. Most code
   uses interfaces instead.

---

## Next

[Part 1.2: Error Handling and Interfaces](02-error-handling-and-interfaces.md)
