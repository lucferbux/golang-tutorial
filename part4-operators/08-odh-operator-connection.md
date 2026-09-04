# Part 8: The ODH Operator Connection

## What you'll learn

- The two-level operator architecture: ODH Operator and Dashboard Module Controller
- What the ModuleHandler does: IsEnabled, BuildModuleCR, and NewHandler
- How DataScienceCluster (DSC) component state flows into `spec.components`
- The full lifecycle from admin creating a DSC to the dashboard being deployed
- Why the dashboard-operator does not read the DSC directly
- How this decoupling insulates the dashboard from ODH operator schema changes

---

## The two-level operator architecture

The Dashboard does not manage its own lifecycle. It does not decide whether it
should exist, which namespace to deploy into, or what platform features are
available. Those decisions are made by a *different* operator -- the ODH
Operator -- which lives in a separate repository.

This creates a two-level hierarchy:

```
Level 1: ODH Operator (opendatahub-io/opendatahub-operator repo)
    |
    |-- Watches: DataScienceCluster (DSC) CRs
    |-- Decides: Should Dashboard be deployed? With what config?
    |-- Creates: Dashboard CR + deploys dashboard-operator Deployment
    |
    v
Level 2: Dashboard Module Controller (this repo: dashboard-operator/)
    |
    |-- Watches: Dashboard CRs
    |-- Decides: How should Dashboard be configured?
    |-- Creates: Deployments, Services, RBAC, ConfigMaps, NetworkPolicies
```

Think of it like a franchise model. The ODH Operator is corporate headquarters:
it decides which stores (components) to open and provides the high-level
configuration. The Dashboard operator is the local store manager: it knows how
to actually run the store -- hiring staff (Deployments), setting up the counter
(Services), configuring the registers (ConfigMaps).

### The repositories

| Repository | What it contains |
|-----------|------------------|
| `opendatahub-io/opendatahub-operator` | The ODH Operator that manages all components (Dashboard, Model Registry, Pipelines, etc.) |
| `opendatahub-io/odh-dashboard` | The Dashboard application code AND the Dashboard Module Controller (`dashboard-operator/`) |

The dashboard-operator code lives *in this repo* rather than in the
opendatahub-operator repo because it is tightly coupled to the Dashboard's
manifest layouts, container naming conventions, and feature flags. When the
Dashboard team adds a new module or changes a manifest structure, they update
the controller in the same PR.

---

## The ModuleHandler interface

Each component in the ODH Operator implements a **ModuleHandler** -- a simple
interface that bridges the gap between the platform-level DSC configuration
and the component-specific CR.

The ModuleHandler has three methods:

### 1. NewHandler()

```go
func NewHandler() *Handler
```

Factory method that creates the handler instance. Called once during ODH
Operator startup when registering all component handlers. This is where
the handler initializes any static configuration it needs.

### 2. IsEnabled(dsc) bool

```go
func (h *Handler) IsEnabled(dsc *dscv1.DataScienceCluster) bool
```

Checks whether the Dashboard component should be deployed based on the
DataScienceCluster CR's configuration. The ODH Operator calls this during
its own reconciliation loop to determine which components need attention.

For Dashboard, this typically checks:
- Whether the Dashboard component is set to `Managed` in the DSC spec
- Whether the platform supports Dashboard (not all configurations do)

If `IsEnabled` returns `false`, the ODH Operator will not deploy the
dashboard-operator and may clean up existing Dashboard resources.

### 3. BuildModuleCR(...)

```go
func (h *Handler) BuildModuleCR(
    dsc *dscv1.DataScienceCluster,
    dsci *dsciv1.DSCInitialization,
    platform cluster.Platform,
    // ... additional context
) (*v1alpha1.Dashboard, error)
```

This is where the magic happens. `BuildModuleCR` takes the high-level DSC
configuration and *projects* it onto a Dashboard CR's spec. It constructs the
full `DashboardSpec` including:

- **Gateway configuration** -- domain settings from the DSC/DSCI
- **Components map** -- which DSC components are available (see next section)
- **Observability settings** -- whether Perses is deployed and where
- **Module overrides** -- any explicit enable/disable from the DSC
- **Deployment mode** -- Sidecar or Standalone

The resulting Dashboard CR is what the dashboard-operator watches and
reconciles.

---

## How DSC component availability flows into spec.components

The `Components` field in `DashboardSpec` is the bridge between what the ODH
Operator knows about the platform and what the dashboard-operator needs for
module resolution.

From `dashboard-operator/api/v1alpha1/dashboard_types.go` (lines 57-65, 148-179):

```go
// ComponentAvailability describes whether a DSC component is available.
type ComponentAvailability struct {
    // ManagementState indicates whether this component is Managed,
    // Unmanaged, or Removed.
    // +kubebuilder:validation:Enum=Managed;Unmanaged;Removed
    ManagementState string `json:"managementState"`
}

type DashboardSpec struct {
    common.ManagementSpec `json:",inline"`
    Gateway               *GatewaySpec                        `json:"gateway,omitempty"`
    Components            map[string]ComponentAvailability     `json:"components,omitempty"`
    Modules               map[string]ModuleOverride            `json:"modules,omitempty"`
    Observability         *ObservabilitySpec                   `json:"observability,omitempty"`
    DeploymentMode        DeploymentMode                       `json:"deploymentMode,omitempty"`
}
```

The `Components` map uses DSC component names as keys (e.g., `"modelregistry"`,
`"aipipelines"`, `"mlflowoperator"`, `"trustyai"`) and their availability as
values. Each entry has a `ManagementState` that can be:

- **Managed** -- the component is actively deployed and managed by the ODH Operator
- **Unmanaged** -- the component exists but is not managed (user-installed)
- **Removed** -- the component has been removed or was never deployed

The dashboard-operator uses this map in its module resolution algorithm (covered
in Part 10) to decide which UI modules to deploy. For example:

```
DSC says modelregistry is "Managed"
  -> Dashboard operator deploys the model-registry-ui module

DSC says aipipelines is "Removed"
  -> Dashboard operator disables automl and autorag modules
     (they require the aipipelines component)
```

### Example Components map

Here is what a typical `spec.components` looks like in a Dashboard CR:

```yaml
spec:
  components:
    modelregistry:
      managementState: Managed
    aipipelines:
      managementState: Managed
    mlflowoperator:
      managementState: Removed
    trustyai:
      managementState: Managed
```

This tells the dashboard-operator:
- Model Registry is available -> deploy model-registry-ui
- AI Pipelines is available -> deploy automl, autorag (if other deps met)
- MLflow Operator is not available -> disable mlflow module
- TrustyAI is available -> deploy eval-hub module

---

## The lifecycle flow

Let's trace the complete flow from an admin's action to the dashboard being
deployed:

### Step 1: Admin creates/updates DataScienceCluster CR

```yaml
apiVersion: datasciencecluster.opendatahub.io/v1
kind: DataScienceCluster
metadata:
  name: default-dsc
spec:
  components:
    dashboard:
      managementState: Managed
    modelregistry:
      managementState: Managed
    aipipelines:
      managementState: Managed
```

The admin creates or updates this CR to declare which components should be
deployed in the cluster.

### Step 2: ODH Operator reconciles the DSC

The ODH Operator's reconciler processes the DSC update. For each registered
component (Dashboard, Model Registry, Pipelines, etc.), it:

1. Calls `handler.IsEnabled(dsc)` to check if the component should be deployed
2. If enabled, calls `handler.BuildModuleCR(dsc, dsci, platform, ...)` to
   construct the component's CR

### Step 3: ODH Operator deploys the dashboard-operator

If `IsEnabled` returns true for Dashboard, the ODH Operator:

1. Deploys the `dashboard-operator` Deployment (the Go binary from
   `dashboard-operator/cmd/manager/main.go`)
2. Creates or updates the Dashboard CR using the output of `BuildModuleCR`
3. Ensures the necessary RBAC (ServiceAccount, ClusterRole, ClusterRoleBinding)
   for the dashboard-operator to function

### Step 4: Dashboard-operator watches for Dashboard CR

The dashboard-operator starts up, registers its watches via
`SetupWithManager`, and sees the Dashboard CR. Its `Reconcile` method fires.

### Step 5: Dashboard-operator reconciles

The dashboard-operator's reconciler:

1. Reads `spec.components` to determine which modules are available
2. Reads `spec.modules` for any explicit overrides
3. Resolves module statuses (three-pass algorithm from Part 10)
4. Renders kustomize manifests for the appropriate deployment mode
5. Deploys all managed resources (Deployments, Services, RBAC, ConfigMaps,
   NetworkPolicies) via SSA
6. Updates the Dashboard CR's status with URL, module statuses, and conditions

### Step 6: Dashboard is running

The dashboard frontend, backend, BFF services, and module containers are all
deployed and healthy. The Dashboard CR's status shows:

```yaml
status:
  phase: Ready
  url: https://odh-dashboard-redhat-ods-applications.apps.cluster.example.com
  moduleStatuses:
    modelRegistry:
      phase: Deployed
    genAi:
      phase: Deployed
    automl:
      phase: Deployed
```

---

## The opendatahub-operator repo structure

While you will not work directly in the ODH Operator repo for Dashboard tasks,
understanding its structure helps you see the full picture.

```text
opendatahub-operator/
├── apis/
│   ├── datasciencecluster/v1/    # DataScienceCluster CRD types
│   └── dscinitialization/v1/     # DSCInitialization CRD types
├── controllers/
│   ├── datasciencecluster/       # Main DSC reconciler
│   └── dscinitialization/        # DSCI reconciler (platform setup)
├── components/
│   ├── dashboard/                # Dashboard ModuleHandler
│   ├── modelregistry/            # Model Registry handler
│   ├── datasciencepipelines/     # Data Science Pipelines handler
│   └── ...                       # Other component handlers
└── pkg/
    └── cluster/                  # Platform detection, utility functions
```

Each component in `components/` follows the same ModuleHandler pattern with
three methods. The ODH Operator's main reconciler iterates through all
registered handlers during reconciliation.

The handler pattern was deliberately kept minimal -- just 3 methods. This was
simplified to match the `mlflowoperator` handler shape, making it easy to
add new components without understanding the full ODH Operator internals.

---

## Why two levels?

You might wonder: why not have the ODH Operator directly manage Dashboard
Deployments, Services, and ConfigMaps? Why introduce a second operator?

### Separation of concerns

The ODH Operator makes **platform-level decisions**:
- Should Dashboard exist in this cluster?
- Which platform components are available?
- What is the gateway domain?
- Is observability enabled?

The Dashboard operator makes **application-level decisions**:
- Which modules should be deployed based on available components?
- What container images to use for each module?
- How to configure inter-BFF communication?
- How to structure the federation ConfigMap?
- When to trigger rolling restarts?

The Dashboard team is the domain expert for Dashboard workloads. They know the
manifest structure, the module dependencies, the probe configurations. Encoding
all of that in the ODH Operator would create tight coupling and force every
Dashboard change to go through the ODH Operator release cycle.

### Domain expertise

The dashboard-operator understands concepts that are meaningless to the ODH
Operator:
- Module Federation configuration for dynamic frontend loading
- BFF container port assignments and health check paths
- Sidecar vs. Standalone deployment modes
- Inter-BFF service discovery (genAi needs to know maas's service name)
- Probe handler type conflicts during SSA upgrades

These are Dashboard-internal concerns. The ODH Operator should not need to
know about them.

### Release decoupling

With two levels, the Dashboard team can:
- Change manifest layouts without coordinating with the ODH Operator team
- Add new modules by updating `modules.go` in this repo
- Fix deployment bugs in the dashboard-operator without waiting for an ODH
  Operator release
- Test the full reconciliation loop in isolation

### Analogy for the React developer

If you think in React terms:
- The ODH Operator is like a **layout component** that decides which pages
  exist in the app based on feature flags
- The Dashboard operator is like a **page component** that owns its own state,
  data fetching, and child component rendering
- The Dashboard CR is like **props** passed from the layout to the page

The layout does not reach into the page to manage its internal state. It
passes props and trusts the page to handle the rest.

---

## Decoupling through spec.components

A critical design decision: the dashboard-operator does **not** read the
DataScienceCluster CR directly. It reads the *projected* `spec.components`
map on its own Dashboard CR.

```
DSC (in ODH Operator)          Dashboard CR (in dashboard-operator)
─────────────────────          ────────────────────────────────────
spec:                          spec:
  components:                    components:
    dashboard:                     modelregistry:
      managementState: Managed       managementState: Managed
    modelregistry:                 aipipelines:
      managementState: Managed       managementState: Managed
    aipipelines:
      managementState: Managed
```

The `BuildModuleCR` method in the ODH Operator translates the DSC's component
list into the Dashboard CR's component map. This translation layer provides
several benefits:

### Schema insulation

If the DSC CRD changes its structure (renames a field, adds nesting, changes
the component registration pattern), only the `BuildModuleCR` method in the
ODH Operator needs to be updated. The dashboard-operator's code is unaffected
because it reads from its own stable schema.

### Testability

The dashboard-operator can be tested with any `DashboardSpec` without needing
a real DSC or the ODH Operator. Unit tests in `modules_test.go` construct
`DashboardSpec` structs directly:

```go
spec := v1alpha1.DashboardSpec{
    Components: map[string]v1alpha1.ComponentAvailability{
        "modelregistry": {ManagementState: "Managed"},
        "aipipelines":   {ManagementState: "Removed"},
    },
}
statuses := resolveModuleStatuses(&spec)
```

No DSC, no ODH Operator, no cluster needed.

### Versioning independence

The DSC CRD version and the Dashboard CRD version can evolve independently.
The DSC might move to `v1beta1` or `v2` without requiring any change to the
dashboard-operator's code.

### Single source of truth

From the dashboard-operator's perspective, the Dashboard CR is the *only*
source of truth. It does not need RBAC to read DSCs, does not need to import
the ODH Operator's types, and does not need to handle DSC version skew.

---

## What happens when components change

When an admin changes a component's state in the DSC (e.g., removes Model
Registry), the flow is:

1. Admin updates DSC: `modelregistry.managementState: Removed`
2. ODH Operator reconciles, calls `BuildModuleCR` again
3. `BuildModuleCR` produces a Dashboard CR with
   `components.modelregistry.managementState: Removed`
4. ODH Operator updates the Dashboard CR
5. Dashboard-operator sees the update, re-runs `resolveModuleStatuses`
6. Model Registry module is disabled; its resources are garbage-collected
7. Federation ConfigMap is regenerated without the model-registry entry
8. Main deployment gets a new federation hash annotation, triggering a
   rolling restart to pick up the new ConfigMap

The entire flow is event-driven -- no polling, no cron jobs. Each level
reacts to changes in its watched resources.

---

## Key takeaways

1. **Two-level architecture separates platform decisions from application decisions.** The ODH Operator decides *whether* Dashboard exists; the dashboard-operator decides *how* it runs.

2. **The ModuleHandler interface is deliberately minimal** -- just 3 methods (NewHandler, IsEnabled, BuildModuleCR). This keeps the integration surface small.

3. **spec.components is a projection, not a passthrough.** The ODH Operator translates DSC component state into a format the dashboard-operator understands. This provides schema insulation and version independence.

4. **The dashboard-operator never reads the DSC directly.** This is a conscious design choice for testability, decoupling, and RBAC minimization.

5. **The Dashboard CR is props, not state.** Like React props, it represents the desired configuration passed from a parent. The dashboard-operator's reconciler is the render function that converts those props into cluster resources.

6. **Changes propagate through events, not polling.** Admin updates DSC -> ODH Operator updates Dashboard CR -> dashboard-operator reconciles -> resources converge. Each step is triggered by a Kubernetes watch event.

---

## Next

[Part 9: CRD and Reconciler Deep Dive](../part5-dashboard-operator/09-crd-and-reconciler.md) --
the Dashboard CRD in detail and the 14-step reconciliation pipeline.
