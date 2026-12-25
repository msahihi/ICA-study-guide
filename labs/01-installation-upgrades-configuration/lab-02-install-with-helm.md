# Lab 02 — Install Istio with Helm

## Objectives

By the end of this lab you will be able to:

1. Add the Istio Helm chart repository for version 1.31.
2. Install the `istio/base`, `istio/istiod`, and `istio/gateway` charts in the correct order.
3. Verify each chart is deployed before proceeding to the next.
4. Customize the installation with Helm values.
5. Uninstall Istio with Helm in the correct reverse order.

## Prerequisites

- Kubernetes 1.36 cluster (kind cluster named `ica`; see [../README.md](../README.md)).
- Istio not currently installed (run cleanup from Lab 01 if needed).
- Helm v3.6 or later installed (`helm version`).
- Istio version: **1.31.6**.
- Approximately 25 minutes.

## Estimated Time

40 minutes.

> **Exam environment note:** Helm is lab setup only; `helm` and the Helm chart repository are not
> available on the exam hosts. The exam installation path is `istioctl install`. Know the chart
> install order (`base` → `istiod` → `gateway`) for conceptual understanding. Exam-Style Tasks in
> this lab use only `kubectl` and `istioctl`.

---

## Part 1 — Add the Helm Repository

**Task:** Add the Istio Helm chart repository and verify the available charts.

**Commands:**

```bash
helm repo add istio https://blob.istio.io/istio-release/charts
helm repo update
helm search repo istio/base --version 1.31.6
helm search repo istio/istiod --version 1.31.6
helm search repo istio/gateway --version 1.31.6
```

**Expected Output (search, abbreviated):**

```text
NAME            CHART VERSION   APP VERSION     DESCRIPTION
istio/base      1.31.6          1.31.6          Helm chart for deploying Istio cluster resources ...
istio/gateway   1.31.6          1.31.6          Helm chart for deploying Istio gateways
istio/istiod    1.31.6          1.31.6          Helm chart for istio control plane
```

> The repo hosts many Istio versions. Without `--version`, `helm search repo istio` returns
> the latest available release (which may be newer than 1.31.6). Always pin to 1.31.6 with
> `--version 1.31.6` on every `helm install` and `helm upgrade` command.

**Questions:**

1. Why is the Istio Helm repo URL `https://blob.istio.io/istio-release/charts` and not the old
   GCP URL?
2. What command shows the default values for the `istio/istiod` chart?

---

## Part 2 — Install the Base Chart (CRDs)

**Task:** Create the `istio-system` namespace and install `istio/base`.

**Commands:**

```bash
kubectl create namespace istio-system

helm install istio-base istio/base \
  -n istio-system \
  --set defaultRevision=default \
  --version 1.31.6
```

Verify the chart:

```bash
helm ls -n istio-system
```

**Expected Output:**

```text
NAME        NAMESPACE     REVISION  UPDATED  STATUS    CHART              APP VERSION
istio-base  istio-system  1         ...      deployed  base-1.31.6        1.31.6
```

**Questions:**

1. What does `--set defaultRevision=default` enable?
2. What happens if you skip installing `istio/base` and go straight to `istio/istiod`?

---

## Part 3 — Install the Control Plane

**Task:** Install `istio/istiod` with access logging enabled.

**Commands:**

```bash
helm install istiod istio/istiod \
  -n istio-system \
  --set meshConfig.accessLogFile=/dev/stdout \
  --wait \
  --version 1.31.6
```

Verify the deployment:

```bash
helm ls -n istio-system
helm status istiod -n istio-system
kubectl get deployments -n istio-system
kubectl get pods -n istio-system
```

**Expected Output (pods):**

```text
NAME                      READY   STATUS    RESTARTS   AGE
istiod-...                1/1     Running   0          ...
```

**Questions:**

1. What does the `--wait` flag do, and why is it important here?
2. How do you apply a custom values file to the `istiod` chart?

---

## Part 4 — Install the Ingress Gateway

**Task:** Install the `istio/gateway` chart in its own namespace.

**Commands:**

```bash
kubectl create namespace istio-ingress

helm install istio-ingress istio/gateway \
  -n istio-ingress \
  --wait \
  --version 1.31.6
```

Verify:

```bash
kubectl get pods -n istio-ingress
kubectl get svc -n istio-ingress
```

**Expected Output (service):**

```text
NAME            TYPE           CLUSTER-IP    EXTERNAL-IP   PORT(S)
istio-ingress   LoadBalancer   ...           <pending>     ...
```

> On kind, `EXTERNAL-IP` stays `<pending>` without a MetalLB or cloud provider.

**Questions:**

1. Why is the gateway installed in a separate namespace from `istio-system`?
2. What label must NOT be on the gateway namespace?

---

## Part 5 — Upgrade with Helm

**Task:** Upgrade the `istiod` release to enable distributed tracing.

**Commands:**

```bash
helm upgrade istiod istio/istiod \
  -n istio-system \
  --set meshConfig.accessLogFile=/dev/stdout \
  --set meshConfig.enableTracing=true \
  --wait \
  --version 1.31.6
```

Verify the upgrade:

```bash
helm history istiod -n istio-system
```

**Expected Output:**

```text
REVISION  UPDATED   STATUS      CHART           DESCRIPTION
1         ...       superseded  istiod-1.31.6   Install complete
2         ...       deployed    istiod-1.31.6   Upgrade complete
```

**Questions:**

1. Why do you need to include `--set meshConfig.accessLogFile=/dev/stdout` again during the
   upgrade?
2. How do you roll back the `istiod` release to the previous revision?

---

## Challenge Exercise

**Scenario:** Your team uses a GitOps tool that renders Helm templates to Kubernetes YAML before
applying them. You need to generate the manifest for `istiod` without installing it.

**Requirements:**

1. Use `helm template` to render the `istiod` chart with access logging enabled.
2. Save the output to a file named `istiod-manifest.yaml`.
3. Identify two limitations of this approach compared to `helm install`.

**Hints:**

- `helm template <release-name> <chart> [flags]`
- Use `-n istio-system` and `--kube-version 1.36.0`.

<details>

<summary>Solution</summary>

```bash
helm template istiod istio/istiod \
  -n istio-system \
  --set meshConfig.accessLogFile=/dev/stdout \
  --kube-version 1.36.0 \
  --version 1.31.6 \
  > istiod-manifest.yaml

head -40 istiod-manifest.yaml
```

**Two limitations:**

1. `helm template` does not prune resources removed between releases; you must manually track
   and delete them.
2. `helm template` does not apply the manifest; you must run `kubectl apply` separately and
   create the namespace manually first.

</details>

---

## Exam-Style Tasks

The tasks below run against the cluster state at the end of Part 5: Helm-managed Istio with `istiod`
(access logging + tracing enabled) and the ingress gateway in `istio-ingress`. Tasks use only
`kubectl` and `istioctl` — no `helm` commands.

### Task 1: Generate the default profile manifest (5 pts)

Generate the Kubernetes manifests for the `default` profile to `/tmp/default-manifest.yaml` using
`istioctl manifest generate`. Count how many `Deployment` objects the manifest contains.

**Time target:** 4 min

**Docs:** [Configuration Profiles](https://istio.io/v1.31/docs/setup/additional-setup/config-profiles/) (search: `istioctl manifest generate`)

**Verify:**

```bash
grep "^kind: Deployment" /tmp/default-manifest.yaml | wc -l
# Expected: 2  (istiod + istio-ingressgateway)
```

<details><summary>Solution</summary>

```bash
istioctl manifest generate --set profile=default > /tmp/default-manifest.yaml
grep "^kind: Deployment" /tmp/default-manifest.yaml | wc -l
```

Expected output: `2`

</details>

### Task 2: Confirm istiod is not injected (5 pts)

Verify that `istiod` pods in `istio-system` show `1/1` READY (no Envoy sidecar injected into the
control plane namespace).

**Time target:** 4 min

**Docs:** [Install with istioctl](https://istio.io/v1.31/docs/setup/install/istioctl/) (search: `verify install`)

**Verify:**

```bash
kubectl get pod -l app=istiod -n istio-system
# Expected: istiod-... 1/1 Running (not 2/2)
```

<details><summary>Solution</summary>

```bash
kubectl get pod -l app=istiod -n istio-system
kubectl get namespace istio-system --show-labels | grep istio-injection
# istio-system does not carry istio-injection=enabled, so istiod runs without a sidecar
```

</details>

### Task 3: Enable sidecar injection for the default namespace (5 pts)

Label the `default` namespace for automatic sidecar injection and verify the label is set.
This namespace may remain labelled after cleanup.

**Time target:** 4 min

**Docs:** [Automatic sidecar injection](https://istio.io/v1.31/docs/setup/additional-setup/sidecar-injection/) (search: `istio-injection namespace label`)

**Verify:**

```bash
kubectl get namespace default --show-labels | grep "istio-injection=enabled"
# Expected: default  Active  ... istio-injection=enabled ...
```

<details><summary>Solution</summary>

```bash
kubectl label namespace default istio-injection=enabled
kubectl get namespace default --show-labels
```

</details>

---

## Cleanup

Remove all resources in reverse order:

```bash
# 1. Remove gateway
helm delete istio-ingress -n istio-ingress
kubectl delete namespace istio-ingress

# 2. Remove control plane
helm delete istiod -n istio-system

# 3. Remove base / CRDs
helm delete istio-base -n istio-system

# 4. Remove namespace
kubectl delete namespace istio-system
```

> **CRD note:** `helm delete` does NOT remove CRDs. If you want a clean slate for Lab 03, check
> for remaining CRDs:

```bash
kubectl get crd | grep istio.io
```

If CRDs remain, they will be reused by the next installation and are harmless.

---

## Summary

In this lab you:

- Added the Istio 1.31 Helm repository (`https://blob.istio.io/istio-release/charts`).
- Installed `istio/base`, `istio/istiod`, and `istio/gateway` in the correct order.
- Customized `istiod` with `meshConfig` values.
- Upgraded a Helm release.
- Generated a Helm template without installing it.

> **Exam-speed tip:** Know the three chart names (`base`, `istiod`, `gateway`), the namespace each
> goes in, and that `--wait` on `istiod` saves you from having to watch pods manually. If asked to
> verify a Helm install, `helm ls -n istio-system` is the fastest check.

---

## Solutions

<details>

<summary>Part 1 — Questions</summary>

1. The GCP bucket (`istio-release.storage.googleapis.com/charts`) was decommissioned for Istio
   1.31. The new location is `https://blob.istio.io/istio-release/charts`.
2. `helm show values istio/istiod`

</details>

<details>

<summary>Part 2 — Questions</summary>

1. `--set defaultRevision=default` wires up the validating webhook so that invalid Istio custom
   resources (bad `VirtualService`, etc.) are rejected at admission time.
2. The install fails because the CRDs from `istio/base` don't exist yet and `istiod` depends on
   them.

</details>

<details>

<summary>Part 3 — Questions</summary>

1. `--wait` blocks the `helm install` command until all pods and deployments in the chart are
   ready. Without it the command returns immediately and you must poll separately.
2. Create a values YAML file and pass it with `-f my-values.yaml`.

</details>

<details>

<summary>Part 4 — Questions</summary>

1. Separating the gateway from the control plane namespace follows the principle of least
   privilege and simplifies RBAC. The gateway only needs access to its own namespace's secrets.
2. The namespace must NOT have `istio-injection=disabled`. That label prevents the gateway pod
   from getting its sidecar injected and breaks it.

</details>

<details>

<summary>Part 5 — Questions</summary>

1. Helm `upgrade` only applies the values you pass in the new command. If you omit a value that
   was set before, Helm resets it to the chart's default. Always pass all required values on
   upgrade.
2. `helm rollback istiod -n istio-system` rolls back to the previous revision. Use
   `helm history istiod -n istio-system` to see the revision number to target.

</details>
