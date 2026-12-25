# Installing Istio with istioctl

## Overview

`istioctl` is Istio's purpose-built CLI and the most common way to install and manage Istio on a
cluster. It compiles the installation charts directly into the binary, so the charts always match
the binary version. For the ICA exam, `istioctl install` is the primary installation path you need
to know.

Istio 1.31.6 is used throughout these materials. Download it from the official release:

```bash
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.31.6 sh -
cd istio-1.31.6
export PATH=$PWD/bin:$PATH
istioctl version
```

---

## Key Topics

### Installation Profiles

Istio ships with several built-in **profiles** that pre-configure which components are enabled and
what resource limits are set. A profile is an `IstioOperator` YAML file baked into the binary.

| Profile | Use case | Key components |
| ------- | -------- | -------------- |
| `default` | Production clusters | istiod, ingress gateway |
| `demo` | Feature evaluation and tutorials | istiod, ingress gateway, egress gateway; access logging on, lower resource requests |
| `minimal` | Control plane only, gateway managed separately | istiod only |
| `ambient` | Ambient mode (ztunnel + CNI) | istiod, CNI, ztunnel |
| `empty` | Custom base; deploy nothing by default | none |
| `preview` | Experimental features | istiod (unstable) |

> **Removed in 1.31:** `istioctl profile list`, `istioctl profile dump` and
> `istioctl profile diff` no longer exist (`istioctl profile` returns `unknown command`).
> Inspect profiles with the files in the release archive and `istioctl manifest generate`.

List the built-in profiles (they ship in the release archive you downloaded):

```bash
ls istio-1.31.6/manifests/profiles/
```

```text
ambient.yaml  default.yaml  demo.yaml  empty.yaml  minimal.yaml  openshift-ambient.yaml  openshift.yaml  preview.yaml  remote.yaml  stable.yaml
```

See which components a profile selects, and its Helm value overlay:

```bash
cat istio-1.31.6/manifests/profiles/demo.yaml
cat istio-1.31.6/manifests/charts/base/files/profile-demo.yaml
```

Render everything a profile would install, without touching the cluster:

```bash
istioctl manifest generate --set profile=demo > demo-manifest.yaml
```

Compare two profiles by the Deployments they create (a `>` line exists only in `demo`):

```bash
diff \
  <(istioctl manifest generate --set profile=default | awk '/^kind: Deployment$/{f=1} f&&/^  name:/{print $2; f=0}' | sort) \
  <(istioctl manifest generate --set profile=demo    | awk '/^kind: Deployment$/{f=1} f&&/^  name:/{print $2; f=0}' | sort)
```

```text
0a1
> istio-egressgateway
```

The profiles are also listed, with the components each one installs, in the
[Installation Configuration Profiles](https://istio.io/v1.31/docs/setup/additional-setup/config-profiles/)
page of the docs, which is available during the exam.

### The `istioctl install` Command

The basic install uses the `default` profile:

```bash
istioctl install
```

You will be prompted to confirm. To skip the prompt (useful in scripts):

```bash
istioctl install --skip-confirmation
```

Install a specific profile:

```bash
istioctl install --set profile=demo --skip-confirmation
```

**Verification** — after install, check that the control plane is running:

```bash
kubectl get pods -n istio-system
kubectl get svc -n istio-system
```

Expected output includes `istiod` in `Running` state and an ingress gateway service of type
`LoadBalancer` (or `NodePort` on kind).

### Using `--set` Overrides

`--set` accepts dot-notation paths from the `IstioOperator` API. Multiple flags are allowed:

```bash
istioctl install \
  --set profile=default \
  --set meshConfig.accessLogFile=/dev/stdout \
  --set meshConfig.enableTracing=true
```

For values that live under the Helm `values.yaml` hierarchy, prefix with `values.`:

```bash
istioctl install --set values.global.logging.level=debug
```

### Using an IstioOperator File

For reproducible, version-controlled installs, use an `IstioOperator` manifest:

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: control-plane
  namespace: istio-system
spec:
  profile: default
  meshConfig:
    accessLogFile: /dev/stdout
  components:
    pilot:
      k8s:
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
```

Apply it with:

```bash
istioctl install -f my-istio.yaml --skip-confirmation
```

You can layer multiple files; later files override earlier ones:

```bash
istioctl install -f base.yaml -f overrides.yaml
```

### Generating Manifests without Installing

`istioctl manifest generate` renders the Kubernetes YAML without applying it. This is useful for
GitOps workflows or auditing:

```bash
istioctl manifest generate > generated-manifest.yaml
istioctl manifest generate -f my-istio.yaml > generated-manifest.yaml
```

> **Important caveats for manifest generate:**
>
> - You must create the `istio-system` namespace manually before applying with `kubectl apply`.
> - Resource ordering differs from `istioctl install`, so `kubectl apply` may show transient
>   errors; apply twice if needed.
> - Removed resources are not pruned automatically.
> - Validation webhooks are not enabled by default; set `values.defaultRevision` to enable them.

### Enabling Sidecar Injection

After install, label namespaces to enable automatic sidecar injection:

```bash
kubectl label namespace default istio-injection=enabled
```

Verify the label:

```bash
kubectl get namespace default --show-labels
```

Deploy a workload and confirm the sidecar is injected:

```bash
kubectl get pods -n <namespace>
```

Check that the READY column shows `2/2` — the application container and `istio-proxy`.

> **Note:** On Kubernetes 1.29+ Istio 1.31 deploys `istio-proxy` as a *native sidecar init
> container* (init container with `restartPolicy: Always`). The command
> `kubectl get pod ... -o jsonpath='{.spec.containers[*].name}'` therefore returns only the
> application name. Use the `2/2` READY count to verify injection instead.

### Pre-flight Checks

Before installing or upgrading, run the precheck command to catch common compatibility issues:

```bash
istioctl x precheck
```

This checks API server compatibility, existing CRDs, and known upgrade blockers. A clean output
looks like:

```text
✔ No issues found when checking the cluster. Istio is safe to install or upgrade!
  To get started, check out https://istio.io/latest/docs/setup/getting-started/.
```

### Uninstalling

Remove a specific installation (using the same flags as the install):

```bash
istioctl uninstall --purge
```

`--purge` removes all Istio resources including cluster-scoped ones. Remove the namespace manually:

```bash
kubectl delete namespace istio-system
```

---

## Minimal Example

Pre-flight check, install with access logging, verify — the exam path in three steps:

```bash
istioctl x precheck
istioctl install --set profile=demo --set meshConfig.accessLogFile=/dev/stdout -y
kubectl get pods -n istio-system
```

See the full guided walkthrough in [Lab 01 — Install with istioctl](../../labs/01-installation-upgrades-configuration/lab-01-install-with-istioctl.md).

---

## Key Points to Remember

- `istioctl install` is the **recommended** install method; charts are compiled into the binary.
- Profiles are starting points — always layer `--set` flags or an `IstioOperator` file on top.
- `istioctl x precheck` should always run before install or upgrade.
- `istioctl manifest generate` is for GitOps but has caveats: manual namespace creation, no pruning.
- Sidecar injection requires the `istio-injection=enabled` namespace label plus a pod restart.
- `--purge` removes cluster-scoped resources; namespace must be deleted separately.

---

## Exam Focus

- **Curriculum:** Install Istio using the `istioctl` CLI; configure installation profiles; use `IstioOperator` overlays.
- **Typical task:** "On host `cluster01`, install Istio with the `default` profile and enable Envoy access logging to `/dev/stdout`."
- **Fastest approach:**
  1. `istioctl x precheck`
  2. `istioctl install --set profile=default --set meshConfig.accessLogFile=/dev/stdout -y`
  3. `kubectl get pods -n istio-system` (confirm `istiod` is `Running`)
  4. `kubectl label namespace <ns> istio-injection=enabled`
- **Find it in the docs:** [Install with istioctl](https://istio.io/v1.31/docs/setup/install/istioctl/) (search: "istioctl install").
- **Common traps:**
  - `istioctl profile list`, `istioctl profile dump`, and `istioctl profile diff` do not exist in 1.31; use `ls istio-1.31.6/manifests/profiles/` and `istioctl manifest generate --set profile=<name>`.
  - `istioctl verify-install` was removed; check the control plane with `kubectl get pods -n istio-system`.
  - Pods in a namespace labeled `istio-injection=enabled` before the label change are **not** automatically injected; restart them (`kubectl rollout restart deployment -n <ns>`).
  - On Kubernetes 1.29+ `{.spec.containers[*].name}` only returns the application container name because `istio-proxy` is a native sidecar init container; check `2/2` READY instead.
  - `istioctl manifest generate` requires you to create `istio-system` manually; apply the YAML twice if you see transient errors.

---

## Study Resources

- [Istio 1.31 — Install with istioctl](https://istio.io/v1.31/docs/setup/install/istioctl/)
- [Istio 1.31 — Configuration Profiles](https://istio.io/v1.31/docs/setup/additional-setup/config-profiles/)
- [IstioOperator API reference](https://istio.io/v1.31/docs/reference/config/istio.operator.v1alpha1/)

## Hands-On Practice

- [Lab 01 — Install with istioctl](../../labs/01-installation-upgrades-configuration/lab-01-install-with-istioctl.md)
