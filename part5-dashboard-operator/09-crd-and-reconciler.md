# Part 9: CRD and Reconciler Deep Dive

## What you'll learn

- The full Dashboard CRD schema: spec, status, kubebuilder markers, and CEL validation
- How the Dashboard type implements the PlatformObject interface
- The 14-step reconciliation pipeline in detail
- Two deployment modes: Sidecar and Standalone
- How `managementState: Removed` tears down the operand while preserving the CR
- Cross-namespace cleanup and the limitations of owner references
- The teardown pipeline and label-based resource discovery

---

## The Dashboard CRD

The Dashboard CRD is defined in
`dashboard-operator/api/v1alpha1/dashboard_types.go` (255 lines). It is a
**cluster-scoped singleton** -- only one Dashboard resource can exist in the
entire cluster, and it must be named `default-dashboard`.

### Constants (lines 8-12)

```go
const (
    DashboardComponentName = "dashboard"
    DashboardInstanceName  = "default-dashboard"
    DashboardKind          = "Dashboard"
)
```

These constants are used throughout the codebase for label values, resource
naming, and owner reference construction.

### Enums (lines 16-39)

The CRD defines three enum types:

```go
// Module override state
type ModuleOverrideState string
const (
    ModuleEnabled  ModuleOverrideState = "Enabled"
    ModuleDisabled ModuleOverrideState = "Disabled"
)

// Module phase (status field)
type ModulePhase string
const (
    ModulePhaseDeployed    ModulePhase = "Deployed"
    ModulePhaseNotDeployed ModulePhase = "NotDeployed"
    ModulePhaseDegraded    ModulePhase = "Degraded"
    ModulePhaseDisabled    ModulePhase = "Disabled"
)

// Deployment mode
type DeploymentMode string
const (
    DeploymentModeSidecar    DeploymentMode = "Sidecar"
    DeploymentModeStandalone DeploymentMode = "Standalone"
)
```

`ModuleOverrideState` is for spec (what the admin wants). `ModulePhase` is
for status (what is actually happening). This distinction between desired
state and observed state is fundamental to Kubernetes design.

### GatewaySpec (lines 46-51)

```go
type GatewaySpec struct {
    // +kubebuilder:validation:MaxLength=253
    // +kubebuilder:validation:Pattern=`^([a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?\.)+[a-zA-Z]{2,}$`
    Domain string `json:"domain"`
}
```

The gateway domain controls the dashboard's external URL. The validation
markers enforce FQDN format at admission time -- invalid domains are rejected
before the reconciler ever sees them.

### ComponentAvailability (lines 57-65)

```go
type ComponentAvailability struct {
    // +kubebuilder:validation:Enum=Managed;Unmanaged;Removed
    ManagementState string `json:"managementState"`
}
```

This is the bridge from the ODH Operator. Each entry in the `Components` map
(keyed by DSC component name like `"modelregistry"` or `"aipipelines"`)
carries a ManagementState that the module resolver uses to decide which UI
modules to deploy.

### ModuleOverride (lines 71-78)

```go
type ModuleOverride struct {
    // +kubebuilder:validation:Enum=Enabled;Disabled
    // +optional
    State ModuleOverrideState `json:"state,omitempty"`
}
```

Explicit per-module enable/disable. This overrides the automatic resolution
from DSC components. For example, you could have `aipipelines: Managed` but
still disable `automl` via `spec.modules.automl.state: Disabled`.

### ObservabilitySpec (lines 96-126)

```go
type ObservabilitySpec struct {
    Enabled       bool           `json:"enabled"`
    PersesService *ServiceTarget `json:"persesService,omitempty"`
}

type ServiceTarget struct {
    Name      string `json:"name"`
    Namespace string `json:"namespace"`
    // +kubebuilder:default=8080
    Port      int32  `json:"port,omitempty"`
}
```

Controls whether the Dashboard deploys Perses dashboards for observability.
The `ServiceTarget` points to an external Perses instance. Note the
`+kubebuilder:default=8080` marker -- if the user omits the port, the API
server fills in 8080 at admission time.

### DashboardSpec (lines 148-179)

```go
type DashboardSpec struct {
    // Inherits ManagementState field (Managed/Removed)
    common.ManagementSpec `json:",inline"`

    Gateway       *GatewaySpec                        `json:"gateway,omitempty"`
    Components    map[string]ComponentAvailability     `json:"components,omitempty"`
    Modules       map[string]ModuleOverride            `json:"modules,omitempty"`
    Observability *ObservabilitySpec                   `json:"observability,omitempty"`

    // +kubebuilder:default=Sidecar
    DeploymentMode DeploymentMode `json:"deploymentMode,omitempty"`
}
```

The `json:",inline"` tag on `ManagementSpec` means its fields are promoted to
the top level of `spec`. So the CR has `spec.managementState`, not
`spec.managementSpec.managementState`. This is the Go equivalent of spreading
props in React.

`DeploymentMode` defaults to `Sidecar`. In Sidecar mode, all BFF modules run
as containers in the main dashboard pod. In Standalone mode, each module gets
its own Deployment.

### DashboardStatus (lines 183-201)

```go
type DashboardStatus struct {
    common.Status                 `json:",inline"`
    common.ComponentReleaseStatus `json:",inline"`

    URL             string                        `json:"url,omitempty"`
    ModuleStatuses  map[string]ModuleStatus        `json:"moduleStatuses,omitempty"`
    Distribution    *Distribution                  `json:"distribution,omitempty"`
}
```

The status embeds two types inline:
- `common.Status` provides `Phase`, `Conditions`, and `ObservedGeneration`
- `common.ComponentReleaseStatus` provides version/release tracking

The `ModuleStatuses` map gives per-module health information:

```yaml
status:
  phase: Ready
  url: https://dashboard.apps.cluster.example.com
  moduleStatuses:
    modelRegistry:
      phase: Deployed
      reason: Deployed
      message: Module container deployed
    mlflow:
      phase: Disabled
      reason: ComponentNotAvailable
      message: Required DSC component "mlflowoperator" is not available
```

### CEL validation (lines 203-222)

```go
// +kubebuilder:validation:XValidation:rule="self.metadata.name == 'default-dashboard'",
//   message="Dashboard must be named 'default-dashboard'"
// +kubebuilder:validation:XValidation:rule="!has(self.spec.observability) || !self.spec.observability.enabled || has(self.spec.observability.persesService)",
//   message="observability requires persesService when enabled"
type Dashboard struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`
    Spec              DashboardSpec   `json:"spec,omitempty"`
    Status            DashboardStatus `json:"status,omitempty"`
}
```

CEL validation runs in the API server at admission time, before the reconciler
ever sees the resource. The two rules enforce:

1. **Singleton naming**: The Dashboard must be named `default-dashboard`. Any
   other name is rejected. This prevents multiple Dashboard instances.

2. **Cross-field consistency**: If observability is enabled, `persesService`
   must be provided. This catches configuration errors early.

CEL is like a Zod schema for Kubernetes -- declarative validation that runs
at the API boundary, not in your business logic.

### PlatformObject interface (lines 224-242)

```go
func (d *Dashboard) GetStatus() *common.Status {
    return &d.Status.Status
}

func (d *Dashboard) GetConditions() []common.Condition {
    return d.Status.Conditions
}

func (d *Dashboard) SetConditions(conditions []common.Condition) {
    d.Status.Conditions = conditions
}

func (d *Dashboard) GetReleaseStatus() *common.ComponentReleaseStatus {
    return &d.Status.ComponentReleaseStatus
}

func (d *Dashboard) SetReleaseStatus(status common.ComponentReleaseStatus) {
    d.Status.ComponentReleaseStatus = status
}
```

These methods satisfy the `PlatformObject` interface from
`odh-platform-utilities`. This lets shared utility code (conditions manager,
release tracking) work with any component's CRD without knowing the specific
type.

---

## The 14-step reconciliation pipeline

The `Reconcile` method in
`dashboard-operator/internal/controller/dashboard_reconciler.go` (lines 90-229)
implements a structured pipeline. Each step has a specific responsibility and
clear ordering.

### Step 1: Fetch the CR (lines 90-99)

```go
dashboard := &v1alpha1.Dashboard{}
if err := r.Get(ctx, req.NamespacedName, dashboard); err != nil {
    return ctrl.Result{}, client.IgnoreNotFound(err)
}
```

The reconciler fetches the full Dashboard resource. If it was deleted (404),
`client.IgnoreNotFound` converts the error to nil -- meaning "done, no requeue."
This is idiomatic: a deleted resource needs no reconciliation.

### Step 2: Handle deletion (lines 101-117)

```go
if !dashboard.DeletionTimestamp.IsZero() {
    if controllerutil.ContainsFinalizer(dashboard, dashboardFinalizer) {
        if err := r.cleanupCrossNamespaceResources(ctx, dashboard); err != nil {
            return ctrl.Result{}, err
        }
        if err := r.cleanupRayDashboardGatewayRBAC(ctx); err != nil {
            return ctrl.Result{}, err
        }
        controllerutil.RemoveFinalizer(dashboard, dashboardFinalizer)
        if err := r.Update(ctx, dashboard); err != nil {
            return ctrl.Result{}, err
        }
    }
    return ctrl.Result{}, nil
}
```

When a Dashboard CR is deleted, the API server sets `DeletionTimestamp` but does
not remove the resource because of the finalizer. The reconciler cleans up
cross-namespace resources (which cannot be garbage-collected by owner
references), removes the finalizer, and the API server completes the deletion.

### Step 3: Add finalizer (lines 118-126)

```go
if !controllerutil.ContainsFinalizer(dashboard, dashboardFinalizer) {
    controllerutil.AddFinalizer(dashboard, dashboardFinalizer)
    if err := r.Update(ctx, dashboard); err != nil {
        return ctrl.Result{}, err
    }
    return ctrl.Result{}, nil
}
```

On the first reconcile of a new Dashboard CR, the finalizer is added and the
method returns immediately. This triggers a new reconcile cycle, ensuring the
finalizer is persisted before any resources are created. This two-phase
approach prevents a race where resources are created but the finalizer is not
yet persisted (crash between creation and update would leave orphaned
resources).

### Step 4: Handle Removed state (lines 128-170)

```go
if dashboard.Spec.ManagementState == "Removed" {
    // Tear down all managed resources
    if err := r.teardownManagedResources(ctx); err != nil {
        return ctrl.Result{}, fmt.Errorf("tearing down resources: %w", err)
    }
    // Clean up cross-namespace resources
    if err := r.cleanupCrossNamespaceResources(ctx, dashboard); err != nil {
        return ctrl.Result{}, err
    }
    // Clear status
    dashboard.Status.URL = ""
    dashboard.Status.ModuleStatuses = nil
    // Set conditions
    conditionsMgr.MarkFalse("ProvisioningSucceeded", "Removed", "...")
    conditionsMgr.MarkFalse("Ready", "Removed", "...")
    // Update status
    dashboard.Status.Phase = common.PhaseNotReady
    return ctrl.Result{}, r.Status().Update(ctx, dashboard)
}
```

`Removed` is different from deletion. The Dashboard CR *remains* in the
cluster, but all deployed resources are torn down. This is useful for
temporarily disabling Dashboard without losing the CR's configuration and
status history.

### Step 5: Read operator config (config.go)

```go
opConfig := readOperatorConfig(ctx, r.Client, r.Namespace)
```

Reads the `dashboard-operator-config` ConfigMap for runtime configuration
like `reconcileInterval`. A missing or malformed ConfigMap returns zero-value
defaults -- it never blocks reconciliation.

### Step 6: Read distribution config

```go
dist, err := readDistributionConfig(ctx, r.Client, r.Namespace)
```

Reads the `odh-dashboard-config` ConfigMap for distribution identity (name
and version). This information is displayed in the dashboard's about page.

### Step 7: Read platform version

```go
platformVersion, err := readPlatformVersion(ctx, r.Client, r.Namespace)
```

Reads the platform version from the same ConfigMap. Used for status reporting.

### Step 8: Create conditions manager

```go
conditionsMgr := conditions.NewManager(dashboard,
    "Ready",
    "ProvisioningSucceeded",
    "Degraded",
    conditionObservabilityAvailable,
)
```

Initializes the conditions manager with four condition types. The manager
tracks changes and efficiently updates only modified conditions.

### Step 9: Branch on deployment mode (line 199)

```go
reconcileErr := r.reconcile(ctx, dashboard, conditionsMgr, opConfig)
```

The `reconcile` helper (lines 231-242) dispatches based on `DeploymentMode`:

```go
func (r *DashboardReconciler) reconcile(ctx context.Context,
    dashboard *v1alpha1.Dashboard,
    conditionsMgr *conditions.Manager,
    opConfig OperatorConfig,
) error {
    switch dashboard.Spec.DeploymentMode {
    case v1alpha1.DeploymentModeSidecar:
        return r.reconcileSidecar(ctx, dashboard, conditionsMgr, opConfig)
    default:
        return r.reconcileStandalone(ctx, dashboard, conditionsMgr, opConfig)
    }
}
```

### Step 10: Extract Dashboard URL

Inside the mode-specific reconciler, the dashboard URL is extracted from either
the Gateway spec domain or the OpenShift Route:

```go
url, err := r.reconcileURL(ctx, dashboard)
```

If the Route is not yet ready (common during initial deployment), the
reconciler requeues after 10 seconds.

### Step 11: Resolve module statuses

```go
statuses := resolveModuleStatuses(&dashboard.Spec)
```

The three-pass module resolution algorithm (covered in Part 10) determines
which modules should be deployed, disabled, or degraded.

### Step 12: Set release status

```go
releases := buildComponentReleases(Version, dashboard, platform)
dashboard.SetReleaseStatus(releases)
```

Records the operator version and component versions for the release status.

### Step 13: Compute phase

```go
if conditionsMgr.IsHappy() {
    dashboard.Status.Phase = common.PhaseReady
} else {
    dashboard.Status.Phase = common.PhaseNotReady
}
```

The overall phase is derived from condition happiness. If any condition is
unhealthy, the phase is NotReady.

### Step 14: Update status

```go
if err := r.Status().Update(ctx, dashboard); err != nil {
    return ctrl.Result{}, fmt.Errorf("updating status: %w", err)
}
```

The final step persists all status changes (conditions, phase, URL, module
statuses, distribution info) to the API server. This uses the status
subresource, which is a separate RBAC permission from the main resource.

---

## Two deployment modes

### Sidecar mode (default)

In Sidecar mode, all BFF modules run as containers in a single pod alongside
the dashboard frontend and backend:

```
Pod: odh-dashboard
├── Container: odh-dashboard       (frontend + backend, port 8080)
├── Container: kube-rbac-proxy     (auth proxy)
├── Container: core-bff            (Go BFF, port 8943)
├── Container: gen-ai-ui           (Gen AI BFF, port 8143)
├── Container: model-registry-ui   (Model Registry BFF, port 8043)
├── Container: maas-ui             (MaaS BFF, port 8243)
└── ... more module containers
```

The `reconcileSidecar` method (lines 244-358):
1. Applies kustomize params (image references, gateway config)
2. Renders kustomize manifests (base + platform overlay + sidecar overlay)
3. Sanitizes probe handlers on live deployments (SSA conflict prevention)
4. Deploys rendered resources via SSA
5. Reconciles observability (Perses dashboards)
6. Extracts the dashboard URL
7. Resolves module statuses
8. Overlays container readiness (marks modules as Degraded if their
   container is in CrashLoopBackOff or ImagePullBackOff)
9. Sets requeue interval if configured

### Standalone mode

In Standalone mode, the main pod has only 3 containers (frontend, RBAC proxy,
core-bff). Each enabled BFF module gets its own Deployment:

```
Pod: odh-dashboard (core)
├── Container: odh-dashboard
├── Container: kube-rbac-proxy
└── Container: core-bff

Pod: odh-dashboard-gen-ai-ui
└── Container: gen-ai-ui

Pod: odh-dashboard-model-registry-ui
└── Container: model-registry-ui
```

The `reconcileStandalone` method (lines 402-546):
1. Cleans up sidecar-specific resources (for Sidecar-to-Standalone migration)
2. Deploys core manifests (standalone overlay -- 3-container pod)
3. Resolves module statuses
4. Deploys per-module manifests via kustomize (from `manifests/modules/<slug>/`)
5. Garbage-collects resources for disabled modules
6. Overlays standalone readiness (checks per-module Deployment health)
7. Reconciles observability
8. Deploys the federation ConfigMap
9. Patches the federation hash annotation on the main Deployment
10. Extracts the dashboard URL
11. Checks for degraded modules

The federation ConfigMap is critical in Standalone mode -- it tells the
frontend where to find each module's `remoteEntry.js` and BFF API endpoint.

---

## managementState: Removed

`managementState: Removed` is a soft delete. The Dashboard CR stays in the
cluster with all its configuration, but the operand (deployed resources) is
torn down.

```yaml
apiVersion: components.platform.opendatahub.io/v1alpha1
kind: Dashboard
metadata:
  name: default-dashboard
spec:
  managementState: Removed     # <-- Tear down everything
  deploymentMode: Standalone
  components:
    modelregistry:
      managementState: Managed
```

When the reconciler encounters `Removed`:
1. Calls `teardownManagedResources()` to delete all labeled resources
2. Calls `cleanupCrossNamespaceResources()` for resources in other namespaces
3. Clears `status.url` and `status.moduleStatuses`
4. Sets conditions to reflect the removed state
5. Returns without creating any resources

To restore, change `managementState` back to `Managed`. The next reconcile
cycle deploys everything from scratch.

---

## Cross-namespace cleanup

Kubernetes owner references only work within a single namespace (or from
cluster-scoped to namespace-scoped). The Dashboard operator deploys resources
into multiple namespaces:

- Application namespace (e.g., `redhat-ods-applications`) -- main resources
- Observability namespace (e.g., `redhat-ods-monitoring`) -- Perses dashboards
- `openshift-ingress` -- Ray gateway RBAC

Resources in the observability namespace and `openshift-ingress` cannot have
owner references pointing to resources in the application namespace. So the
operator uses label-based discovery for cleanup:

From `dashboard_reconciler.go` (lines 671-745):

```go
func (r *DashboardReconciler) cleanupCrossNamespaceResources(
    ctx context.Context,
    dashboard *v1alpha1.Dashboard,
) error {
    obsNamespace := ""
    if dashboard.Spec.Observability != nil &&
        dashboard.Spec.Observability.PersesService != nil {
        obsNamespace = dashboard.Spec.Observability.PersesService.Namespace
    }

    if obsNamespace != "" {
        // Delete Services, ConfigMaps, NetworkPolicies in obs namespace
        // Delete PersesDashboard CRs in obs namespace
    }
    return nil
}
```

The cleanup iterates over known resource types, lists them by label, and
deletes matching resources. This is more manual than owner-reference-based
garbage collection, but it is the only option for cross-namespace resources.

---

## The teardown pipeline

The `teardownManagedResources` method (lines 750-871) is the most complex
cleanup operation. It deletes *all* resources labeled with
`platform.opendatahub.io/part-of=dashboard`, but with important safeguards:

### Self-protection

The operator must not delete its own Deployment, ServiceAccount, or RBAC
resources. These are protected by name:

```go
func operatorOwnedResourceNames() map[string]bool {
    return map[string]bool{
        operatorDeploymentName:                     true,
        operatorDeploymentName + "-sa":             true,
        operatorDeploymentName + "-role":           true,
        operatorDeploymentName + "-rolebinding":    true,
    }
}
```

During teardown, resources matching these names are skipped.

### Ordered deletion

Resources are deleted in reverse dependency order:
1. Deployments (stops workloads)
2. Services (removes endpoints)
3. ConfigMaps, Secrets (removes config)
4. ServiceAccounts (removes identity)
5. NetworkPolicies (removes network rules)
6. ClusterRoles, ClusterRoleBindings (removes RBAC)
7. PodDisruptionBudgets (removes PDB)

This ordering prevents cascading errors (e.g., deleting a ServiceAccount
while pods are still running and referencing it).

### Label-based discovery

Rather than maintaining a list of created resources, teardown discovers them
by label:

```go
matchLabels := client.MatchingLabels{
    labels.PlatformPartOf: strings.ToLower(v1alpha1.DashboardKind),
}

var deployments appsv1.DeploymentList
if err := r.List(ctx, &deployments, matchLabels, inNamespace); err != nil {
    // handle error
}
for i := range deployments.Items {
    if protected[deployments.Items[i].Name] {
        continue
    }
    if err := r.Delete(ctx, &deployments.Items[i]); err != nil {
        // handle error
    }
}
```

This pattern is robust against resource drift -- even if the operator missed
creating a resource in a previous cycle, teardown still finds and deletes it
as long as it has the correct label.

### The extractItems helper

The `extractItems` function (lines 874-939) is a type-switch helper that
converts typed Kubernetes list objects into `[]client.Object`:

```go
func extractItems(list client.ObjectList) ([]client.Object, error) {
    switch l := list.(type) {
    case *appsv1.DeploymentList:
        items := make([]client.Object, len(l.Items))
        for i := range l.Items {
            items[i] = &l.Items[i]
        }
        return items, nil
    case *corev1.ServiceList:
        // ...
    }
}
```

This exists because Go's type system does not allow generic iteration over
different list types. Each `*XList` type has an `Items` field of type `[]X`,
but there is no common interface for accessing it. The type switch is the
idiomatic Go solution (until generics mature further).

---

## Key takeaways

1. **The Dashboard CRD is a cluster-scoped singleton** enforced by CEL validation. Only one can exist, named `default-dashboard`.

2. **Spec vs. Status separation** is strict: spec holds desired state (what the admin wants), status holds observed state (what is actually happening). Never write to spec from the reconciler.

3. **The 14-step pipeline has clear ordering**: fetch, handle deletion, add finalizer, check Removed, read config, branch on mode, deploy, update status. Each step depends on the previous.

4. **Two deployment modes** serve different use cases: Sidecar (single pod, simpler networking) and Standalone (separate pods, independent scaling and rolling updates per module).

5. **Removed != Deleted**: `managementState: Removed` tears down the operand but preserves the CR. Deletion removes the CR entirely and triggers finalizer cleanup.

6. **Cross-namespace resources** cannot use owner references and require label-based cleanup. This is a fundamental Kubernetes limitation.

7. **Teardown self-protects** by skipping the operator's own resources. Without this, the operator would delete itself during a Removed transition.

---

## Next

[Part 10: Modules and Federation](./10-modules-and-federation.md) --
the module registry, three-pass dependency resolution, and the federation
ConfigMap.
