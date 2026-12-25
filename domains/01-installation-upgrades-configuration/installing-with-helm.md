# Installing Istio with Helm

## Overview

Helm is the second supported installation path for Istio. It follows the standard Helm workflow and
integrates well with GitOps toolchains such as Argo CD and Flux. The ICA exam expects you to know
the Helm chart names, the correct install order, and how to verify a Helm-based installation.

> **1.31 repository change:** Istio 1.31 moved its Helm charts away from the legacy GCP bucket.
> The correct repository for 1.31 is `https://blob.istio.io/istio-release/charts`. Charts are also
> available as OCI artifacts at `oci://ghcr.io/istio/release/charts`. Do not use the old
> `istio-release.storage.googleapis.com/charts` URL.

---

## Key Topics

### Helm Chart Repository Setup

Add the Istio Helm repository and update it:

```bash
helm repo add istio https://blob.istio.io/istio-release/charts
helm repo update
```

Verify the available charts:

```bash
helm search repo istio
```

You should see at minimum `istio/base`, `istio/istiod`, and `istio/gateway`.

### The Three Core Charts

Istio's Helm installation is split into three charts installed in a specific order:

| Chart | Release name | Namespace | Purpose |
| ----- | ------------ | --------- | ------- |
| `istio/base` | `istio-base` | `istio-system` | Cluster-wide CRDs and cluster roles |
| `istio/istiod` | `istiod` | `istio-system` | Control plane (Pilot, CA, etc.) |
| `istio/gateway` | `istio-ingress` | `istio-ingress` | Ingress gateway (optional) |

> **Why this order matters:** `istio/base` creates the CRDs that `istio/istiod` depends on. If you
> install `istiod` first, the custom resource definitions are missing and the install fails.

### Step 1 — Install the Base Chart (CRDs)

Create the namespace and install the base chart. Setting `defaultRevision=default` enables the
validating webhook that blocks invalid Istio resources:

```bash
kubectl create namespace istio-system

helm install istio-base istio/base \
  -n istio-system \
  --set defaultRevision=default \
  --version 1.31.6
```

Verify the chart is deployed:

```bash
helm ls -n istio-system
```

Expected output includes `istio-base` with status `deployed`.

### Step 2 — Install the Control Plane

```bash
helm install istiod istio/istiod \
  -n istio-system \
  --wait \
  --version 1.31.6
```

The `--wait` flag blocks until all pods in the chart are ready. Verify:

```bash
helm ls -n istio-system
helm status istiod -n istio-system
kubectl get deployments -n istio-system
kubectl get pods -n istio-system
```

Inspect default values before installing to understand what can be customized:

```bash
helm show values istio/istiod
```

### Step 3 — Install the Ingress Gateway (Optional)

The gateway chart is installed into its own namespace. The namespace must **not** have the label
`istio-injection=disabled`:

```bash
kubectl create namespace istio-ingress

helm install istio-ingress istio/gateway \
  -n istio-ingress \
  --wait \
  --version 1.31.6
```

Verify the gateway pod and service:

```bash
kubectl get pods -n istio-ingress
kubectl get svc -n istio-ingress
```

### Customizing Helm Installs

Override values at install time with `--set`:

```bash
helm install istiod istio/istiod \
  -n istio-system \
  --set meshConfig.accessLogFile=/dev/stdout \
  --wait \
  --version 1.31.6
```

Or supply a values file:

```bash
helm install istiod istio/istiod \
  -n istio-system \
  -f my-values.yaml \
  --wait \
  --version 1.31.6
```

Upgrade an existing release to apply new values:

```bash
helm upgrade istiod istio/istiod \
  -n istio-system \
  --set meshConfig.enableTracing=true \
  --wait \
  --version 1.31.6
```

### Migrating from istioctl to Helm

If you installed with `istioctl` and want to manage with Helm, use `--take-ownership` to adopt the
existing resources:

```bash
helm install istio-base istio/base \
  -n istio-system \
  --take-ownership \
  --version 1.31.6

helm install istiod istio/istiod \
  -n istio-system \
  --take-ownership \
  --version 1.31.6
```

With Helm 4, also pass `--server-side=false` to avoid field ownership conflicts.

### Uninstalling

Uninstall in reverse order:

```bash
# 1. Remove gateway (if installed)
helm delete istio-ingress -n istio-ingress
kubectl delete namespace istio-ingress

# 2. Remove control plane
helm delete istiod -n istio-system

# 3. Remove base / CRDs
helm delete istio-base -n istio-system

# 4. Remove namespace
kubectl delete namespace istio-system
```

> **CRD note:** `helm delete` does not remove CRDs. If you want to remove them, delete them
> explicitly with `kubectl delete crd`. Doing so removes all Istio custom resources in the cluster.

---

## Minimal Example

The three-chart install order: base → istiod → gateway.

```bash
kubectl create namespace istio-system
helm install istio-base istio/base -n istio-system --set defaultRevision=default --version 1.31.6
helm install istiod istio/istiod -n istio-system --set meshConfig.accessLogFile=/dev/stdout --wait --version 1.31.6
kubectl get pods -n istio-system
```

See the full guided walkthrough in [Lab 02 — Install with Helm](../../labs/01-installation-upgrades-configuration/lab-02-install-with-helm.md).

---

## Key Points to Remember

- Always install `istio/base` **before** `istio/istiod`; CRDs must exist first.
- The 1.31 Helm repo URL is `https://blob.istio.io/istio-release/charts` — the old GCP URL no
  longer works for 1.31.
- `helm delete` does **not** remove CRDs; remove them manually if needed.
- Use `--wait` on `istiod` and `gateway` installs to block until ready.
- `--take-ownership` adopts resources created by `istioctl`.

---

## Exam Focus

- **Curriculum:** Understand Helm-based Istio installation; know chart names, install order, and Helm-to-istioctl migration.
- **Typical task:** Exam hosts do **not** have `helm` installed. The exam install path is always `istioctl install`. Know the chart order (base → istiod → gateway) conceptually, but on exam day use `istioctl`.
- **Fastest approach (on exam):**
  1. `istioctl x precheck`
  2. `istioctl install --set profile=default -y`
  3. `kubectl get pods -n istio-system`
- **Find it in the docs:** [Install with Helm](https://istio.io/v1.31/docs/setup/install/helm/) (search: `helm install istio`) — read for understanding only; not the exam execution path.
- **Common traps:**
  - `helm` is not on exam hosts; attempting `helm install` will fail — use `istioctl install` instead.
  - Install order matters: `istio/base` (CRDs) **must** come before `istio/istiod`; skipping base causes istiod to fail because the CRDs are missing.
  - `helm delete` does **not** remove CRDs; leftover CRDs can interfere with a fresh reinstall.
  - The 1.31 Helm repo is `https://blob.istio.io/istio-release/charts`; the old GCP URL no longer works.
  - During `helm upgrade`, any value not explicitly passed is reset to the chart default — always re-pass `meshConfig` values on upgrade.

---

## Study Resources

- [Istio 1.31 — Install with Helm](https://istio.io/v1.31/docs/setup/install/helm/)
- [Istio 1.31 — Configuration Profiles](https://istio.io/v1.31/docs/setup/additional-setup/config-profiles/)

## Hands-On Practice

- [Lab 02 — Install with Helm](../../labs/01-installation-upgrades-configuration/lab-02-install-with-helm.md)
