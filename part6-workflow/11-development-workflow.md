# Part 11: Development Workflow

## What you'll learn

- How to set up Go for this monorepo with multiple Go modules
- BFF development workflow: running, testing, and building
- Operator development workflow: building, testing, and generating CRDs
- Testing strategies across the Go codebase (unit, envtest, BDD, contract)
- Debugging Go code with slog, dlv, and mock flags
- Common mistakes to avoid when working with the Go code

---

## Setting up Go for this monorepo

The ODH Dashboard monorepo contains multiple independent Go modules. Unlike
npm workspaces where a single `package.json` at the root coordinates
everything, each Go module has its own `go.mod` and is built independently.

### Go version requirements

| Module | Location | Go version | controller-runtime |
|--------|----------|------------|--------------------|
| Dashboard Operator | `dashboard-operator/` | 1.26 | v0.23.3 |
| Core BFF | `distributions/core-bff/bff/` | 1.25 | v0.22.3 |
| Gen AI BFF | `packages/gen-ai/bff/` | 1.26 | -- |
| MaaS BFF | `packages/maas/bff/` | 1.26 | -- |
| Other BFFs | `packages/*/bff/` | varies | -- |

Go supports multiple versions via the `GOTOOLCHAIN` directive in `go.mod`. If
you have Go 1.26 installed, it can build modules that require 1.25 -- the
toolchain directive handles version negotiation automatically.

Install Go 1.26 (the highest required version):

```bash
# macOS with Homebrew
brew install go

# Verify
go version
# go1.26.x darwin/arm64
```

### Multiple go.mod files

Each Go module is independent:

```text
odh-dashboard/
├── dashboard-operator/
│   └── go.mod          # github.com/opendatahub-io/odh-dashboard/dashboard-operator
├── distributions/
│   └── core-bff/
│       └── bff/
│           └── go.mod  # github.com/opendatahub-io/odh-dashboard/distributions/core-bff/bff
├── packages/
│   ├── gen-ai/
│   │   └── bff/
│   │       └── go.mod  # github.com/opendatahub-io/odh-dashboard/packages/gen-ai/bff
│   └── maas/
│       └── bff/
│           └── go.mod  # github.com/opendatahub-io/odh-dashboard/packages/maas/bff
```

This means:
- Running `go test ./...` from the repo root does **nothing** -- there is no
  root `go.mod`
- Dependencies are not shared between modules -- each has its own `go.sum`
- You must `cd` into the specific module directory (or use `make` targets)
  before running Go commands

### IDE setup

If you use VS Code with the Go extension, you need multi-root workspace
support or the `go.work` file pattern. Without it, gopls (the Go language
server) will only index the first `go.mod` it finds.

Create a `go.work` file at the repo root (do not commit it):

```go
// go.work (gitignored)
go 1.26

use (
    ./dashboard-operator
    ./distributions/core-bff/bff
    ./packages/gen-ai/bff
    ./packages/maas/bff
)
```

This tells gopls to index all listed modules, enabling cross-module navigation
and completion.

---

## BFF development workflow

The BFF (Backend-for-Frontend) services are Go HTTP servers that sit between
the React frontend and the Kubernetes API. Let's use `distributions/core-bff`
as the reference.

### Starting the development server

From the `distributions/core-bff/` directory:

```bash
# Start both BFF and frontend in dev mode
make dev-start

# Start BFF only (port 4000)
make dev-bff
```

The top-level `Makefile` in `distributions/core-bff/` (157 lines) delegates to
the `bff/Makefile` (107 lines) for Go-specific targets and handles frontend
concerns (webpack dev server, Docker builds).

### Mock mode

BFFs support mock mode for development without a Kubernetes cluster:

```bash
# Run with all mocks enabled
make dev-bff-mock
```

This passes mock flags to the BFF binary:

```bash
--mock-k8s-client     # Use in-memory fake Kubernetes client
--mock-http-client    # Use canned HTTP responses
--mock-bff-clients    # Use mock inter-BFF clients
```

Mock mode is essential for frontend development. The frontend developer does
not need a cluster, kubectl access, or any backend services -- the BFF returns
realistic mock data.

### Running tests

```bash
# From distributions/core-bff/bff/
make test
```

This runs:

```bash
go test -race -coverprofile=cover.out ./...
```

The `-race` flag enables the race detector, which catches concurrent access
bugs. The `-coverprofile` flag generates a coverage report.

For BFFs that use `envtest` (a real API server without a full cluster):

```bash
# The Makefile handles envtest binary setup
KUBEBUILDER_ASSETS=$(setup-envtest use --print path) go test ./...
```

### Contract tests

BFFs validate their API against OpenAPI specifications:

```bash
# From distributions/core-bff/
npm run test:contract
```

Contract tests ensure the Go BFF's responses match the OpenAPI spec that the
frontend was coded against. This catches API drift between BFF and frontend.

### Linting

```bash
# From the bff/ directory
make lint       # Check for issues
make lint-fix   # Auto-fix where possible
```

Uses `golangci-lint` v2 with the project's `.golangci.yml` configuration.

### Building

```bash
# Build the BFF binary
make build

# The binary is output to bin/
./bin/bff --help
```

---

## Operator development workflow

The Dashboard operator has a more structured workflow because it manages CRD
types and generates manifests.

### Building

From `dashboard-operator/`:

```bash
# Build the manager binary
make build
```

This runs `go build` with an `-ldflags` version injection:

```bash
go build -ldflags "-X .../controller.Version=$(git describe --tags)" \
    -o bin/manager ./cmd/manager
```

The `Version` variable is used in status reporting, so it reflects the git tag
or commit hash at build time.

### Running tests

```bash
# Run all tests with race detection and coverage
make test
```

This runs:

```bash
go fmt ./...               # Format code first
go vet ./...               # Static analysis
go test -race -coverprofile=cover.out ./...
```

Tests are fast (no cluster needed) because they use:
- Direct function calls for pure logic (module resolution, config parsing)
- Fake client for reconciler tests
- No envtest (unlike BFFs) -- the operator tests are pure unit tests

### Generating CRDs and DeepCopy

**CRITICAL**: After any change to `api/v1alpha1/dashboard_types.go`, run:

```bash
make generate    # Regenerate zz_generated.deepcopy.go
make manifests   # Regenerate config/crd/bases/*.yaml
```

`make generate` runs `controller-gen object` to regenerate DeepCopy methods.
Every Kubernetes type needs a `DeepCopyObject()` method for the runtime to
clone resources safely. The `controller-gen` tool generates these from your
struct definitions.

`make manifests` runs `controller-gen crd` to regenerate the CRD YAML from
kubebuilder markers. This produces the full OpenAPI v3 schema, validation
rules, and print columns.

After running these commands, check what changed:

```bash
git diff api/v1alpha1/zz_generated.deepcopy.go
git diff config/crd/bases/
```

If either file changed, commit them alongside your type changes. CI will fail
if generated files are out of sync.

### Syncing CRDs to the Helm chart

The CRD YAML is also used in the Helm chart. After generating:

```bash
make sync-chart-crds    # Copy CRD to charts/dashboard/crds/
```

Validate the chart:

```bash
make chart-validate     # Runs helm lint + helm template
```

### Linting

```bash
make lint       # Check
make lint-fix   # Auto-fix
```

Uses `golangci-lint` v2.1.0 with the operator's `.golangci.yml` configuration.

### Building the container image

```bash
# From dashboard-operator/ (but the Dockerfile references parent context)
make docker-build
```

The Dockerfile builds the operator binary and packages it with the manifests.
For cross-compilation to run on a Linux/amd64 cluster from an M1 Mac:

```bash
docker build --platform linux/amd64 -t $(IMG) -f Dockerfile ..
```

---

## Testing strategies

The Go codebase uses four distinct testing approaches, each suited to
different scenarios.

### 1. Unit tests with go test / testify

The dominant pattern in the operator. Tests call functions directly with
constructed inputs and assert outputs.

```go
func TestResolveModuleStatuses(t *testing.T) {
    tests := []struct {
        name       string
        spec       v1alpha1.DashboardSpec
        wantPhases map[string]v1alpha1.ModulePhase
    }{
        {
            name: "default spec -- all deployed",
            spec: v1alpha1.DashboardSpec{},
            wantPhases: map[string]v1alpha1.ModulePhase{
                "genAi": v1alpha1.ModulePhaseDeployed,
            },
        },
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := resolveModuleStatuses(&tt.spec)
            for name, want := range tt.wantPhases {
                assert.Equal(t, want, got[name].Phase)
            }
        })
    }
}
```

**When to use**: Pure functions, struct methods with no side effects, anything
that does not need a Kubernetes client.

**Files**: `modules_test.go`, `config_test.go`, `support_test.go`,
`probe_sanitize_test.go`, `actions_test.go`

### 2. envtest for BFF integration tests

envtest starts a real Kubernetes API server (etcd + kube-apiserver) in-process.
No kubelet, no scheduler, no controllers -- just the API server. This lets
you test code that reads/writes Kubernetes resources without a full cluster.

```go
testEnv = &envtest.Environment{
    CRDDirectoryPaths: []string{
        filepath.Join("..", "..", "config", "crd", "bases"),
    },
}
cfg, err := testEnv.Start()
// ... use cfg to create clients and test
defer testEnv.Stop()
```

**When to use**: BFF handlers that call the Kubernetes API, integration tests
that need realistic API behavior (validation, defaulting, status subresource).

**Setup**: The BFF Makefiles handle envtest binary setup:

```bash
KUBEBUILDER_ASSETS="$(shell $(ENVTEST) use $(ENVTEST_K8S_VERSION) --bin-dir $(LOCALBIN) -p path)"
```

### 3. Ginkgo/Gomega BDD style

Some packages (gen-ai, maas) use the Ginkgo BDD test framework:

```go
var _ = Describe("Model endpoint handler", func() {
    Context("when the model exists", func() {
        It("should return the model details", func() {
            resp := httptest.NewRecorder()
            handler.ServeHTTP(resp, req)
            Expect(resp.Code).To(Equal(http.StatusOK))
        })
    })
})
```

**When to use**: These packages chose Ginkgo early. For new code, table-driven
tests with testify are preferred unless the package already uses Ginkgo.

### 4. Contract tests against OpenAPI specs

Contract tests validate that BFF responses match the OpenAPI specification:

```bash
# From distributions/core-bff/ or packages/*/
npm run test:contract
```

These tests start the BFF in mock mode, send HTTP requests, and validate
responses against the OpenAPI schema. They catch:
- Missing response fields
- Wrong field types
- Extra fields not in the spec
- Incorrect HTTP status codes

**When to use**: After modifying BFF endpoints or response types. Run before
opening a PR that changes API behavior.

---

## Debugging

### Structured logging with slog

The operator and BFFs use Go's structured logging:

```go
// Operator (controller-runtime logger, wraps slog)
logger := log.FromContext(ctx)
logger.Info("Reconciling Dashboard", "name", dashboard.Name)
logger.Error(err, "Failed to deploy", "module", name)

// BFF (standard slog)
slog.Info("Starting server", "port", port, "mode", mode)
slog.Debug("Request received", "path", r.URL.Path)
```

To enable debug logging:

```bash
# Operator
./bin/manager --log-level debug

# BFF
./bin/bff --log-level debug
```

Always use key-value pairs for structured fields. Never use `fmt.Sprintf` in
log messages -- the structured logger handles formatting.

### Delve debugger

For interactive debugging:

```bash
# From the module directory
dlv debug ./cmd/manager -- --namespace=test --manifests-base-path=/opt/manifests
```

Or use the VS Code Go extension, which provides a GUI debugger that wraps
Delve. Set breakpoints in the editor and press F5 to start debugging.

For BFFs, some Makefiles have a `debug` target:

```bash
# From packages/gen-ai/bff/
make debug
```

This builds with debug symbols (`-gcflags=all=-N -l`) and starts Delve
listening for DAP connections on port 2345.

### Mock flags for local development

BFF mock flags let you develop against different combinations of real and
mocked backends:

```bash
# Mock everything (no cluster needed)
./bin/bff --mock-k8s-client --mock-http-client --mock-bff-clients

# Real K8s, mocked external services
./bin/bff --mock-http-client

# Real K8s, real external services (need port-forwards)
./bin/bff
```

For the gen-ai BFF, there are additional specialized mocks:

```bash
--mock-ls-client       # Mock Llama Stack client
--mock-mlflow-client   # Mock MLflow client
--mock-nemo-client     # Mock NeMo Guardrails client
```

### envtest binary setup

If tests fail with "envtest binaries not found":

```bash
# Install envtest binaries
go install sigs.k8s.io/controller-runtime/tools/setup-envtest@latest
setup-envtest use
```

The Makefiles automate this, but if you run `go test` directly, you may need
to set the environment variable:

```bash
export KUBEBUILDER_ASSETS=$(setup-envtest use --print path)
go test ./...
```

---

## Common mistakes to avoid

### 1. Forgetting make generate && make manifests

**Symptom**: CI fails with "generated files are out of date" or the CRD does
not reflect your type changes.

**Fix**: Always run both after modifying `api/v1alpha1/dashboard_types.go`:

```bash
cd dashboard-operator
make generate && make manifests
```

Then check `git diff` -- if `zz_generated.deepcopy.go` or
`config/crd/bases/*.yaml` changed, commit them.

### 2. Hand-editing config/crd/bases/

**Symptom**: Your CRD changes are overwritten the next time someone runs
`make manifests`.

**Fix**: Never edit `config/crd/bases/` directly. Always modify the Go types
and kubebuilder markers in `api/v1alpha1/`, then regenerate.

### 3. Blocking in Reconcile

**Symptom**: Reconciliation takes a long time, other CRs are not processed,
the controller appears hung.

**Bad**:
```go
func (r *Reconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // DON'T DO THIS
    time.Sleep(30 * time.Second)
    // ...
}
```

**Good**:
```go
func (r *Reconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    if !ready {
        return ctrl.Result{RequeueAfter: 10 * time.Second}, nil
    }
    // ...
}
```

The reconciler runs in a single goroutine per controller. Blocking it blocks
all reconciliation for that CRD type.

### 4. Using fmt.Errorf without %w

**Symptom**: `errors.Is()` and `errors.As()` do not work on wrapped errors.

**Bad**:
```go
return fmt.Errorf("failed to deploy: %v", err)  // %v loses error chain
```

**Good**:
```go
return fmt.Errorf("failed to deploy: %w", err)  // %w preserves error chain
```

The `%w` verb wraps the error so callers can use `errors.Is(err, target)` to
check for specific error types without string matching.

### 5. Missing Owns() registration

**Symptom**: The controller creates Deployments/Services, but when someone
externally deletes or modifies them, the controller does not notice until the
next periodic requeue.

**Fix**: Register `Owns()` for every resource type the controller creates:

```go
ctrl.NewControllerManagedBy(mgr).
    For(&v1alpha1.Dashboard{}).
    Owns(&appsv1.Deployment{}).    // Don't forget these
    Owns(&corev1.Service{}).
    Owns(&corev1.ConfigMap{}).
    Owns(&policyv1.PodDisruptionBudget{}).
    Complete(r)
```

### 6. Confusing core-bff/bff/ with dashboard-operator/

**Symptom**: Applying operator patterns (controller-runtime, CRD types) to BFF
code, or vice versa.

These are **separate Go modules** with different patterns:

| Aspect | dashboard-operator/ | distributions/core-bff/bff/ |
|--------|--------------------|-----------------------------|
| Pattern | Kubernetes operator | HTTP server |
| Framework | controller-runtime | httprouter + custom middleware |
| Entry point | Reconcile loop | HTTP request handlers |
| Testing | Fake client | envtest + httptest |
| go.mod | Separate | Separate |
| Makefile | Different targets | Different targets |

### 7. Adding modules without updating the full chain

When adding a new module, you must update:
1. `modules.go` -- add to `moduleRegistry`
2. `support.go` -- add to `imagesMap`
3. `charts/dashboard/values.yaml` -- add RELATED_IMAGE env var
4. `manifests/modules/<slug>/` -- create kustomize manifests

Missing any step will result in the module being resolved but not deployable.

### 8. Not running tests before committing

```bash
# Quick check from dashboard-operator/
make test

# Full check including lint
make lint && make test && make chart-validate
```

CI runs all of these. Catching failures locally saves a round-trip.

---

## Quick reference: Makefile targets

### dashboard-operator/Makefile

```bash
make build          # Build manager binary
make test           # fmt + vet + go test -race
make lint           # golangci-lint run
make lint-fix       # golangci-lint run --fix
make generate       # controller-gen object (DeepCopy)
make manifests      # controller-gen crd (CRD YAML)
make sync-chart-crds # Copy CRD to Helm chart
make chart-validate  # helm lint + helm template
make docker-build   # Build container image
make run            # Run controller locally (needs --namespace, --manifests-base-path)
make clean          # Remove build artifacts
```

### distributions/core-bff/bff/Makefile

```bash
make build          # Build BFF binary
make test           # go test with envtest
make lint           # golangci-lint run
make lint-fix       # golangci-lint run --fix
make run            # Run BFF with full flag passthrough
make fmt            # go fmt
make vet            # go vet
make clean          # Remove build artifacts
```

### distributions/core-bff/Makefile (top-level)

```bash
make dev-start         # Start BFF + frontend dev servers
make dev-bff           # Start BFF only
make dev-bff-mock      # Start BFF with mock clients
make dev-frontend      # Start frontend dev server only
make build             # Build everything
make docker-build      # Build container image
```

---

## Key takeaways

1. **Multiple go.mod files** mean you must work in the right directory. The operator and each BFF are independent Go modules with their own dependencies.

2. **make generate && make manifests is mandatory** after CRD type changes. This is the most common mistake for new contributors.

3. **Mock flags enable cluster-free development.** BFFs support `--mock-k8s-client` and other mock flags so frontend developers do not need a cluster.

4. **Table-driven tests are the standard pattern.** Use `testing` + `testify` for new code. Ginkgo is used in some packages but is not the default.

5. **envtest provides a real API server without a cluster.** Use it for integration tests that need realistic Kubernetes behavior.

6. **Contract tests catch API drift.** Run `npm run test:contract` after changing BFF endpoints.

7. **The operator and BFFs are separate worlds.** Different patterns, different frameworks, different testing approaches. Do not apply operator patterns to BFF code or vice versa.

8. **Always run make lint && make test before committing.** CI runs these checks; catching failures locally saves time.

---

## Series conclusion

This tutorial series covered Go development in the ODH Dashboard monorepo,
from the controller-runtime framework (Part 7) through the two-level operator
architecture (Part 8), the CRD and reconciliation pipeline (Part 9), the
module system and federation ConfigMap (Part 10), and practical development
workflows (Part 11).

The key insight for a developer coming from React/TypeScript is that
Kubernetes operators are fundamentally **reconciliation loops** -- analogous
to React's render cycle. The CRD spec is like props, the reconciler is like
the render function, and the status is like derived state. The framework
(controller-runtime) handles the event loop, caching, and re-rendering
triggers, just as React handles the virtual DOM diffing and re-rendering.

For further reading:
- `dashboard-operator/AGENTS.md` -- operator-specific guidelines
- `.claude/rules/operator-controller.md` -- conventions for operator code
- `.claude/rules/bff-go.md` -- conventions for BFF code
- `distributions/core-bff/AGENTS.md` -- core-bff specific guidelines
