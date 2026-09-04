# Part 7: The controller-runtime Framework

## What you'll learn

- What a Kubernetes operator is and why it exists
- The four pillars of controller-runtime: Manager, Controller, Reconciler, Scheme
- How Go types map to Kubernetes GVKs through Scheme registration
- How the Dashboard operator bootstraps with `ctrl.NewManager()`
- The Reconciler interface and the semantics of `ctrl.Result`
- How `For()` and `Owns()` watches connect cluster events to your reconciler
- Client operations for reading and writing Kubernetes resources
- The finalizer pattern for cleanup on deletion
- Server-Side Apply (SSA) with `deploy.NewDeployer()`
- Status conditions for reporting health
- How `controller-gen` generates CRD YAML from Go struct markers
- The `export_test.go` pattern for white-box testing

---

## What is a Kubernetes operator?

If you have worked with CI/CD pipelines that manage infrastructure -- Terraform
applying a plan, Ansible converging a playbook, a GitHub Action that creates
cloud resources -- you already understand the core idea behind an operator. The
difference is *where* that automation runs and *how* it reacts to change.

A CI/CD pipeline is **event-triggered**: a commit lands, a cron fires, someone
clicks "Run". Between events, nothing watches your infrastructure. If someone
manually deletes a load balancer at 2 AM, the pipeline does not know until its
next scheduled run.

A Kubernetes operator is **continuously reconciling**. It watches the cluster
for changes to specific resource types and re-runs its logic whenever something
drifts from the desired state. Delete that load balancer at 2 AM and the
operator recreates it within seconds.

```
CI/CD Pipeline                          Kubernetes Operator
─────────────                           ───────────────────
Trigger: git push / cron / manual       Trigger: watch event from API server
Runs: once per trigger                  Runs: continuously until cluster stops
State: stored in pipeline artifacts     State: stored in Kubernetes CRDs
Recovery: re-run the pipeline           Recovery: automatic reconciliation
```

An operator is a custom controller packaged with a Custom Resource Definition
(CRD). The CRD defines *what* you want (the desired state), and the controller
implements *how* to get there (the reconciliation logic).

In this codebase, the `dashboard-operator/` directory contains a Kubernetes
operator that manages the entire Dashboard application lifecycle: deploying the
frontend, backend, BFF services, RBAC, networking, and observability resources.

---

## The controller-runtime framework

The `controller-runtime` library (imported as `ctrl "sigs.k8s.io/controller-runtime"`)
provides the scaffolding for building operators in Go. It abstracts the
low-level Kubernetes informer/lister/queue machinery so you can focus on
business logic.

The four core concepts:

### 1. Scheme

A Scheme is a registry that maps Go types to Kubernetes Group-Version-Kind
(GVK) triples. When your code says `r.Get(ctx, key, &v1alpha1.Dashboard{})`,
the client needs to know that `*v1alpha1.Dashboard` corresponds to the GVK
`dashboard.opendatahub.io/v1alpha1, Kind=Dashboard`. The Scheme provides that
mapping.

### 2. Manager

The Manager is the top-level orchestrator. It owns the Kubernetes client, the
cache (shared informers), the Scheme, leader election, metrics/health servers,
and webhook servers. You create one Manager per process, register all your
controllers and webhooks with it, then call `mgr.Start()` -- which blocks
until a termination signal arrives.

### 3. Controller

A Controller connects a set of *watches* (event sources) to a *work queue*.
When a watched resource changes, the Controller enqueues a reconcile request.
It then dequeues requests and calls your Reconciler. You rarely interact with
the Controller directly; `ctrl.NewControllerManagedBy(mgr)` builds one for you.

### 4. Reconciler

The Reconciler is your code. It implements a single method:

```go
Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error)
```

This is where all business logic lives. The framework calls it with the
namespace/name of the resource that changed, and you read the current state,
compute the desired state, and apply it.

---

## Scheme registration

Every Go type your operator touches must be registered in the Scheme before the
Manager starts. The Dashboard operator does this in an `init()` function at the
top of the main package.

From `dashboard-operator/cmd/manager/main.go` (lines 28-35):

```go
var scheme = runtime.NewScheme()

func init() {
    utilruntime.Must(clientgoscheme.AddToScheme(scheme))
    utilruntime.Must(v1alpha1.AddToScheme(scheme))
    utilruntime.Must(routev1.AddToScheme(scheme))
    utilruntime.Must(apiextensionsv1.AddToScheme(scheme))
}
```

Let's break this down:

| Call | What it registers |
|------|-------------------|
| `clientgoscheme.AddToScheme(scheme)` | All built-in Kubernetes types: Pod, Deployment, Service, ConfigMap, etc. |
| `v1alpha1.AddToScheme(scheme)` | The Dashboard CRD types from `dashboard-operator/api/v1alpha1/` |
| `routev1.AddToScheme(scheme)` | OpenShift Route types (for extracting the dashboard URL) |
| `apiextensionsv1.AddToScheme(scheme)` | CRD types themselves (for checking if PersesDashboard CRD exists) |

The `init()` pattern runs before `main()`, so the Scheme is fully populated by
the time the Manager is created. Each `AddToScheme` call is wrapped in
`utilruntime.Must()`, which panics on error -- if a type fails to register,
the operator crashes immediately rather than running with a broken Scheme.

### How AddToScheme works under the hood

Each package that defines Kubernetes types provides an `AddToScheme` function
generated by `controller-gen`. For the Dashboard CRD, this lives in
`dashboard-operator/api/v1alpha1/groupversion_info.go`:

```go
var (
    GroupVersion = schema.GroupVersion{
        Group:   "components.platform.opendatahub.io",
        Version: "v1alpha1",
    }
    SchemeBuilder = &scheme.Builder{GroupVersion: GroupVersion}
    AddToScheme   = SchemeBuilder.AddToScheme
)
```

When you call `v1alpha1.AddToScheme(scheme)`, it registers the mapping:
- `*v1alpha1.Dashboard` -> GVK `components.platform.opendatahub.io/v1alpha1, Kind=Dashboard`
- `*v1alpha1.DashboardList` -> GVK `components.platform.opendatahub.io/v1alpha1, Kind=DashboardList`

This is what lets the generic `client.Client` serialize and deserialize your
custom types transparently.

---

## Manager bootstrap

The Manager is created and configured in `main()`. Let's walk through the
Dashboard operator's bootstrap sequence from
`dashboard-operator/cmd/manager/main.go` (lines 37-144).

### Step 1: Flag parsing (lines 37-64)

```go
var manifestsBasePath string
var metricsAddr string
var probeAddr string
var enableLeaderElection bool
var secureMetrics bool
var namespace string
var enableWebhook bool
var webhookPort int

flag.StringVar(&manifestsBasePath, "manifests-base-path", "/opt/manifests",
    "Path to the kustomize base directory")
flag.StringVar(&metricsAddr, "metrics-bind-address", "0",
    "The address the metrics endpoint binds to")
// ... more flags ...
flag.Parse()
```

The operator accepts CLI flags for:
- `--manifests-base-path` -- where kustomize manifests live (baked into the container image)
- `--metrics-bind-address` -- Prometheus metrics endpoint
- `--health-probe-bind-address` -- health/readiness probe endpoint
- `--leader-elect` -- whether to use leader election (important for HA)
- `--namespace` -- which namespace the operator manages
- `--enable-webhook` -- whether to register the validating webhook
- `--webhook-port` -- port for the webhook server

### Step 2: Namespace resolution (lines 65-76)

```go
if namespace == "" {
    namespace = os.Getenv("OPERATOR_NAMESPACE")
}
if namespace == "" {
    setupLog.Error(fmt.Errorf("namespace not set"), "...")
    os.Exit(1)
}

applicationsNamespace := os.Getenv("APPLICATIONS_NAMESPACE")
if applicationsNamespace == "" {
    applicationsNamespace = namespace
}
```

The operator requires a namespace to work in. It checks the `--namespace` flag
first, then the `OPERATOR_NAMESPACE` env var, and exits if neither is set. The
`APPLICATIONS_NAMESPACE` determines where Dashboard workloads are deployed --
this may differ from where the operator itself runs.

### Step 3: Manager creation (lines 78-105)

```go
mgr, err := ctrl.NewManager(ctrl.GetConfigOrDie(), ctrl.Options{
    Scheme: scheme,
    Metrics: metricsserver.Options{
        BindAddress:   metricsAddr,
        SecureServing: secureMetrics,
        // TLS config...
    },
    HealthProbeBindAddress: probeAddr,
    LeaderElection:         enableLeaderElection,
    LeaderElectionID:       "dashboard-operator.opendatahub.io",
})
```

`ctrl.GetConfigOrDie()` reads the kubeconfig (from `KUBECONFIG` env var or
in-cluster service account). The Manager is configured with the Scheme we
registered earlier, metrics server options, health probe address, and leader
election settings.

### Step 4: Platform detection (lines 107-113)

```go
platform, err := cluster.DetectPlatform(ctx, mgr.GetClient(),
    os.Getenv("ODH_PLATFORM_TYPE"), namespace)
```

Platform detection (from `odh-platform-utilities`) determines whether the
operator is running on OpenShift (RHOAI self-managed, RHOAI managed, ODH) or
plain Kubernetes (xKS). This affects resource naming, manifest overlays, and
feature availability. It is called *once* at startup, not per reconciliation.

### Step 5: Controller registration (lines 115-123)

```go
if err := controller.SetupWithManager(mgr, controller.Options{
    ManifestsBasePath:     manifestsBasePath,
    Platform:              platform,
    Namespace:             namespace,
    ApplicationsNamespace: applicationsNamespace,
}); err != nil {
    setupLog.Error(err, "unable to create controller", "controller", "Dashboard")
    os.Exit(1)
}
```

This registers the `DashboardReconciler` with the Manager. The
`SetupWithManager` function (defined in the controller package) creates the
reconciler, configures its watches, and wires it into the Manager's run loop.

### Step 6: Health checks and start (lines 130-143)

```go
mgr.AddHealthzCheck("healthz", healthz.Ping)
mgr.AddReadyzCheck("readyz", healthz.Ping)

if err := mgr.Start(ctrl.SetupSignalHandler()); err != nil {
    setupLog.Error(err, "problem running manager")
    os.Exit(1)
}
```

`mgr.Start()` is a blocking call. It starts:
- The informer cache (watches for changes)
- All registered controllers
- The metrics server
- The health/readiness server
- The webhook server (if enabled)
- Leader election (if enabled)

It blocks until it receives SIGTERM or SIGINT (via `ctrl.SetupSignalHandler()`),
then performs graceful shutdown.

---

## The Reconciler interface

The Reconciler is a struct that embeds `client.Client` for Kubernetes API
access and holds configuration injected at setup time.

From `dashboard-operator/internal/controller/dashboard_reconciler.go` (lines 72-88):

```go
type Options struct {
    ManifestsBasePath     string
    Platform              cluster.Platform
    Namespace             string
    ApplicationsNamespace string
}

type DashboardReconciler struct {
    client.Client
    Scheme                *runtime.Scheme
    ManifestsBasePath     string
    Platform              cluster.Platform
    Namespace             string
    ApplicationsNamespace string
}
```

Embedding `client.Client` means you can call `r.Get()`, `r.List()`,
`r.Create()` etc. directly on the reconciler -- no need for a separate client
field.

The `Reconcile` method signature (lines 90-100):

```go
func (r *DashboardReconciler) Reconcile(
    ctx context.Context,
    req ctrl.Request,
) (ctrl.Result, error) {
    logger := log.FromContext(ctx)
    logger.Info("Reconciling Dashboard")

    dashboard := &v1alpha1.Dashboard{}
    if err := r.Get(ctx, req.NamespacedName, dashboard); err != nil {
        return ctrl.Result{}, client.IgnoreNotFound(err)
    }
    // ... reconciliation logic ...
}
```

The `req ctrl.Request` contains only a `NamespacedName` -- the namespace and
name of the resource that triggered reconciliation. Your first action is always
to fetch the full resource with `r.Get()`. If the resource was deleted,
`IsNotFound` returns true and you return `nil` (no error, no requeue).

---

## ctrl.Result semantics

The return value of `Reconcile` tells the framework what to do next:

```go
// Done. Don't requeue unless a watch event triggers.
return ctrl.Result{}, nil

// Error. Requeue with exponential backoff (1s, 2s, 4s, 8s, ... up to ~16m).
return ctrl.Result{}, fmt.Errorf("something failed: %w", err)

// Explicit requeue after a duration. Use for polling external state.
return ctrl.Result{RequeueAfter: 10 * time.Second}, nil

// Immediate requeue (rare -- usually means "I changed something, re-check").
return ctrl.Result{Requeue: true}, nil
```

In the Dashboard operator, `RequeueAfter` is used for two cases:
1. When the OpenShift Route is not yet ready (requeue after 10 seconds)
2. When the operator config specifies a `reconcileInterval` for periodic re-sync

The important rule: **never block in Reconcile**. If you need to wait for
something, return `RequeueAfter` and let the framework call you again.

---

## Watches with For() and Owns()

The `SetupWithManager` function at the bottom of `dashboard_reconciler.go`
(lines 942-963) registers which Kubernetes resources trigger reconciliation:

```go
func SetupWithManager(mgr ctrl.Manager, opts Options) error {
    r := &DashboardReconciler{
        Client:                mgr.GetClient(),
        Scheme:                mgr.GetScheme(),
        ManifestsBasePath:     opts.ManifestsBasePath,
        Platform:              opts.Platform,
        Namespace:             opts.Namespace,
        ApplicationsNamespace: opts.ApplicationsNamespace,
    }

    return ctrl.NewControllerManagedBy(mgr).
        For(&v1alpha1.Dashboard{}).
        Owns(&appsv1.Deployment{}).
        Owns(&corev1.Service{}).
        Owns(&corev1.ConfigMap{}).
        Owns(&policyv1.PodDisruptionBudget{}).
        Complete(r)
}
```

### For()

`For(&v1alpha1.Dashboard{})` means "watch all Dashboard CRs." When a Dashboard
resource is created, updated, or deleted, enqueue a reconcile request for it.
This is the primary trigger.

### Owns()

`Owns(&appsv1.Deployment{})` means "also watch Deployments that have an
`ownerReference` pointing to a Dashboard CR." If someone deletes a Deployment
that the operator created, the framework maps that event back to the owning
Dashboard CR and enqueues a reconcile request.

This is critical for self-healing. Without `Owns()`, if someone runs
`kubectl delete deployment odh-dashboard`, the operator would not notice until
the next periodic re-sync.

The Dashboard operator registers ownership for:
- **Deployment** -- the main dashboard pod and module pods
- **Service** -- the dashboard Service
- **ConfigMap** -- the federation config and other ConfigMaps
- **PodDisruptionBudget** -- the PDB for the dashboard pod

### Why not Owns() for everything?

Some resources like ClusterRoles and ClusterRoleBindings are cluster-scoped and
cannot have namespace-scoped owner references. The operator manages these
through label-based discovery during teardown instead.

---

## Client operations

The embedded `client.Client` provides CRUD operations on Kubernetes resources:

```go
// Read a single resource
dashboard := &v1alpha1.Dashboard{}
err := r.Get(ctx, types.NamespacedName{Name: "default-dashboard"}, dashboard)

// List resources with filters
deployments := &appsv1.DeploymentList{}
err := r.List(ctx, deployments,
    client.InNamespace("redhat-ods-applications"),
    client.MatchingLabels{"platform.opendatahub.io/part-of": "dashboard"},
)

// Create a new resource
err := r.Create(ctx, configMap)

// Update an existing resource (full replace)
err := r.Update(ctx, dashboard)

// Patch with a merge patch (partial update)
patch := client.MergeFrom(deploy.DeepCopy())
deploy.Spec.Template.Annotations["hash"] = newHash
err := r.Patch(ctx, &deploy, patch)

// Delete a resource
err := r.Delete(ctx, &deployment)
// Ignore "not found" errors on delete:
err := client.IgnoreNotFound(r.Delete(ctx, &deployment))

// Update the status subresource (does not touch spec)
err := r.Status().Update(ctx, dashboard)
```

The status subresource is important: `r.Status().Update()` only modifies the
`status` field, preventing accidental spec changes. Kubernetes RBAC can grant
separate permissions for `status` and the main resource.

---

## The finalizer pattern

Finalizers solve a problem: how do you clean up external resources when a
Kubernetes resource is deleted? Without a finalizer, the API server deletes the
resource immediately, and your controller never gets a chance to clean up.

With a finalizer:
1. Your controller adds a finalizer string to `metadata.finalizers` when it
   first sees the resource
2. When someone deletes the resource, the API server sets `deletionTimestamp`
   but does *not* remove the resource (because of the finalizer)
3. Your controller sees the `deletionTimestamp`, performs cleanup, then removes
   the finalizer
4. With no finalizers remaining, the API server completes the deletion

From the Dashboard reconciler (lines 101-126):

```go
// Step 2: Handle deletion
if !dashboard.DeletionTimestamp.IsZero() {
    if controllerutil.ContainsFinalizer(dashboard, dashboardFinalizer) {
        // Clean up cross-namespace resources, RBAC, etc.
        if err := r.cleanupCrossNamespaceResources(ctx, dashboard); err != nil {
            return ctrl.Result{}, err
        }
        controllerutil.RemoveFinalizer(dashboard, dashboardFinalizer)
        if err := r.Update(ctx, dashboard); err != nil {
            return ctrl.Result{}, err
        }
    }
    return ctrl.Result{}, nil
}

// Step 3: Add finalizer on first reconcile
if !controllerutil.ContainsFinalizer(dashboard, dashboardFinalizer) {
    controllerutil.AddFinalizer(dashboard, dashboardFinalizer)
    if err := r.Update(ctx, dashboard); err != nil {
        return ctrl.Result{}, err
    }
    return ctrl.Result{}, nil  // Return for a separate reconcile cycle
}
```

The `controllerutil` helpers from controller-runtime manage the finalizer
lifecycle:
- `controllerutil.AddFinalizer(obj, name)` -- adds the string to `metadata.finalizers`
- `controllerutil.RemoveFinalizer(obj, name)` -- removes it
- `controllerutil.ContainsFinalizer(obj, name)` -- checks if present

Note the pattern after adding the finalizer: the method returns immediately
to trigger a new reconcile cycle. This ensures the finalizer is persisted
before proceeding with any resource creation.

---

## Server-Side Apply with deploy.NewDeployer()

The Dashboard operator uses Server-Side Apply (SSA) for deploying Kubernetes
resources. SSA is the modern alternative to the "read-modify-write" pattern.
Instead of fetching a resource, merging changes in your code, and writing it
back, you *declare* the fields you own and let the API server handle merging.

The `odh-platform-utilities` library wraps SSA in a `Deployer`:

```go
deployer := deploy.NewDeployer(
    deploy.WithFieldOwner("dashboard-operator"),
    deploy.WithLabel(labels.PlatformPartOf, strings.ToLower(v1alpha1.DashboardKind)),
    deploy.WithApplyOrder(),
    deploy.WithMergeStrategy(deploymentGVK, deploy.MergeDeployments),
)

err := deployer.Deploy(ctx, deploy.DeployInput{
    Client:    r.Client,
    Owner:     dashboard,          // Sets ownerReference automatically
    Release:   deploy.ReleaseInfo{Type: string(r.Platform)},
    Resources: allResources,       // []unstructured.Unstructured
})
```

Key options:
- `WithFieldOwner("dashboard-operator")` -- identifies this controller's field
  ownership. Other controllers' fields are preserved.
- `WithLabel(...)` -- adds labels to all deployed resources for discovery
- `WithApplyOrder()` -- deploys in dependency order (Namespace before Deployment, etc.)
- `WithMergeStrategy(gvk, fn)` -- custom merge for specific types (Deployments
  need special handling for container lists)

The `Owner` field automatically sets `ownerReference` on deployed resources,
connecting them to the `Owns()` watches and enabling garbage collection when
the Dashboard CR is deleted.

---

## Conditions manager

Kubernetes conventions use `status.conditions` to report the health of a
resource. The Dashboard operator uses the `conditions` package from
`odh-platform-utilities` to manage four conditions:

```go
conditionsMgr := conditions.NewManager(dashboard,
    "Ready",
    "ProvisioningSucceeded",
    "Degraded",
    conditionObservabilityAvailable,  // "ObservabilityAvailable"
)
```

The conditions manager provides methods:
- `MarkTrue(name, reason, message)` -- set condition status to True
- `MarkFalse(name, reason, message)` -- set condition status to False
- `IsHappy()` -- returns true if all conditions indicate a healthy state

The overall phase (Ready vs NotReady) is derived from condition happiness:

```go
if conditionsMgr.IsHappy() {
    dashboard.Status.Phase = common.PhaseReady
} else {
    dashboard.Status.Phase = common.PhaseNotReady
}
```

This follows the Kubernetes convention where conditions provide detailed status
and the phase provides a summary. Users see the phase in `kubectl get`:

```
NAME                MANAGEMENT   PHASE   READY   URL                              AGE
default-dashboard   Managed      Ready   True    https://dashboard.example.com    5m
```

---

## controller-gen: generating CRDs from Go structs

The `controller-gen` tool reads kubebuilder markers in your Go struct tags and
generates CRD YAML. This means the CRD schema is defined *in Go code*, not in
hand-written YAML.

Example markers from `dashboard-operator/api/v1alpha1/dashboard_types.go`:

```go
// +kubebuilder:validation:Enum=Managed;Unmanaged;Removed
type ManagementState string

// +kubebuilder:validation:MaxLength=253
// +kubebuilder:validation:Pattern=`^([a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?\.)+[a-zA-Z]{2,}$`
Domain string `json:"domain"`

// +kubebuilder:default=Sidecar
DeploymentMode DeploymentMode `json:"deploymentMode,omitempty"`
```

CEL (Common Expression Language) validation for cross-field rules:

```go
// +kubebuilder:validation:XValidation:rule="self.metadata.name == 'default-dashboard'",
//   message="Dashboard must be named 'default-dashboard'"
// +kubebuilder:validation:XValidation:rule="!has(self.spec.observability) || ...",
//   message="observability requires persesService when enabled"
```

To regenerate after modifying types:

```bash
cd dashboard-operator
make generate    # Regenerates zz_generated.deepcopy.go
make manifests   # Regenerates config/crd/bases/*.yaml
```

The generated CRD YAML in `config/crd/bases/` should never be hand-edited.
It is also copied into the Helm chart via `make sync-chart-crds`.

---

## The export_test.go pattern

Go's test isolation rule says that `_test.go` files can only be in one of two
packages: the same package as the code under test, or a `_test` suffix package.
The Dashboard operator's test files use the same package (`package controller`)
which gives full access to unexported symbols.

But sometimes you want integration tests in a separate `_test` package that
still need access to private functions. The solution is `export_test.go` -- a
non-test file (it has no `_test` in its name... wait, it does) that lives in
the main package and re-exports private symbols.

Actually, the trick is that `export_test.go` *is* compiled only during testing
(any file ending in `_test.go`), but it uses `package controller` (not
`package controller_test`). This lets it reference unexported symbols and
export them as public variables/functions:

From `dashboard-operator/internal/controller/export_test.go`:

```go
package controller

// Re-export private functions for white-box testing
var ComputeFederationConfigHash = computeFederationConfigHash
var MainDashboardDeploymentName = mainDashboardDeploymentName

func BuildFederationConfigMap(
    r *DashboardReconciler,
    statuses map[string]v1alpha1.ModuleStatus,
    dashboard *v1alpha1.Dashboard,
) (*corev1.ConfigMap, error) {
    return r.buildFederationConfigMap(statuses, dashboard)
}

func SetOperatorDeploymentName(name string) (restore func()) {
    old := operatorDeploymentName
    operatorDeploymentName = name
    return func() { operatorDeploymentName = old }
}
```

Key patterns:
- **Variable aliasing**: `var ComputeFederationConfigHash = computeFederationConfigHash`
  creates a public variable that points to the private function
- **Wrapper functions**: For methods on unexported types, write a public wrapper
- **Test helpers with restore**: `SetOperatorDeploymentName` modifies package
  state and returns a restore function for cleanup (use with `defer`)

This pattern is common in the Go standard library and in controller-runtime
itself.

---

## Putting it all together

Here is the complete flow when the Dashboard operator starts:

```
main.go:
  1. init()          -> Register types in Scheme
  2. flag.Parse()    -> Read CLI flags
  3. ctrl.NewManager -> Create Manager with Scheme, metrics, health
  4. DetectPlatform  -> Determine OpenShift vs xKS
  5. SetupWithManager -> Register DashboardReconciler
     -> For(Dashboard)
     -> Owns(Deployment, Service, ConfigMap, PDB)
  6. mgr.Start()     -> BLOCKS

When a Dashboard CR appears:
  7. Controller sees watch event
  8. Enqueues reconcile request
  9. Calls DashboardReconciler.Reconcile(ctx, req)
  10. Reconciler:
      a. Fetches Dashboard CR
      b. Handles deletion/finalizer
      c. Renders kustomize manifests
      d. Deploys via SSA
      e. Extracts URL, resolves modules
      f. Updates status conditions
      g. Returns ctrl.Result
```

---

## Key takeaways

1. **Scheme maps Go types to GVKs** -- register everything in `init()` before the Manager starts.

2. **Manager owns the process** -- create it once, register controllers and webhooks, call `Start()` to block.

3. **Reconcile is idempotent** -- it can be called at any time for any reason. It must converge to the desired state without side effects from repeated calls.

4. **ctrl.Result controls requeue** -- `{}, nil` means done; `{}, err` means retry with backoff; `{RequeueAfter: d}, nil` means poll.

5. **For() watches the primary resource; Owns() watches created resources** -- together they ensure the controller reacts to all relevant changes.

6. **SSA with field ownership** avoids read-modify-write races and plays well with other controllers managing different fields on the same resource.

7. **Finalizers enable cleanup** -- add early, remove after cleanup, return between steps for separate reconcile cycles.

8. **export_test.go** gives test code access to private symbols without breaking package encapsulation for production consumers.

---

## Next

[Part 8: ODH Operator Connection](./08-odh-operator-connection.md) -- how the
dashboard-operator connects to the ODH operator's two-level architecture.
