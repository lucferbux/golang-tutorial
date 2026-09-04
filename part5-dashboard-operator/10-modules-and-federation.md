# Part 10: Modules and Federation

## What you'll learn

- The module registry and how modules are defined in Go code
- The three-pass dependency resolution algorithm
- Container readiness overlay for health detection
- Standalone module deployment with per-module kustomize rendering
- Module resource garbage collection for disabled modules
- The federation ConfigMap and dynamic Module Federation routing
- SHA-256 hash annotation for rolling restarts
- Inter-BFF environment variable injection
- The RELATED_IMAGE_* pattern for Konflux/operator-framework
- Probe sanitization for SSA upgrade safety
- Testing patterns: table-driven tests, fake clients, white-box exports

---

## The module registry

The module registry is a Go map that defines all available UI modules. Adding
a new module to the Dashboard is a code change to this map -- not a CRD
schema change.

From `dashboard-operator/internal/controller/modules.go` (lines 13-71):

```go
type ModuleDefinition struct {
    Name                    string
    ContainerName           string
    Port                    int32
    ImageEnvVar             string
    RequiredDSCComponents   []string
    InterModuleDependencies []string
    ManifestSlug            string
}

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
    "maas": {
        Name: "maas", ContainerName: "maas-ui", Port: 8243,
        ImageEnvVar:  "RELATED_IMAGE_ODH_MOD_ARCH_MAAS_IMAGE",
        ManifestSlug: "maas",
    },
    "mlflow": {
        Name: "mlflow", ContainerName: "mlflow-ui", Port: 8343,
        ImageEnvVar:           "RELATED_IMAGE_ODH_MOD_ARCH_MLFLOW_IMAGE",
        RequiredDSCComponents: []string{"mlflowoperator"},
        ManifestSlug:          "mlflow",
    },
    "evalHub": {
        Name: "evalHub", ContainerName: "eval-hub-ui", Port: 8543,
        ImageEnvVar:           "RELATED_IMAGE_ODH_MOD_ARCH_EVAL_HUB_IMAGE",
        RequiredDSCComponents: []string{"trustyai"},
        ManifestSlug:          "eval-hub",
    },
    "automl": {
        Name: "automl", ContainerName: "automl-ui", Port: 8643,
        ImageEnvVar:           "RELATED_IMAGE_ODH_MOD_ARCH_AUTOML_IMAGE",
        RequiredDSCComponents: []string{"aipipelines"},
        ManifestSlug:          "automl",
    },
    "autorag": {
        Name: "autorag", ContainerName: "autorag-ui", Port: 8743,
        ImageEnvVar:             "RELATED_IMAGE_ODH_MOD_ARCH_AUTORAG_IMAGE",
        RequiredDSCComponents:   []string{"aipipelines"},
        InterModuleDependencies: []string{"genAi"},
        ManifestSlug:            "autorag",
    },
    "agentOps": {
        Name: "agentOps", ContainerName: "agent-ops-ui", Port: 8843,
        ImageEnvVar:  "RELATED_IMAGE_ODH_MOD_ARCH_AGENT_OPS_IMAGE",
        ManifestSlug: "agent-ops",
    },
}
```

Each module has:

| Field | Purpose |
|-------|---------|
| `Name` | Unique identifier (camelCase, matches registry key) |
| `ContainerName` | Kubernetes container name in the pod spec |
| `Port` | The port the BFF listens on inside its container |
| `ImageEnvVar` | Environment variable holding the container image reference |
| `RequiredDSCComponents` | DSC components that must be Managed/Unmanaged for this module |
| `InterModuleDependencies` | Other modules that must be enabled for this module |
| `ManifestSlug` | Directory name under `manifests/modules/` for kustomize manifests |

The port allocation follows a convention: 8043, 8143, 8243, 8343, 8543, 8643,
8743, 8843. Port 8443 is reserved for kube-rbac-proxy, and 8943 is used by
core-bff.

Notice that some modules have no `RequiredDSCComponents` (genAi, maas,
agentOps). These are always deployable unless explicitly disabled. Others
require specific DSC components: modelRegistry needs `modelregistry`, automl
and autorag need `aipipelines`.

The `autorag` module demonstrates both dependency types: it requires the
`aipipelines` DSC component AND the `genAi` module. If either is unavailable,
autorag is disabled.

---

## Three-pass dependency resolution

The `resolveModuleStatuses` function (lines 80-171) uses a three-pass
algorithm to determine each module's status. This is the heart of the module
system's decision-making.

### Pass 1: DSC component gate + explicit CR overrides

```go
for name, mod := range moduleRegistry {
    // Check DSC component dependencies
    if len(mod.RequiredDSCComponents) > 0 && spec.Components != nil {
        disabled := false
        for _, comp := range mod.RequiredDSCComponents {
            ca, exists := spec.Components[comp]
            if !exists || (ca.ManagementState != "Managed" &&
                ca.ManagementState != "Unmanaged") {
                result[name] = ModuleStatus{
                    Phase:   ModulePhaseDisabled,
                    Reason:  "ComponentNotAvailable",
                    Message: fmt.Sprintf("Required DSC component %q is not available", comp),
                }
                disabled = true
                break
            }
        }
        if disabled {
            continue
        }
    }

    // Check explicit CR override
    if override, ok := spec.Modules[name]; ok && override.State == ModuleDisabled {
        result[name] = ModuleStatus{
            Phase:  ModulePhaseDisabled,
            Reason: "ExplicitOverride",
        }
        continue
    }

    // Tentatively enabled
    result[name] = ModuleStatus{
        Phase:  ModulePhaseDeployed,
        Reason: "Deployed",
    }
}
```

Pass 1 makes two checks per module:

1. **DSC component gate**: If the module requires DSC components, check that
   all of them are `Managed` or `Unmanaged` in `spec.components`. If *any*
   required component is missing or `Removed`, the module is disabled.
   Important: if `spec.Components` is `nil` (the map was not provided), the
   gate is skipped -- modules are assumed available.

2. **Explicit override**: If `spec.modules` has an entry for this module with
   `state: Disabled`, the module is disabled regardless of DSC component
   availability. This is the admin's override.

Modules that pass both checks are tentatively marked as `Deployed`.

### Pass 2: Inter-module dependency propagation

```go
changed := true
for changed {
    changed = false
    for name, mod := range moduleRegistry {
        s := result[name]
        if s.Phase != ModulePhaseDeployed {
            continue
        }
        for _, dep := range mod.InterModuleDependencies {
            depStatus, ok := result[dep]
            if !ok || depStatus.Phase == ModulePhaseDisabled ||
                depStatus.Phase == ModulePhaseNotDeployed {
                result[name] = ModuleStatus{
                    Phase:   ModulePhaseDisabled,
                    Reason:  "DependencyNotMet",
                    Message: fmt.Sprintf("Required module %q is not available", dep),
                }
                changed = true
                break
            }
        }
    }
}
```

Pass 2 handles transitive dependencies. If module A depends on module B, and
module B depends on module C, then disabling C should cascade to disable B,
which should cascade to disable A.

The algorithm uses a bounded loop: it keeps iterating until no more changes
occur. Each iteration can only *disable* modules (never enable), so the loop
is guaranteed to terminate -- in the worst case, it runs once per module in
the dependency chain.

**Example**: Disabling `genAi` cascades to disable `autorag` (which depends on
`genAi`). The test suite verifies this:

```go
{
    name: "inter-module dependency cascade: genAi disabled disables autorag",
    spec: v1alpha1.DashboardSpec{
        Modules: map[string]v1alpha1.ModuleOverride{
            "genAi": {State: v1alpha1.ModuleDisabled},
        },
    },
    wantPhases: map[string]v1alpha1.ModulePhase{
        "genAi":   v1alpha1.ModulePhaseDisabled,   // ExplicitOverride
        "autorag": v1alpha1.ModulePhaseDisabled,   // DependencyNotMet
        "automl":  v1alpha1.ModulePhaseDeployed,   // Unaffected
    },
}
```

### Pass 3: Unknown module detection

```go
for name := range spec.Modules {
    if _, known := moduleRegistry[name]; !known {
        result[name] = ModuleStatus{
            Phase:   ModulePhaseNotDeployed,
            Reason:  "UnknownModule",
            Message: fmt.Sprintf("Module %q is not in the controller's registry (possible typo)", name),
        }
    }
}
```

Pass 3 catches typos. If someone writes `spec.modules.modelregistry` (lowercase
r) instead of `modelRegistry` (camelCase), the module is not silently ignored.
Instead, it gets a `NotDeployed` status with reason `UnknownModule`, which shows
up in the Dashboard CR's status and `kubectl describe`.

---

## Container readiness overlay

After module statuses are resolved, the `overlayContainerReadiness` function
(lines 176-235) inspects actual pod container statuses and downgrades modules
from `Deployed` to `Degraded` when their container is unhealthy.

```go
func overlayContainerReadiness(
    statuses map[string]v1alpha1.ModuleStatus,
    pods []corev1.Pod,
) {
    containerByName := map[string]*corev1.ContainerStatus{}
    for i := range pods {
        for j := range pods[i].Status.ContainerStatuses {
            cs := &pods[i].Status.ContainerStatuses[j]
            // Keep the not-ready status if multiple pods disagree
            if existing, ok := containerByName[cs.Name]; ok && !existing.Ready {
                continue
            }
            containerByName[cs.Name] = cs
        }
    }

    for name, mod := range moduleRegistry {
        s := statuses[name]
        if s.Phase != ModulePhaseDeployed {
            continue  // Only overlay Deployed modules
        }

        cs, found := containerByName[mod.ContainerName]
        if !found {
            statuses[name] = ModuleStatus{Phase: ModulePhaseNotDeployed, ...}
            continue
        }

        if cs.Ready {
            continue  // Container is healthy
        }

        // Extract reason from waiting state
        reason := "ContainerNotReady"
        if cs.State.Waiting != nil {
            reason = cs.State.Waiting.Reason  // e.g., "ImagePullBackOff"
        }
        statuses[name] = ModuleStatus{Phase: ModulePhaseDegraded, Reason: reason, ...}
    }
}
```

This function is used in Sidecar mode where all modules run in the same pod.
It catches real-world failures like:
- **ImagePullBackOff** -- the container image cannot be pulled (wrong tag, auth issue)
- **CrashLoopBackOff** -- the container starts but crashes repeatedly
- **ContainerNotFound** -- the container is not in the pod spec (manifest issue)

For Standalone mode, a different overlay function (`overlayStandaloneReadiness`
in `module_deploy.go` lines 486-553) checks per-module Deployment health
instead of container statuses.

---

## Standalone module deployment

In Standalone mode, each enabled module gets its own Deployment, Service, and
supporting resources. The `deployModuleManifests` function
(`module_deploy.go` lines 182-240) handles this:

```go
func (r *DashboardReconciler) deployModuleManifests(
    ctx context.Context,
    dashboard *v1alpha1.Dashboard,
    statuses map[string]v1alpha1.ModuleStatus,
) error {
    computed := computeKustomizeVariables(dashboard, r.Platform)
    maps.Copy(computed, resolveImageParams())

    for name, mod := range moduleRegistry {
        status := statuses[name]
        if status.Phase != v1alpha1.ModulePhaseDeployed {
            continue  // Skip disabled modules
        }

        modulePath := filepath.Join(r.ManifestsBasePath, "modules", mod.ManifestSlug)

        // Read existing params, merge computed params, add inter-BFF params
        params := readExistingParams(filepath.Join(modulePath, "params.env"))
        maps.Copy(params, computed)
        addInterBFFParams(params, name, statuses, r.Platform)
        writeParamsEnv(modulePath, params)

        // Render kustomize manifests
        engine := kustomize.NewEngine()
        rendered, err := engine.Render(modulePath,
            kustomize.WithNamespace(r.ApplicationsNamespace))

        // Deploy with SSA, labeled with module component slug
        deployer := deploy.NewDeployer(
            deploy.WithFieldOwner("dashboard-operator"),
            deploy.WithLabel(labels.PlatformPartOf, strings.ToLower(v1alpha1.DashboardKind)),
            deploy.WithLabel(moduleComponentLabel, mod.ManifestSlug),
            deploy.WithApplyOrder(),
            deploy.WithMergeStrategy(deploymentGVK, deploy.MergeDeployments),
        )

        deployer.Deploy(ctx, deploy.DeployInput{
            Client:    r.Client,
            Owner:     dashboard,
            Release:   deploy.ReleaseInfo{Type: string(r.Platform)},
            Resources: rendered,
        })
    }
    return nil
}
```

Each module's resources are labeled with `app.kubernetes.io/component: <slug>`
in addition to the standard `platform.opendatahub.io/part-of: dashboard`. This
double-labeling enables targeted garbage collection per module.

### Module resource garbage collection

When a module transitions from Deployed to Disabled, its resources must be
cleaned up. The `deleteModuleResources` function (`module_deploy.go` lines
244-349) handles this:

```go
func (r *DashboardReconciler) deleteModuleResources(
    ctx context.Context,
    statuses map[string]v1alpha1.ModuleStatus,
) error {
    for name, mod := range moduleRegistry {
        status := statuses[name]
        if status.Phase == ModulePhaseDeployed || status.Phase == ModulePhaseDegraded {
            continue  // Don't delete resources for active modules
        }

        matchLabels := client.MatchingLabels{
            labels.PlatformPartOf: "dashboard",
            moduleComponentLabel:  mod.ManifestSlug,
        }

        // Delete Deployments, Services, ServiceAccounts, NetworkPolicies,
        // ClusterRoles, ClusterRoleBindings matching this module's labels
    }
}
```

The function iterates over six resource types for each disabled module, listing
by label and deleting matches. Errors are collected with `errors.Join` rather
than failing on the first error -- this ensures maximum cleanup even when some
deletions fail.

---

## The federation ConfigMap

The federation ConfigMap is dynamically generated JSON that tells the
Dashboard frontend where to find each module's `remoteEntry.js` and BFF API
endpoint. It is the runtime configuration for Module Federation.

From `module_deploy.go` (lines 375-482), `buildFederationConfigMap`:

```go
func (r *DashboardReconciler) buildFederationConfigMap(
    statuses map[string]v1alpha1.ModuleStatus,
    dashboard *v1alpha1.Dashboard,
) (*corev1.ConfigMap, error) {
    var entries []federationEntry

    // 1. Add entries for each deployed module
    for name, mod := range moduleRegistry {
        status := statuses[name]
        if status.Phase != ModulePhaseDeployed && status.Phase != ModulePhaseDegraded {
            continue
        }
        svcName := standaloneServiceName(r.Platform, mod.ManifestSlug)
        entry := federationEntry{
            Name:        name,
            RemoteEntry: "/remoteEntry.js",
            Authorize:   true,
            TLS:         true,
            Proxy:       moduleProxyPaths[name],
            Service: &serviceRef{
                Name:      svcName,
                Namespace: r.ApplicationsNamespace,
                Port:      mod.Port,
            },
        }
        entries = append(entries, entry)
    }

    // 2. Always add coreBff (it's not a module, it's part of the core pod)
    entries = append(entries, federationEntry{
        Name: "coreBff",
        ProxyService: []proxyServiceEntry{{
            Authorize:   true,
            Path:        "/core-bff/api",
            PathRewrite: "/api",
            TLS:         true,
            Service: serviceRef{
                Name:      mainDashboardServiceName(r.Platform),
                Namespace: r.ApplicationsNamespace,
                Port:      coreBffPort,  // 8943
            },
        }},
    })

    // 3. Add perses entry if observability is enabled
    if dashboard.Spec.Observability != nil && dashboard.Spec.Observability.Enabled {
        // ... add perses proxy entry
    }

    // 4. Add mlflowEmbedded if mlflow is deployed
    if s, ok := statuses["mlflow"]; ok && s.Phase == ModulePhaseDeployed {
        // ... add mlflowEmbedded entry
    }

    // 5. Sort for deterministic output
    sort.Slice(entries, func(i, j int) bool {
        return entries[i].Name < entries[j].Name
    })

    // 6. Marshal to JSON and create ConfigMap
    data, _ := json.MarshalIndent(entries, "    ", "  ")
    return &corev1.ConfigMap{
        ObjectMeta: metav1.ObjectMeta{
            Name:      "federation-config",
            Namespace: r.ApplicationsNamespace,
        },
        Data: map[string]string{
            "module-federation-config.json": string(data),
        },
    }, nil
}
```

The generated JSON looks like:

```json
[
  {
    "name": "coreBff",
    "authorize": true,
    "tls": true,
    "proxyService": [{
      "path": "/core-bff/api",
      "pathRewrite": "/api",
      "service": {"name": "odh-dashboard", "namespace": "apps", "port": 8943}
    }]
  },
  {
    "name": "genAi",
    "remoteEntry": "/remoteEntry.js",
    "authorize": true,
    "tls": true,
    "proxy": [{"path": "/gen-ai/api", "pathRewrite": "/api"}],
    "service": {"name": "odh-dashboard-gen-ai-ui", "namespace": "apps", "port": 8143}
  }
]
```

The frontend reads this ConfigMap (mounted as a volume) to dynamically
configure webpack Module Federation remotes and API proxy routes.

### Proxy routes

Each module has static proxy routes defined in `moduleProxyPaths`:

```go
var moduleProxyPaths = map[string][]proxyRoute{
    "modelRegistry": {{Path: "/model-registry/api", PathRewrite: "/api"}},
    "genAi":         {{Path: "/gen-ai/api", PathRewrite: "/api"}},
    "maas":          {{Path: "/maas/api", PathRewrite: "/api"}},
    "mlflow":        {{Path: "/_bff/mlflow/api", PathRewrite: "/api"}},
    "agentOps": {
        {Path: "/agent-ops/api", PathRewrite: "/api"},
        {Path: "/agent-ops/healthcheck", PathRewrite: "/healthcheck"},
    },
}
```

The Fastify backend uses these routes to proxy API requests to the correct
module's BFF. For example, `/gen-ai/api/models` gets rewritten to `/api/models`
and proxied to the genAi service on port 8143.

---

## SHA-256 hash annotation for rolling restarts

When the federation ConfigMap changes (a module is added or removed), the
frontend needs to restart to pick up the new configuration. Kubernetes does not
automatically restart pods when a mounted ConfigMap changes.

The operator solves this with a hash annotation on the Deployment's pod
template. When the ConfigMap content changes, the hash changes, which changes
the pod template, which triggers a rolling restart.

From `module_deploy.go` (lines 131-178):

```go
const federationHashAnnotation = "dashboard.opendatahub.io/federation-config-hash"

func computeFederationConfigHash(data string) string {
    h := sha256.Sum256([]byte(data))
    return hex.EncodeToString(h[:])
}

func (r *DashboardReconciler) patchDeploymentFederationHash(
    ctx context.Context, configData string,
) error {
    hash := computeFederationConfigHash(configData)
    deployName := mainDashboardDeploymentName(r.Platform)

    var deploy appsv1.Deployment
    if err := r.Get(ctx, client.ObjectKey{
        Name: deployName, Namespace: r.ApplicationsNamespace,
    }, &deploy); err != nil {
        return err
    }

    current := deploy.Spec.Template.Annotations[federationHashAnnotation]
    if current == hash {
        return nil  // No change, skip patch
    }

    patch := client.MergeFrom(deploy.DeepCopy())
    deploy.Spec.Template.Annotations[federationHashAnnotation] = hash
    return r.Patch(ctx, &deploy, patch)
}
```

This is a common Kubernetes pattern. The hash is placed on the *pod template*
(not the Deployment metadata), so changing it triggers the Deployment
controller's rolling update logic. If the hash has not changed, the patch is
skipped entirely.

---

## Inter-BFF environment variable injection

Some modules need to communicate with other modules' BFFs. The genAi BFF, for
example, needs to call the maas BFF for certain model-as-a-service operations.

This is configured through environment variables injected via kustomize params:

From `module_deploy.go` (lines 86-101, 351-371):

```go
type interBFFDependency struct {
    EnvServiceName string
    EnvServicePort string
    TargetModule   string
}

var interBFFDependencies = map[string][]interBFFDependency{
    "genAi": {
        {
            EnvServiceName: "BFF_MAAS_SERVICE_NAME",
            EnvServicePort: "BFF_MAAS_SERVICE_PORT",
            TargetModule:   "maas",
        },
    },
}

func addInterBFFParams(params map[string]string, moduleName string,
    statuses map[string]v1alpha1.ModuleStatus, platform cluster.Platform) {
    deps := interBFFDependencies[moduleName]
    for _, dep := range deps {
        targetMod := moduleRegistry[dep.TargetModule]
        ts := statuses[dep.TargetModule]
        if ts.Phase != ModulePhaseDeployed && ts.Phase != ModulePhaseDegraded {
            continue  // Target not available, skip
        }
        svcName := standaloneServiceName(platform, targetMod.ManifestSlug)
        params[dep.EnvServiceName] = svcName       // e.g., "odh-dashboard-maas-ui"
        params[dep.EnvServicePort] = fmt.Sprintf("%d", targetMod.Port)  // e.g., "8243"
    }
}
```

When the genAi module is deployed, its kustomize params include:
- `BFF_MAAS_SERVICE_NAME=odh-dashboard-maas-ui`
- `BFF_MAAS_SERVICE_PORT=8243`

These become environment variables in the genAi container, which the Go BFF
reads to construct inter-service HTTP calls.

---

## The RELATED_IMAGE_* pattern

Container image references in the module registry use the `RELATED_IMAGE_*`
naming convention:

```go
ImageEnvVar: "RELATED_IMAGE_ODH_MOD_ARCH_GEN_AI_IMAGE"
```

This is a **Konflux/operator-framework requirement**. The `RELATED_IMAGE_`
prefix signals to the operator lifecycle manager (OLM) and Konflux build
system that these environment variables contain container image references.
This enables:

- **Image pinning**: Konflux replaces floating tags with immutable digests
- **Disconnected installs**: OLM can mirror all images for air-gapped clusters
- **Vulnerability scanning**: the build system knows which images to scan

The mapping from kustomize param keys to env vars lives in
`dashboard-operator/internal/controller/support.go` (lines 37-52):

```go
var imagesMap = map[string]string{
    "odh-dashboard-image":       "RELATED_IMAGE_ODH_DASHBOARD_IMAGE",
    "model-registry-ui-image":   "RELATED_IMAGE_ODH_MOD_ARCH_MODEL_REGISTRY_IMAGE",
    "gen-ai-ui-image":           "RELATED_IMAGE_ODH_MOD_ARCH_GEN_AI_IMAGE",
    "kube-rbac-proxy":           "RELATED_IMAGE_ODH_KUBE_RBAC_PROXY_IMAGE",
    "core-bff-image":            "RELATED_IMAGE_ODH_CORE_BFF_IMAGE",
    // ... more mappings
}
```

The `resolveImageParams` function reads these environment variables and
produces the kustomize params that get written to `params.env` before manifest
rendering.

---

## Probe sanitization

Server-Side Apply (SSA) has a subtle problem with probe handler types. A
Kubernetes probe can use exactly one handler type: `httpGet`, `tcpSocket`,
`exec`, or `grpc`. When you change a probe from `httpGet` to `tcpSocket` via
SSA, the API server *adds* `tcpSocket` but does *not remove* `httpGet` --
because SSA only manages the fields you declare, and the old `httpGet` field
belongs to a different field owner.

This causes a validation error: "may not specify more than 1 handler type."

The `sanitizeDeploymentProbes` function
(`dashboard-operator/internal/controller/probe_sanitize.go`) fixes this by
pre-patching the live Deployment before SSA apply:

```go
func sanitizeDeploymentProbes(
    ctx context.Context,
    cli client.Client,
    resources []unstructured.Unstructured,
) error {
    for i := range resources {
        res := &resources[i]
        if res.GetKind() != "Deployment" {
            continue
        }

        // Fetch the live Deployment
        live := &unstructured.Unstructured{}
        live.SetGroupVersionKind(res.GroupVersionKind())
        cli.Get(ctx, client.ObjectKeyFromObject(res), live)

        // Build a strategic merge patch that nulls out stale handler types
        patch, _ := buildProbeCleanupPatch(live, res)
        if patch != nil {
            cli.Patch(ctx, live,
                client.RawPatch(types.StrategicMergePatchType, patchBytes))
        }
    }
    return nil
}
```

The `buildProbeCleanupPatch` function (lines 60-122) compares each container's
probes between the live and desired states. For each probe, it identifies the
*desired* handler type, then looks for *stale* handler types on the live
resource:

```go
func conflictingHandlerFields(
    liveContainer, desiredContainer map[string]interface{},
    probeField string,
) []string {
    // Find the desired handler type (e.g., "httpGet")
    desiredType := ""
    for _, h := range probeHandlerTypes {
        if _, ok := desiredProbe[h]; ok {
            desiredType = h
            break
        }
    }

    // Find stale handler types on the live resource
    var stale []string
    for _, h := range probeHandlerTypes {
        if h == desiredType {
            continue
        }
        if _, ok := liveProbe[h]; ok {
            stale = append(stale, h)
        }
    }
    return stale
}
```

The resulting patch nulls out the stale fields:

```json
{
  "spec": {
    "template": {
      "spec": {
        "containers": [{
          "name": "odh-dashboard",
          "livenessProbe": {
            "httpGet": null
          }
        }]
      }
    }
  }
}
```

This happens *before* the SSA apply, so by the time SSA runs, the conflicting
handler is already gone. This is essential for safe upgrades when probe types
change between versions.

---

## Testing patterns

The Dashboard operator uses several testing patterns worth understanding.

### Table-driven tests with testify

From `dashboard-operator/internal/controller/modules_test.go`:

```go
func TestResolveModuleStatuses(t *testing.T) {
    tests := []struct {
        name       string
        spec       v1alpha1.DashboardSpec
        wantLen    int
        wantPhases map[string]v1alpha1.ModulePhase
        wantReason map[string]string
    }{
        {
            name:    "default spec -- all modules deployed",
            wantLen: 8,
            spec:    v1alpha1.DashboardSpec{},
            wantPhases: map[string]v1alpha1.ModulePhase{
                "modelRegistry": v1alpha1.ModulePhaseDeployed,
                "genAi":         v1alpha1.ModulePhaseDeployed,
                // ...
            },
        },
        {
            name: "explicit disable override",
            spec: v1alpha1.DashboardSpec{
                Modules: map[string]v1alpha1.ModuleOverride{
                    "genAi": {State: v1alpha1.ModuleDisabled},
                },
            },
            wantPhases: map[string]v1alpha1.ModulePhase{
                "genAi":   v1alpha1.ModulePhaseDisabled,
                "autorag": v1alpha1.ModulePhaseDisabled, // cascade!
            },
            wantReason: map[string]string{
                "genAi":   "ExplicitOverride",
                "autorag": "DependencyNotMet",
            },
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := resolveModuleStatuses(&tt.spec)
            require.Len(t, got, tt.wantLen)
            for name, wantPhase := range tt.wantPhases {
                status, ok := got[name]
                require.True(t, ok, "module %q should be in results", name)
                assert.Equal(t, wantPhase, status.Phase)
            }
        })
    }
}
```

Key patterns:
- Each test case is a struct with name, inputs, and expected outputs
- `t.Run(tt.name, ...)` creates subtests that can be run individually
- `require` fails immediately; `assert` records the failure and continues
- Test names describe the scenario, not the function

### Fake client for integration tests

```go
s := runtime.NewScheme()
utilruntime.Must(clientgoscheme.AddToScheme(s))
utilruntime.Must(v1alpha1.AddToScheme(s))

client := fake.NewClientBuilder().
    WithScheme(s).
    WithObjects(existingDeployment).
    WithStatusSubresource(&v1alpha1.Dashboard{}).
    Build()
```

The fake client provides an in-memory Kubernetes API that supports Get, List,
Create, Update, Patch, Delete, and Status operations. It is much faster than
envtest (which starts a real API server) and sufficient for unit testing
reconciler logic.

`WithStatusSubresource` is important -- without it, `r.Status().Update()` will
silently succeed without actually updating the status.

### White-box exports via export_test.go

From `dashboard-operator/internal/controller/export_test.go`:

```go
package controller

// Re-export private functions for test packages
var ComputeFederationConfigHash = computeFederationConfigHash
var MainDashboardDeploymentName = mainDashboardDeploymentName

func BuildFederationConfigMap(r *DashboardReconciler, ...) (*corev1.ConfigMap, error) {
    return r.buildFederationConfigMap(...)
}

func SetOperatorDeploymentName(name string) (restore func()) {
    old := operatorDeploymentName
    operatorDeploymentName = name
    return func() { operatorDeploymentName = old }
}
```

The `SetOperatorDeploymentName` function returns a restore closure -- use it
with `defer`:

```go
restore := SetOperatorDeploymentName("test-operator")
defer restore()
```

### Idempotency tests

Several tests verify that running reconciliation twice produces the same
output. This is critical because the reconciler can be called at any time
for any reason:

```go
// First reconcile
result1, err1 := reconciler.Reconcile(ctx, req)
require.NoError(t, err1)

// Second reconcile (should be idempotent)
result2, err2 := reconciler.Reconcile(ctx, req)
require.NoError(t, err2)

// Verify same result
assert.Equal(t, result1, result2)
```

---

## Key takeaways

1. **The module registry is code, not config.** Adding a module means adding an entry to the `moduleRegistry` map in `modules.go`, plus image mappings in `support.go` and chart values.

2. **Three-pass resolution is deterministic and testable.** Pass 1 gates on DSC components and overrides, Pass 2 propagates inter-module dependencies, Pass 3 catches typos.

3. **Container readiness overlay bridges desired state and actual state.** The resolver determines what *should* be deployed; the overlay checks what *is* deployed and marks unhealthy modules as Degraded.

4. **The federation ConfigMap is the runtime contract between operator and frontend.** It tells the frontend where to find each module's remote entry and API endpoint.

5. **Hash-based rolling restarts** solve the ConfigMap-mount-staleness problem without requiring pod restarts for every reconcile.

6. **Probe sanitization** is essential for safe SSA upgrades when handler types change. Without it, the API server rejects the apply due to multiple handler types.

7. **RELATED_IMAGE_* is a build system contract**, not just a naming convention. It enables image pinning, disconnected installs, and vulnerability scanning.

8. **Table-driven tests with testify** are the dominant testing pattern. Each test case is self-contained with clear inputs and expected outputs.

---

## Next

[Part 11: Development Workflow](../part6-workflow/11-development-workflow.md) --
practical workflows for building, testing, and debugging Go code in this monorepo.
