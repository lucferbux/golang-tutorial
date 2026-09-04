# Go for ODH Dashboard: BFFs and Operators

## What you'll learn

This tutorial teaches you Go through the lens of the ODH Dashboard codebase. Instead of
abstract exercises, every concept maps to real production code you will work on: the
Backend-for-Frontend (BFF) services that power the dashboard UI, and the Kubernetes
operator that manages the dashboard's lifecycle.

By the end you will be comfortable reading, modifying, and reviewing Go code in this
monorepo -- including HTTP handlers, middleware chains, Kubernetes client interactions,
CRD definitions, and reconciliation loops.

---

## Who this is for

You are a **senior full-stack developer** who already knows:

- **JavaScript/TypeScript** at an expert level (React, Node.js, Express/Fastify)
- **Python** for backend services (Flask/FastAPI, asyncio)
- **Kubernetes** at a mid level (you can write YAML manifests, use kubectl, understand
  pods/deployments/services, but haven't written a controller)

You have never written production Go, or you wrote some Go a while ago and need a
structured refresher anchored in code you will actually touch.

---

## Prerequisites

| Requirement | Version | Check |
|---|---|---|
| Go | >= 1.25 | `go version` |
| kubectl | any recent | `kubectl version --client` |
| make | any | `make --version` |
| Node.js | >= 22 | `node --version` (for frontend/contract tests) |
| A Kubernetes cluster | any (minikube, kind, OpenShift) | `kubectl cluster-info` |

Install Go: <https://go.dev/doc/install>

Verify your Go workspace:

```bash
go env GOPATH   # typically ~/go
go env GOROOT   # where Go is installed
```

---

## Quick comparison: JS/Python vs Go

Before diving in, here is a high-level mapping of concepts you already know to their Go
equivalents. Each row links to the tutorial section that covers it in depth.

| Concept | JavaScript / TypeScript | Python | Go | Tutorial Section |
|---|---|---|---|---|
| **Variable declaration** | `let x = 5`, `const y = "hi"` | `x = 5` | `var x int = 5`, `x := 5`, `const y = "hi"` | [Part 1.1](part1-go-fundamentals/01-syntax-and-types.md) |
| **Classes / Objects** | `class App { ... }` | `class App: ...` | `type App struct { ... }` + methods | [Part 1.1](part1-go-fundamentals/01-syntax-and-types.md) |
| **Inheritance** | `extends`, mixins | `class B(A): ...` | Struct embedding (composition, not inheritance) | [Part 1.1](part1-go-fundamentals/01-syntax-and-types.md) |
| **Generics** | `Array<T>`, `Promise<T>` | `list[T]`, `Generic[T]` | `Envelope[D any, M any]` | [Part 1.1](part1-go-fundamentals/01-syntax-and-types.md) |
| **Error handling** | `try/catch/finally` | `try/except/finally` | `if err != nil { }` -- errors are values | [Part 1.2](part1-go-fundamentals/02-error-handling-and-interfaces.md) |
| **Interfaces** | `interface Foo { ... }` (nominal) | `Protocol` (structural, 3.8+) | `type Foo interface { ... }` (structural, implicit) | [Part 1.2](part1-go-fundamentals/02-error-handling-and-interfaces.md) |
| **Async / Concurrency** | `async/await`, `Promise.all()` | `asyncio`, threading | Goroutines + channels (lightweight M:N threads) | [Part 1.3](part1-go-fundamentals/03-concurrency-and-modules.md) |
| **Request context** | `AbortController`, Express `req` | `contextvars`, Flask `g` | `context.Context` (explicit, threaded through calls) | [Part 1.3](part1-go-fundamentals/03-concurrency-and-modules.md) |
| **HTTP server** | Express/Fastify `app.get(...)` | Flask `@app.route(...)` | `httprouter.GET(path, handler)` | Part 2 |
| **Middleware** | `app.use(cors())` | `@decorator` or ASGI | `func(next http.Handler) http.Handler` (chained) | Part 2 |
| **Dependency injection** | Constructor params, `useContext` | `__init__` params, FastAPI `Depends` | Struct fields + factory functions | Part 2 |
| **Packages / Modules** | `import { x } from './y'` | `from x import y` | `import "path/to/package"` | [Part 1.3](part1-go-fundamentals/03-concurrency-and-modules.md) |
| **Privacy / Encapsulation** | `private`, `#field`, no `export` | `_private` convention | Uppercase = exported, lowercase = unexported | [Part 1.3](part1-go-fundamentals/03-concurrency-and-modules.md) |
| **Config** | `process.env.PORT`, dotenv | `os.environ`, pydantic | `flag` package + `os.Getenv()` | Part 2 |
| **Enums** | `enum Direction { ... }` | `class Color(Enum): ...` | `type Phase string` + `const (...)` | [Part 1.1](part1-go-fundamentals/01-syntax-and-types.md) |
| **Null / None / Nil** | `null`, `undefined` | `None` | `nil` (only for pointers, slices, maps, channels, interfaces) | [Part 1.2](part1-go-fundamentals/02-error-handling-and-interfaces.md) |

---

## Learning paths

Choose the path that matches what you will work on first. Every path starts with Part 1
(Go fundamentals) because the language basics are prerequisite to everything else.

### Path A: BFF track (HTTP services)

For developers building dashboard API endpoints, middleware, or integrations.

```
Part 1: Go Fundamentals (all three sections)
  |
  v
Part 2: HTTP Servers and the BFF Pattern
  |
  v
Part 6: Testing in Go
```

### Path B: Operator track (Kubernetes controllers)

For developers working on the Dashboard Module Controller.

```
Part 1: Go Fundamentals (all three sections)
  |
  v
Part 3: Kubernetes Client-Go Basics
  |
  v
Part 4: CRDs and Controller-Runtime
  |
  v
Part 5: The Dashboard Reconciler Deep Dive
  |
  v
Part 6: Testing in Go
```

### Path C: Full track

For developers who will work on both BFFs and the operator, or who want the complete
picture.

```
Part 1: Go Fundamentals
  1.1 Syntax and Types
  1.2 Error Handling and Interfaces
  1.3 Concurrency and Modules
  |
  v
Part 2: HTTP Servers and the BFF Pattern
  |
  v
Part 3: Kubernetes Client-Go Basics
  |
  v
Part 4: CRDs and Controller-Runtime
  |
  v
Part 5: The Dashboard Reconciler Deep Dive
  |
  v
Part 6: Testing in Go
```

---

## Table of contents

### Part 1: Go Fundamentals

These three sections give you the language foundation. Everything else builds on them.

| # | Section | File | Key Topics |
|---|---|---|---|
| 1.1 | [Syntax and Types](part1-go-fundamentals/01-syntax-and-types.md) | `01-syntax-and-types.md` | Variables, basic types, structs, pointers, slices, maps, type aliases, embedding, generics |
| 1.2 | [Error Handling and Interfaces](part1-go-fundamentals/02-error-handling-and-interfaces.md) | `02-error-handling-and-interfaces.md` | Error values, multi-return, wrapping, sentinel errors, `errors.As`/`errors.Is`, interfaces, zero values, nil |
| 1.3 | [Concurrency and Modules](part1-go-fundamentals/03-concurrency-and-modules.md) | `03-concurrency-and-modules.md` | Goroutines, channels, `context.Context`, `sync.RWMutex`, `go.mod`, `internal/`, package layout |

### Part 2: HTTP Servers and the BFF Pattern

| # | Section | File | Key Topics |
|---|---|---|---|
| 2.1 | HTTP Routing and Handlers | `part2-bff-pattern/04-http-routing.md` | `net/http`, httprouter, handler signatures, JSON helpers |
| 2.2 | Middleware and Auth | `part2-bff-pattern/05-middleware-auth.md` | Middleware chains, CORS, telemetry, identity injection, RBAC |
| 2.3 | Configuration and Startup | `part2-bff-pattern/06-config-startup.md` | Flag parsing, env vars, TLS, graceful shutdown |

### Part 3: Kubernetes Client-Go

| # | Section | File | Key Topics |
|---|---|---|---|
| 3.1 | Client-Go Fundamentals | `part3-client-go/07-client-go.md` | REST config, clientsets, dynamic client, informers |

### Part 4: CRDs and Controller-Runtime

| # | Section | File | Key Topics |
|---|---|---|---|
| 4.1 | Defining CRDs | `part4-controllers/08-crds.md` | Kubebuilder markers, spec/status, deepcopy, scheme registration |
| 4.2 | Controller-Runtime Basics | `part4-controllers/09-controller-runtime.md` | Manager, reconciler, watches, predicates, SSA |

### Part 5: Dashboard Reconciler Deep Dive

| # | Section | File | Key Topics |
|---|---|---|---|
| 5.1 | The Reconcile Loop | `part5-reconciler/10-reconcile-loop.md` | Finalizers, manifest rendering, module resolution, status conditions |

### Part 6: Testing in Go

| # | Section | File | Key Topics |
|---|---|---|---|
| 6.1 | Testing Patterns | `part6-testing/11-testing.md` | Table-driven tests, httptest, mocks, envtest, golangci-lint |

---

## Codebase reference map

These are the Go modules in this monorepo. The tutorial references files from all of them.

| Module | Location | Purpose |
|---|---|---|
| Dashboard Operator | `dashboard-operator/` | Kubernetes controller managing the Dashboard CRD |
| Core BFF | `distributions/core-bff/bff/` | Go HTTP backend-for-frontend for the core dashboard |
| Gen AI BFF | `packages/gen-ai/bff/` | BFF for Gen AI features |
| MaaS BFF | `packages/maas/bff/` | BFF for Model-as-a-Service |
| Model Registry BFF | `packages/model-registry/bff/` | BFF for Model Registry |
| AutoML BFF | `packages/automl/bff/` | BFF for AutoML features |
| AutoRAG BFF | `packages/autorag/bff/` | BFF for AutoRAG features |
| MLflow BFF | `packages/mlflow/bff/` | BFF for MLflow integration |
| Eval Hub BFF | `packages/eval-hub/bff/` | BFF for Evaluation Hub |

Each module has its own `go.mod` -- they are independent Go modules that happen to live
in the same git repository. This is different from Node.js workspaces where packages
share a single `node_modules` tree.

---

## How to read this tutorial

Each section follows a consistent structure:

1. **What you'll learn** -- bullet list of concepts covered
2. **The concept** -- explanation with JS/Python comparisons in sidebars
3. **In the codebase** -- real code from this repo with file paths and line numbers
4. **Try it** -- optional hands-on exercises
5. **Key takeaways** -- summary of the most important points
6. **Next** -- link to the next section

Code references use relative paths from the repo root (e.g.,
`distributions/core-bff/bff/internal/api/app.go:L31-59`). Open these files alongside
the tutorial to see full context.

---

## Key takeaways

- This tutorial is anchored in the ODH Dashboard codebase -- every concept maps to real
  production code
- Choose the learning path that matches your immediate work (BFF, Operator, or Full)
- Go is simpler than you expect: ~25 keywords, no classes, no exceptions, no generics
  complexity (generics exist but are used sparingly)
- The biggest mental shifts from JS/Python: explicit error handling, no inheritance
  (composition via embedding), uppercase/lowercase visibility, and `context.Context`
  threading

---

## Next

Start with [Part 1.1: Syntax and Types](part1-go-fundamentals/01-syntax-and-types.md).
