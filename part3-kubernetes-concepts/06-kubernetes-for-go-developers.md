# Part 3.6 -- Kubernetes for Go Developers

## What you'll learn

- Quick refresh on core K8s resources (Pods, Deployments, Services, ConfigMaps, Secrets, Namespaces)
- CRDs (Custom Resource Definitions) -- extending the K8s API with the Dashboard CRD as a concrete example
- Kubebuilder markers for validation, defaults, and print columns
- CEL validation for cross-field rules
- RBAC in depth: ServiceAccounts, Roles, ClusterRoles, Bindings, and SAR/SSAR
- Finalizers -- preventing deletion until cleanup is done
- Owner references and garbage collection
- Server-Side Apply (SSA) -- declarative resource management with field ownership
- Labels and selectors -- the `platform.opendatahub.io/part-of=dashboard` convention
- Status subresource and structured conditions
- K8s Go client libraries: `client-go` vs `controller-runtime`
- Kustomize for manifest rendering and overlays

## Prerequisites

You should have mid-level Kubernetes experience (comfortable with Pods, Deployments, Services, kubectl). This chapter connects your operational K8s knowledge to the Go code in this codebase.

---

## 1. Quick refresh -- core K8s resources

If you've deployed apps to K8s, you know these resources. Here's the 30-second version with how they appear in the dashboard codebase.

| Resource | What it is | Dashboard example |
|---|---|---|
| **Pod** | Smallest deployable unit, one or more containers | The dashboard pod runs `odh-dashboard`, `kube-rbac-proxy`, and `core-bff` containers |
| **Deployment** | Manages Pod replicas, rolling updates | `odh-dashboard` Deployment in the applications namespace |
| **Service** | Stable network endpoint for a set of Pods | `odh-dashboard` Service exposing ports 8443 (frontend) and 4000 (BFF) |
| **ConfigMap** | Non-sensitive configuration data | `odh-dashboard-config` stores feature flags; `federation-configmap` stores module URLs |
| **Secret** | Sensitive data (tokens, certs) | `odh-dashboard-modules-token` for sidecar module auth |
| **Namespace** | Resource isolation boundary | `opendatahub` or `redhat-ods-applications` |

**Routes vs Ingress**: On OpenShift, the dashboard uses a `Route` (OpenShift-specific) for external access. On vanilla K8s (XKS mode), it uses an `Ingress` with the gateway domain from `spec.gateway.domain`.

---

## 2. CRDs -- extending the Kubernetes API

A Custom Resource Definition (CRD) lets you create your own resource types in K8s. Think of it like defining a new table in a database -- once the CRD is installed, you can create, read, update, and delete instances of your custom resource just like built-in resources.

### The Dashboard CRD

The `Dashboard` CRD is defined in `dashboard-operator/api/v1alpha1/dashboard_types.go`. It's the single source of truth for the dashboard's desired state.

```yaml
# What a Dashboard resource looks like when created
apiVersion: dashboard.opendatahub.io/v1alpha1
kind: Dashboard
metadata:
  name: default-dashboard  # Singleton -- only one allowed
spec:
  managementState: Managed
  gateway:
    domain: dashboard.example.com
  deploymentMode: Sidecar
  components:
    modelregistry:
      managementState: Managed
  observability:
    enabled: true
    persesService:
      name: perses
      namespace: observability
      port: 8080
status:
  phase: Ready
  url: https://dashboard.example.com/
  conditions:
    - type: Ready
      status: "True"
  moduleStatuses:
    modelRegistry:
      phase: Deployed
    genAi:
      phase: Deployed
```

### Go type definitions

From `dashboard-operator/api/v1alpha1/dashboard_types.go`:

```go
type DashboardSpec struct {
    // ManagementSpec carries the orchestrator's intent: Managed or Removed.
    common.ManagementSpec `json:",inline"`

    // Gateway configures the ingress point for the dashboard.
    Gateway *GatewaySpec `json:"gateway,omitempty"`

    // Components is a snapshot of DSC component availability.
    Components map[string]ComponentAvailability `json:"components,omitempty"`

    // Modules contains per-module override configuration.
    Modules map[string]ModuleOverride `json:"modules,omitempty"`

    // Observability configures the observability stack integration.
    Observability *ObservabilitySpec `json:"observability,omitempty"`

    // DeploymentMode controls how BFF modules are deployed.
    // +kubebuilder:validation:Enum=Sidecar;Standalone
    // +kubebuilder:default=Sidecar
    DeploymentMode DeploymentMode `json:"deploymentMode,omitempty"`
}

type DashboardStatus struct {
    common.Status                 `json:",inline"`
    common.ComponentReleaseStatus `json:",inline"`

    // URL is the externally-reachable dashboard URL.
    URL string `json:"url,omitempty"`

    // ModuleStatuses reports the deployment state of each module.
    ModuleStatuses map[string]ModuleStatus `json:"moduleStatuses,omitempty"`

    // Distribution reports the product distribution identity.
    Distribution *Distribution `json:"distribution,omitempty"`
}
```

Every K8s resource has a `Spec` (desired state) and a `Status` (observed state). The controller reads `Spec`, does work, and writes `Status`. This is the declarative model -- you tell K8s what you want, the controller figures out how to get there.

### Kubebuilder markers for validation

Kubebuilder markers are Go comments that generate CRD validation schemas. They're processed by `controller-gen` to produce the OpenAPI schema in the CRD YAML.

**Enum validation** -- restricts a field to specific values:

```go
// +kubebuilder:validation:Enum=Managed;Unmanaged;Removed
// +kubebuilder:default=Removed
ManagementState string `json:"managementState"`
```

This generates JSON Schema `enum: [Managed, Unmanaged, Removed]` in the CRD. K8s will reject any CR that uses a value outside this list.

**String validation** -- length and pattern:

```go
// +kubebuilder:validation:Required
// +kubebuilder:validation:MaxLength=253
// +kubebuilder:validation:Pattern=`^([a-zA-Z0-9]([a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?\.)+[a-zA-Z]{2,}$`
Domain string `json:"domain"`
```

This enforces that `domain` is a valid DNS hostname (RFC 1123), max 253 chars. Compare to Pydantic's `Field(max_length=253, pattern="...")` or Joi's `.pattern()`.

**Numeric validation** -- range constraints:

```go
// +kubebuilder:validation:Minimum=1
// +kubebuilder:validation:Maximum=65535
// +kubebuilder:default=8080
Port int32 `json:"port,omitempty"`
```

### CEL validation -- cross-field rules

For validation that spans multiple fields, kubebuilder uses CEL (Common Expression Language). From line 212 of `dashboard_types.go`:

```go
// +kubebuilder:validation:XValidation:rule="self.metadata.name == 'default-dashboard'",message="Dashboard name must be default-dashboard"
// +kubebuilder:validation:XValidation:rule="!has(self.spec.observability) || !self.spec.observability.enabled || has(self.spec.observability.persesService)",message="persesService must be specified when observability is enabled"
```

The first rule enforces singleton behavior: only one Dashboard resource named `default-dashboard` can exist. The second rule is conditional: if observability is enabled, `persesService` must be set. CEL runs inside the K8s API server -- the operator never even sees invalid resources.

### Print columns

From lines 206-211:

```go
// +kubebuilder:printcolumn:name="Management",type=string,JSONPath=`.spec.managementState`,priority=1
// +kubebuilder:printcolumn:name="Phase",type=string,JSONPath=`.status.phase`
// +kubebuilder:printcolumn:name="Ready",type=string,JSONPath=`.status.conditions[?(@.type=="Ready")].status`
// +kubebuilder:printcolumn:name="Reason",type=string,JSONPath=`.status.conditions[?(@.type=="Ready")].reason`
// +kubebuilder:printcolumn:name="URL",type=string,JSONPath=`.status.url`
// +kubebuilder:printcolumn:name="Age",type="date",JSONPath=".metadata.creationTimestamp"
```

These control what `kubectl get dashboards` shows:

```
NAME                PHASE   READY   REASON             URL                              AGE
default-dashboard   Ready   True    ResourcesApplied   https://dashboard.example.com/   5d
```

### Regeneration after type changes

After modifying any file in `dashboard-operator/api/v1alpha1/`:

```bash
cd dashboard-operator
make generate    # Regenerates DeepCopy methods (zz_generated.deepcopy.go)
make manifests   # Regenerates CRD YAML (config/crd/bases/)
```

This is non-negotiable -- if you change the types without regenerating, CI will fail. The generated CRD YAML is the contract that K8s enforces.

---

## 3. RBAC in depth

### The RBAC model

K8s RBAC has four components:

```
ServiceAccount  --> RoleBinding --> Role --> [resources, verbs]
(who)               (link)          (what permissions)
```

| Component | Scope | Purpose |
|---|---|---|
| **ServiceAccount** | Namespaced | Identity for pods and processes |
| **Role** | Namespaced | Permissions within one namespace |
| **ClusterRole** | Cluster-wide | Permissions across all namespaces |
| **RoleBinding** | Namespaced | Links a ServiceAccount to a Role |
| **ClusterRoleBinding** | Cluster-wide | Links a ServiceAccount to a ClusterRole |

The dashboard operator needs RBAC to manage the resources it deploys. From `dashboard-operator/config/rbac/role.yaml`:

```yaml
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["dashboard.opendatahub.io"]
  resources: ["dashboards"]
  verbs: ["get", "list", "watch", "update", "patch"]
- apiGroups: ["dashboard.opendatahub.io"]
  resources: ["dashboards/status"]
  verbs: ["get", "update", "patch"]
```

### SubjectAccessReview (SAR) and SelfSubjectAccessReview (SSAR)

SAR is the K8s API for checking permissions at runtime. The BFF uses it to determine if a user is an admin.

From the security model in `middleware_auth.go`:

```go
isAdmin, err := client.IsUserAdmin(r.Context(), identity)
```

Under the hood, `IsUserAdmin` creates a SubjectAccessReview:

```go
// Conceptual -- the actual implementation is in the K8s client
sar := &authorizationv1.SubjectAccessReview{
    Spec: authorizationv1.SubjectAccessReviewSpec{
        User:   identity.UserID,
        Groups: identity.Groups,
        ResourceAttributes: &authorizationv1.ResourceAttributes{
            Verb:     "create",
            Group:    "authorization.k8s.io",
            Resource: "selfsubjectaccessreviews",
        },
    },
}
```

K8s evaluates the SAR against the user's Roles/ClusterRoles and returns `allowed: true/false`. This is how the BFF checks permissions without needing to know the user's full RBAC configuration.

**SelfSubjectAccessReview (SSAR)** is the user-scoped variant -- you check your own permissions without specifying a user. The frontend uses SSAR to show/hide UI elements based on what the current user can do.

---

## 4. Finalizers -- cleanup before deletion

A finalizer is a string added to a resource's `metadata.finalizers` list. When K8s receives a delete request for a resource with finalizers, it sets `metadata.deletionTimestamp` but doesn't actually delete the resource. The controller must perform cleanup, remove the finalizer, and then K8s completes the deletion.

### The dashboard finalizer

From `dashboard-operator/internal/controller/dashboard_reconciler.go` (line 36):

```go
const dashboardFinalizer = "components.platform.opendatahub.io/cleanup"
```

### The pattern in the reconcile loop

Lines 104-126 of the reconciler:

```go
// 1. Check if the resource is being deleted
if !dashboard.DeletionTimestamp.IsZero() {
    if controllerutil.ContainsFinalizer(dashboard, dashboardFinalizer) {
        // 2. Perform cleanup (cross-namespace resources)
        if err := r.cleanupCrossNamespaceResources(ctx, dashboard); err != nil {
            return ctrl.Result{}, fmt.Errorf("failed to cleanup cross-namespace resources: %w", err)
        }

        // 3. Remove the finalizer
        controllerutil.RemoveFinalizer(dashboard, dashboardFinalizer)
        if err := r.Update(ctx, dashboard); err != nil {
            return ctrl.Result{}, fmt.Errorf("failed to remove finalizer: %w", err)
        }
    }
    return ctrl.Result{}, nil
}

// 4. Add finalizer if not present (first reconcile after creation)
if !controllerutil.ContainsFinalizer(dashboard, dashboardFinalizer) {
    controllerutil.AddFinalizer(dashboard, dashboardFinalizer)
    if err := r.Update(ctx, dashboard); err != nil {
        return ctrl.Result{}, fmt.Errorf("failed to add finalizer: %w", err)
    }
    return ctrl.Result{}, nil  // Will re-reconcile immediately
}
```

### Why finalizers are needed

The dashboard deploys resources across namespaces -- for example, observability resources (Perses dashboards, Services, ConfigMaps) in the observability namespace, and Ray Gateway RBAC in `openshift-ingress`. K8s garbage collection only works within the same namespace (or for cluster-scoped owners referencing cluster-scoped children). Without a finalizer, deleting the Dashboard CR would leave orphaned resources in other namespaces.

The `cleanupCrossNamespaceResources` method (lines 671-745) deletes all labeled resources in the observability namespace and the Gateway RBAC in `openshift-ingress`.

---

## 5. Owner references and garbage collection

When the operator creates a Deployment, Service, or ConfigMap, it sets an owner reference pointing back to the Dashboard CR. This tells K8s: "if the Dashboard is deleted, delete these resources too."

Owner references work automatically within the same namespace. The `deploy.NewDeployer()` with `Owner: dashboard` sets these references:

```go
deployer := deploy.NewDeployer(
    deploy.WithFieldOwner("dashboard-operator"),
    deploy.WithLabel(labels.PlatformPartOf, strings.ToLower(v1alpha1.DashboardKind)),
    deploy.WithApplyOrder(),
)

err := deployer.Deploy(ctx, deploy.DeployInput{
    Client:    r.Client,
    Owner:     dashboard,    // <-- sets owner references
    Resources: allResources,
})
```

When K8s deletes the Dashboard CR, it cascading-deletes all resources with an owner reference to it. This is why the finalizer only needs to handle CROSS-namespace resources -- same-namespace resources are cleaned up automatically.

---

## 6. Server-Side Apply (SSA)

Traditional `kubectl apply` is client-side: the client computes a diff and sends a PATCH. Server-Side Apply moves the diff computation to the API server and introduces field ownership.

### How it works

With SSA, each field in a resource has an "owner" (field manager). When two controllers try to set the same field, K8s detects the conflict. This prevents the "last writer wins" problem that plagues client-side apply.

### In the dashboard operator

```go
deployer := deploy.NewDeployer(
    deploy.WithFieldOwner("dashboard-operator"),
    // ...
)
```

`WithFieldOwner("dashboard-operator")` tells the API server: "all fields I'm setting are owned by `dashboard-operator`." If another controller (like the ODH Operator) also manages some fields on the same resource, K8s tracks which fields belong to which manager.

### Merge strategies

For complex resources like Deployments, the operator uses custom merge strategies:

```go
deploy.WithMergeStrategy(deploymentGVK, deploy.MergeDeployments),
```

This is critical during upgrades. When the operator updates a Deployment, it needs to merge new containers with existing ones without losing sidecar containers that were injected by other controllers (like Istio).

---

## 7. Labels and selectors

Labels are key-value pairs attached to resources. Selectors are queries that match labels. This codebase uses a consistent labeling convention.

### The `platform.opendatahub.io/part-of` label

Every resource the operator deploys gets this label:

```go
deploy.WithLabel(labels.PlatformPartOf, strings.ToLower(v1alpha1.DashboardKind)),
// Results in: platform.opendatahub.io/part-of=dashboard
```

This label serves two purposes:

1. **Identification**: The operator can list all its managed resources by filtering on this label:
   ```go
   matchLabels := client.MatchingLabels{
       labels.PlatformPartOf: strings.ToLower(v1alpha1.DashboardKind),
   }
   ```

2. **Teardown**: When `managementState` is set to `Removed`, the operator deletes everything with this label:
   ```go
   func (r *DashboardReconciler) teardownManagedResources(ctx context.Context, dashboard *v1alpha1.Dashboard) error {
       matchLabels := client.MatchingLabels{
           labels.PlatformPartOf: strings.ToLower(v1alpha1.DashboardKind),
       }
       // Delete all Deployments, Services, ConfigMaps, etc. with this label
   }
   ```

### Pod selection

The operator also uses `app.kubernetes.io/part-of` for pod listing:

```go
var podList corev1.PodList
if err := r.List(ctx, &podList,
    client.InNamespace(r.ApplicationsNamespace),
    client.MatchingLabels{"app.kubernetes.io/part-of": "odh-dashboard"},
); err != nil { ... }
```

This is used by the `overlayContainerReadiness` function to check if module containers within the dashboard pod are healthy.

---

## 8. Status subresource and conditions

### The status subresource

In K8s, `.status` is updated separately from `.spec` through the status subresource. This is declared via the kubebuilder marker:

```go
// +kubebuilder:subresource:status
type Dashboard struct { ... }
```

The reconciler updates status with a separate call:

```go
if statusErr := r.Status().Update(ctx, dashboard); statusErr != nil {
    logger.Error(statusErr, "Failed to update status")
}
```

Why separate? RBAC can grant `update` on the main resource (spec changes) to admins, but `update` on the status subresource only to the controller. This prevents users from manually setting `status.phase: Ready` while letting the controller report the real state.

### Conditions -- structured health reporting

Conditions are the standard way to report resource health in K8s. The Dashboard CR uses four conditions:

| Condition | Meaning |
|---|---|
| `Ready` | Rollup condition -- true when everything is healthy |
| `ProvisioningSucceeded` | Manifests were rendered and applied successfully |
| `Degraded` | One or more modules are not healthy |
| `ObservabilityAvailable` | Observability stack is deployed and functional |

### The conditions manager

The operator uses a conditions manager from `odh-platform-utilities`:

```go
cm := conditions.NewManager(
    dashboard,
    string(common.ConditionTypeReady),
    string(common.ConditionTypeProvisioningSucceeded),
    string(common.ConditionTypeDegraded),
    conditionObservabilityAvailable,
)

// Set conditions based on reconciliation results
cm.MarkTrue(string(common.ConditionTypeProvisioningSucceeded),
    conditions.WithReason("ResourcesApplied"),
    conditions.WithMessage("Dashboard manifests applied successfully"))

cm.MarkFalse(string(common.ConditionTypeDegraded),
    conditions.WithReason("NoDegradation"),
    conditions.WithMessage("All sub-modules healthy"),
    conditions.WithSeverity(common.ConditionSeverityInfo))

// The Ready condition is auto-derived from all other conditions
if cm.IsHappy() {
    dashboard.Status.Phase = common.PhaseReady
} else {
    dashboard.Status.Phase = common.PhaseNotReady
}

cm.Sort()  // Consistent ordering for kubectl output
```

`IsHappy()` returns `true` when all positive conditions are true and all negative conditions are false. The `Ready` condition is never set explicitly -- it's a rollup computed by the manager.

### Module statuses

The operator tracks each module's deployment state separately:

```go
type ModuleStatus struct {
    // +kubebuilder:validation:Enum=Deployed;NotDeployed;Degraded;Disabled
    Phase ModulePhase `json:"phase"`
    Reason string     `json:"reason,omitempty"`
    Message string    `json:"message,omitempty"`
    LastTransitionTime metav1.Time `json:"lastTransitionTime,omitempty"`
}
```

The `resolveModuleStatuses` function in `dashboard-operator/internal/controller/modules.go` uses a three-pass algorithm:

1. **Pass 1: DSC component gate + explicit overrides** -- checks if required DSC components (e.g., `modelregistry`, `aipipelines`) are available, and applies explicit `spec.modules` overrides
2. **Pass 2: Inter-module dependency resolution** -- propagates disability transitively (e.g., `autorag` depends on `genAi`, so if `genAi` is disabled, `autorag` is too)
3. **Pass 3: Unknown module detection** -- flags typos in `spec.modules` keys

Then `overlayContainerReadiness` checks actual pod container status to detect runtime issues like `ImagePullBackOff` or `CrashLoopBackOff`.

---

## 9. K8s Go client libraries

This codebase uses two different K8s client libraries for different purposes.

### client-go: typed clients, informers (used by BFFs)

`client-go` is the official low-level K8s client library. The BFFs use it to talk to the K8s API server with user-provided bearer tokens.

```go
import (
    "k8s.io/client-go/kubernetes"
    "k8s.io/client-go/dynamic"
)

// Typed client -- type-safe but only for built-in resources
clientset, err := kubernetes.NewForConfig(config)
pods, err := clientset.CoreV1().Pods("namespace").List(ctx, metav1.ListOptions{})

// Dynamic client -- works with any resource type (including CRDs)
dynClient, err := dynamic.NewForConfig(config)
resource := dynClient.Resource(gvr).Namespace("namespace")
list, err := resource.List(ctx, metav1.ListOptions{})
```

The BFFs use the dynamic client for CRD resources (like `InferenceService`, `LlamaStackDistribution`) because these types aren't in the standard K8s API. They use the typed `kubernetes.Interface` for built-in resources like ConfigMaps, Secrets, and SubjectAccessReviews.

### controller-runtime client: higher-level (used by operator)

The dashboard operator uses `controller-runtime`, which provides a higher-level, scheme-aware client:

```go
import (
    "sigs.k8s.io/controller-runtime/pkg/client"
)

// The reconciler embeds the client directly
type DashboardReconciler struct {
    client.Client
    Scheme *runtime.Scheme
    // ...
}

// Usage -- type-safe for ANY registered type (built-in or CRD)
dashboard := &v1alpha1.Dashboard{}
err := r.Get(ctx, req.NamespacedName, dashboard)

var podList corev1.PodList
err := r.List(ctx, &podList,
    client.InNamespace(namespace),
    client.MatchingLabels{"app": "dashboard"})

err := r.Status().Update(ctx, dashboard)
```

Key differences:

| Aspect | client-go | controller-runtime |
|---|---|---|
| Type safety | Typed for built-in only; dynamic for CRDs | Typed for everything in the scheme |
| Caching | Manual (informers/listers) | Built-in read cache from manager |
| Auth | Manual token-based config | Uses manager's kubeconfig |
| Used by | BFFs (per-user tokens) | Operator (service account) |
| Status update | `clientset.Status().Update()` | `r.Status().Update(ctx, obj)` |

### SetupWithManager -- wiring the controller

From `dashboard_reconciler.go` (lines 942-963):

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
        For(&v1alpha1.Dashboard{}).           // Watch Dashboard CRs
        Owns(&appsv1.Deployment{}).            // Re-reconcile when owned Deployments change
        Owns(&corev1.Service{}).               // Re-reconcile when owned Services change
        Owns(&corev1.ConfigMap{}).             // Re-reconcile when owned ConfigMaps change
        Owns(&policyv1.PodDisruptionBudget{}). // Re-reconcile when owned PDBs change
        Complete(r)
}
```

The `For()` call registers the primary watch -- when a Dashboard CR is created, updated, or deleted, the reconciler runs. The `Owns()` calls register secondary watches -- if someone manually deletes a Deployment that the operator created (with an owner reference), the reconciler runs again and recreates it. This self-healing behavior is fundamental to the operator pattern.

---

## 10. Kustomize -- manifest rendering and overlays

The operator doesn't hardcode K8s YAML in Go code. Instead, it renders manifests from Kustomize overlays at reconcile time.

### Manifest structure

```
manifests/
    common/             # Base resources shared across platforms
    odh/                # ODH overlay (kustomization.yaml patches)
    rhoai/              # RHOAI overlay
    odh/standalone/     # ODH standalone overlay (no sidecars)
    rhoai/standalone/   # RHOAI standalone overlay
    sidecar/            # Module sidecar container patches
    modules/            # Per-module standalone manifests
    observability/      # Perses dashboards and supporting resources
```

### How the operator renders manifests

From `dashboard-operator/internal/controller/actions.go`:

```go
func applyKustomizeParams(dashboard *v1alpha1.Dashboard, manifests []render.ManifestInfo, platform cluster.Platform) error {
    computed := computeKustomizeVariables(dashboard, platform)
    maps.Copy(computed, resolveImageParams())

    for _, m := range manifests {
        manifestPath := m.String()
        params := readExistingParams(filepath.Join(manifestPath, "params.env"))
        maps.Copy(params, computed)
        if err := writeParamsEnv(manifestPath, params); err != nil {
            return err
        }
    }
    return nil
}
```

The flow:
1. **Compute variables** from the Dashboard spec (section title, gateway domain) and environment (container images via `RELATED_IMAGE_*` env vars)
2. **Write `params.env`** files into each manifest directory
3. **Render with kustomize engine**: `engine.Render(path, kustomize.WithNamespace(namespace))`
4. **Post-process**: remap Ray Gateway RBAC, sanitize deployment probes
5. **Apply via SSA**: `deployer.Deploy()` with field ownership

### Image resolution

Container images are NEVER hardcoded. They use the `RELATED_IMAGE_*` env var pattern required by Konflux/operator-framework:

```go
var imagesMap = map[string]string{
    "odh-dashboard-image":     "RELATED_IMAGE_ODH_DASHBOARD_IMAGE",
    "model-registry-ui-image": "RELATED_IMAGE_ODH_MOD_ARCH_MODEL_REGISTRY_IMAGE",
    "gen-ai-ui-image":         "RELATED_IMAGE_ODH_MOD_ARCH_GEN_AI_IMAGE",
    "kube-rbac-proxy":         "RELATED_IMAGE_ODH_KUBE_RBAC_PROXY_IMAGE",
    "core-bff-image":          "RELATED_IMAGE_ODH_CORE_BFF_IMAGE",
    // ... more modules
}
```

The operator pod's Deployment sets these env vars. The `resolveImageParams()` function reads them and passes them to Kustomize as variable substitutions. This allows the same operator binary to work with different image registries (quay.io for upstream, registry.redhat.io for downstream).

### Platform overlays

Different platforms need different manifests:

```go
var overlaysSourcePaths = map[cluster.Platform]string{
    cluster.SelfManagedRhoai: "/rhoai",
    cluster.ManagedRhoai:     "/not-supported",
    cluster.OpenDataHub:      "/odh",
}
```

Platform detection happens once at startup:

```go
platform, err := cluster.DetectPlatform(ctx, mgr.GetClient(), os.Getenv("ODH_PLATFORM_TYPE"), operatorNamespace)
```

This checks for the presence of OpenShift APIs, the ODH/RHOAI operator, etc. The detected platform is injected into the reconciler and never re-detected.

---

## 11. The operator manager entry point

The operator's `main.go` at `dashboard-operator/cmd/manager/main.go` ties everything together:

```go
func main() {
    // 1. Parse flags and env vars
    flag.Parse()

    // 2. Create the scheme (registers all types the operator knows about)
    scheme := runtime.NewScheme()
    utilruntime.Must(clientgoscheme.AddToScheme(scheme))  // Built-in types
    utilruntime.Must(v1alpha1.AddToScheme(scheme))         // Dashboard CRD
    utilruntime.Must(routev1.AddToScheme(scheme))           // OpenShift Routes

    // 3. Create the controller-runtime manager
    mgr, err := ctrl.NewManager(ctrl.GetConfigOrDie(), ctrl.Options{
        Scheme:                 scheme,
        HealthProbeBindAddress: ":8081",
        LeaderElection:         leaderElect,
    })

    // 4. Detect platform
    platform, err := cluster.DetectPlatform(ctx, mgr.GetClient(), ...)

    // 5. Register the controller
    controller.SetupWithManager(mgr, controller.Options{
        ManifestsBasePath: manifestsBasePath,
        Platform:          platform,
        Namespace:         operatorNamespace,
    })

    // 6. Register health checks
    mgr.AddHealthzCheck("healthz", healthz.Ping)
    mgr.AddReadyzCheck("readyz", healthz.Ping)

    // 7. Start (blocks until signal)
    mgr.Start(ctrl.SetupSignalHandler())
}
```

The manager provides:
- **Client**: K8s API client with caching
- **Scheme**: Type registry for serialization/deserialization
- **Leader election**: Only one replica reconciles at a time
- **Health/ready probes**: K8s liveness and readiness endpoints
- **Signal handling**: Graceful shutdown on SIGTERM

---

## Key takeaways

1. **CRDs extend the K8s API** -- the `Dashboard` CRD is the operator's contract. Kubebuilder markers generate validation schemas, and CEL rules enforce cross-field constraints. After changing types, always run `make generate && make manifests`.

2. **RBAC is enforced at multiple levels** -- the operator has its own ServiceAccount with scoped permissions. The BFFs use per-user tokens and SAR/SSAR to check permissions at runtime. Never assume access -- always check.

3. **Finalizers prevent orphaned resources** -- when resources span namespaces, owner references alone aren't enough. The finalizer pattern ensures cleanup runs before the CR is deleted.

4. **Server-Side Apply with field ownership** -- the deployer uses `WithFieldOwner("dashboard-operator")` so the API server tracks which fields belong to which controller. This prevents conflicts during upgrades.

5. **Labels are your query language** -- `platform.opendatahub.io/part-of=dashboard` labels every managed resource. This enables listing, deletion, and identification without hardcoding resource names.

6. **Conditions report structured health** -- instead of a single "status: ok/error", conditions provide per-aspect health (`Ready`, `ProvisioningSucceeded`, `Degraded`, `ObservabilityAvailable`) with reasons and messages.

7. **Two K8s client libraries, two use cases** -- `client-go` in BFFs (per-user tokens, fine-grained control), `controller-runtime` in the operator (cached reads, scheme-aware, integrated with the manager lifecycle).

8. **Kustomize + env vars = no hardcoded images** -- the operator renders manifests from overlays and resolves images from `RELATED_IMAGE_*` env vars. This supports different registries and architectures without code changes.

## Next

With HTTP services, BFF architecture, and Kubernetes concepts covered, you have the foundation to work on any Go component in this codebase -- whether that's adding a new BFF endpoint, modifying the operator's reconciliation logic, or creating a new CRD type.
