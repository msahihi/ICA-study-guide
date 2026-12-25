# Lab 01 — Install Istio with istioctl

## Objectives

By the end of this lab you will be able to:

1. Download and configure the `istioctl` 1.31.6 CLI.
2. Run a pre-flight check before installation.
3. Install Istio using the `demo` profile.
4. Verify the control plane and sidecar injection.
5. Uninstall Istio cleanly.

## Prerequisites

- Kubernetes 1.36 cluster (kind cluster named `ica`; see [../README.md](../README.md) for setup).
- Istio version: **1.31.6**.
- `kubectl` configured to target the `ica` cluster (`kubectl config current-context` = `kind-ica`).
- Approximately 20 minutes.

## Estimated Time

35 minutes.

---

## Part 1 — Download istioctl

**Task:** Download the Istio 1.31.6 release and add `istioctl` to your PATH.

**Commands:**

```bash
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.31.6 sh -
cd istio-1.31.6
export PATH=$PWD/bin:$PATH
```

Confirm the binary works:

```bash
istioctl version
```

**Expected Output:**

```text
Istio is not present in the cluster: no running Istio pods in namespace "istio-system"
client version: 1.31.6
```

The first line is expected before Istio is installed.

List the built-in profiles that ship in the release archive (you are inside `istio-1.31.6`):

```bash
ls manifests/profiles/
```

```text
ambient.yaml  default.yaml  demo.yaml  empty.yaml  minimal.yaml  openshift-ambient.yaml  openshift.yaml  preview.yaml  remote.yaml  stable.yaml
```

**Questions:**

1. Where do you find the built-in profiles? (`istioctl profile list` no longer exists in 1.31.)
2. What is the difference between the `default` and `demo` profiles?

---

## Part 2 — Pre-Flight Check

**Task:** Confirm the cluster is compatible with Istio 1.31.6.

**Commands:**

```bash
istioctl x precheck
```

**Expected Output:**

```text
✔ No issues found when checking the cluster. Istio is safe to install or upgrade!
  To get started, check out https://istio.io/latest/docs/setup/getting-started/.
```

If you see warnings, resolve them before proceeding. Common issues include missing API server
flags or incompatible Kubernetes versions.

**Questions:**

1. What types of issues does `istioctl x precheck` detect?
2. When else should you run this command besides initial installation?

---

## Part 3 — Install Istio with the Demo Profile

**Task:** Install Istio using the `demo` profile and enable access logging.

**Commands:**

```bash
istioctl install \
  --set profile=demo \
  --set meshConfig.accessLogFile=/dev/stdout \
  --skip-confirmation
```

Watch the output as each component is installed. When finished, check the control plane:

```bash
kubectl get pods -n istio-system
kubectl get svc -n istio-system
```

**Expected Output (pods):**

```text
NAME                                    READY   STATUS    RESTARTS   AGE
istio-egressgateway-...                 1/1     Running   0          ...
istio-ingressgateway-...                1/1     Running   0          ...
istiod-...                              1/1     Running   0          ...
```

**Expected Output (services):**

```text
NAME                   TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)
istio-egressgateway    ClusterIP      ...             <none>        ...
istio-ingressgateway   LoadBalancer   ...             <pending>     ...
istiod                 ClusterIP      ...             <none>        15010/TCP,...
```

> On kind, `EXTERNAL-IP` is `<pending>` for `LoadBalancer` services because there is no cloud
> provider. This is expected.

**Questions:**

1. Why does the `demo` profile include an egress gateway but `default` does not?
2. What does `meshConfig.accessLogFile=/dev/stdout` enable, and how do you read the logs?

---

## Part 4 — Enable Sidecar Injection and Deploy a Workload

**Task:** Label the `default` namespace for sidecar injection and deploy a test workload.

**Commands:**

```bash
# Label the namespace
kubectl label namespace default istio-injection=enabled

# Verify the label
kubectl get namespace default --show-labels

# Deploy bookinfo sample application
kubectl apply -f samples/bookinfo/platform/kube/bookinfo.yaml
```

Wait for pods to be ready:

```bash
kubectl get pods -n default -w
```

Once all pods are `Running`, check that sidecars were injected:

```bash
kubectl get pods -n default
```

**Expected Output:**

```text
NAME                              READY   STATUS    RESTARTS   AGE
details-v1-...                    2/2     Running   0          ...
productpage-v1-...                2/2     Running   0          ...
ratings-v1-...                    2/2     Running   0          ...
reviews-v1-...                    2/2     Running   0          ...
reviews-v2-...                    2/2     Running   0          ...
reviews-v3-...                    2/2     Running   0          ...
```

The `2/2` in the READY column confirms two containers per pod: the application and the injected `istio-proxy`.

> **Note:** On Kubernetes 1.29+ Istio 1.31 deploys `istio-proxy` as a *native sidecar init container*
> (an init container with `restartPolicy: Always`) rather than a regular container.
> `kubectl get pod ... -o jsonpath='{.spec.containers[*].name}'` therefore returns only the app
> name. Use `kubectl get pods` and check that READY shows `2/2` to confirm injection.

**Questions:**

1. How can you prevent sidecar injection for a specific pod even when the namespace is labeled?
2. What two containers does Istio inject, and what is each one's role?

---

## Part 5 — Verify Traffic and Access Logs

**Task:** Confirm Istio is intercepting traffic and that access logs appear.

**Commands:**

```bash
# Deploy the sleep sample to generate traffic
kubectl apply -f samples/sleep/sleep.yaml -n default
kubectl wait --for=condition=Ready pod -l app=sleep -n default --timeout=60s

# Get the productpage pod name
PROD_POD=$(kubectl get pod -l app=productpage -o jsonpath='{.items[0].metadata.name}')
SLEEP_POD=$(kubectl get pod -l app=sleep -n default -o jsonpath='{.items[0].metadata.name}')

# Send traffic through the mesh from sleep to productpage
kubectl exec "$SLEEP_POD" -- curl -s http://productpage:9080/productpage > /dev/null
```

Check the sidecar access log on the productpage pod:

```bash
kubectl logs "$PROD_POD" -c istio-proxy --tail=5
```

**Expected Output** (access log lines, format may vary):

```text
[2026-...] "GET /productpage HTTP/1.1" 200 - via_upstream - "-" 0 15072 ... inbound|9080||
[2026-...] "GET /details/0 HTTP/1.1" 200 - via_upstream - "-" 0 178 ... outbound|9080||details...
```

> The first line is the inbound request from sleep; the second shows productpage's outbound
> call to details. Both appear in the productpage `istio-proxy` log when access logging is
> enabled with `meshConfig.accessLogFile=/dev/stdout`.

---

## Challenge Exercise

**Scenario:** A development team wants a separate `staging` namespace with sidecar injection
enabled but needs Istio's `prometheus` add-on installed.

**Requirements:**

1. Create a namespace named `staging` with sidecar injection enabled.
2. Deploy the `httpbin` sample application (`samples/httpbin/httpbin.yaml`) to `staging`.
3. Verify that httpbin has an `istio-proxy` sidecar.
4. Find where the Istio add-ons (Prometheus, Kiali, etc.) live in the downloaded release and
   identify the command to install them.

**Hints:**

- Istio add-ons are in `samples/addons/`.
- `kubectl apply -f samples/addons/prometheus.yaml` installs Prometheus.

<details>

<summary>Solution</summary>

```bash
# 1. Create namespace with injection
kubectl create namespace staging
kubectl label namespace staging istio-injection=enabled

# 2. Deploy httpbin
kubectl apply -f samples/httpbin/httpbin.yaml -n staging

# 3. Verify sidecar (2/2 READY confirms injection)
kubectl get pods -n staging -l app=httpbin
# Expected: httpbin-... 2/2 Running

# 4. Install Prometheus
kubectl apply -f samples/addons/prometheus.yaml
kubectl get pods -n istio-system -l app.kubernetes.io/name=prometheus
```

</details>

---

## Exam-Style Tasks

The tasks below run against the cluster state at the end of Part 5: Istio `demo` installed with
access logging, `bookinfo` and `sleep` running in `default`, `httpbin` running in `staging`.
Tasks are independent and non-destructive to the running installation.

### Task 1: Generate the minimal profile manifest (5 pts)

Generate the full Kubernetes manifest for the `minimal` profile to `/tmp/minimal-manifest.yaml`.
Count how many `Deployment` objects the manifest contains.

**Time target:** 4 min

**Docs:** [Configuration Profiles](https://istio.io/v1.31/docs/setup/additional-setup/config-profiles/) (search: `istioctl manifest generate`)

**Verify:**

```bash
grep "^kind: Deployment" /tmp/minimal-manifest.yaml | wc -l
# Expected: 1  (only istiod; minimal profile has no gateways)
```

<details><summary>Solution</summary>

```bash
istioctl manifest generate --set profile=minimal > /tmp/minimal-manifest.yaml
grep "^kind: Deployment" /tmp/minimal-manifest.yaml | wc -l
```

Expected output: `1`

</details>

### Task 2: Verify proxy sync with istiod (5 pts)

Use `istioctl proxy-status` to list all Envoy sidecars connected to istiod.
Confirm that every Pod in the `default` namespace appears in the output.

**Time target:** 4 min

**Docs:** [Troubleshooting](https://istio.io/v1.31/docs/ops/diagnostic-tools/proxy-cmd/) (search: `proxy-status`)

**Verify:**

```bash
istioctl proxy-status | grep "\.default "
# Expected: one line per bookinfo/sleep pod showing SYNCED or current status
```

<details><summary>Solution</summary>

```bash
istioctl proxy-status
# Review the NAME column; every pod.default should be listed
istioctl proxy-status | grep "\.default "
```

</details>

### Task 3: Enable sidecar injection for a new namespace (5 pts)

Create a namespace named `exam-test` and label it for automatic sidecar injection.
Verify the label is set. This namespace may remain after cleanup.

**Time target:** 4 min

**Docs:** [Automatic sidecar injection](https://istio.io/v1.31/docs/setup/additional-setup/sidecar-injection/) (search: `sidecar injection namespace label`)

**Verify:**

```bash
kubectl get namespace exam-test --show-labels | grep "istio-injection=enabled"
# Expected: exam-test  Active  ... istio-injection=enabled ...
```

<details><summary>Solution</summary>

```bash
kubectl create namespace exam-test
kubectl label namespace exam-test istio-injection=enabled
kubectl get namespace exam-test --show-labels
```

</details>

---

## Cleanup

Remove the resources created in this lab:

```bash
# Remove bookinfo and sleep
kubectl delete -f samples/bookinfo/platform/kube/bookinfo.yaml
kubectl delete -f samples/sleep/sleep.yaml -n default

# Remove staging namespace
kubectl delete namespace staging

# Remove injection label from default
kubectl label namespace default istio-injection-

# Uninstall Istio
istioctl uninstall --purge -y
kubectl delete namespace istio-system
```

---

## Summary

In this lab you:

- Downloaded and configured `istioctl` 1.31.6.
- Ran `istioctl x precheck` to verify cluster compatibility.
- Installed Istio with the `demo` profile and access logging enabled.
- Labeled a namespace for sidecar injection and confirmed the proxy was injected.
- Read access logs from the `istio-proxy` container.

> **Exam-speed tip:** In the exam you can run `istioctl install --set profile=demo -y` (using `-y`
> as an alias for `--skip-confirmation`) and check pods with `kubectl get po -n istio-system`.
> Memorize: `kubectl label namespace <ns> istio-injection=enabled` and
> `kubectl rollout restart deployment -n <ns>`.

---

## Solutions

<details>

<summary>Part 1 — Questions</summary>

1. The profiles are the YAML files in `manifests/profiles/` of the release archive, and are
   listed in the "Installation Configuration Profiles" page of the docs. Use
   `istioctl manifest generate --set profile=<name>` to see everything a profile installs.
2. `default` installs istiod and an ingress gateway. `demo` also installs an egress gateway,
   enables access logging to `/dev/stdout`, adds extension providers for tracing and logging,
   and uses lower resource requests (for example `10m` CPU and `40Mi` memory for the egress
   gateway, against `100m` and `128Mi` for the default ingress gateway) so it fits on small clusters.

</details>

<details>

<summary>Part 2 — Questions</summary>

1. `istioctl x precheck` detects: deprecated Istio API versions in existing resources, CRD
   compatibility issues, known upgrade blockers, and API server configuration problems.
2. You should also run it **before every upgrade**, using the new version's `istioctl` binary.

</details>

<details>

<summary>Part 3 — Questions</summary>

1. The `demo` profile is designed for feature evaluation. It includes an egress gateway to
   demonstrate egress traffic control. The `default` profile omits it to reduce resource use in
   production.
2. `meshConfig.accessLogFile=/dev/stdout` configures each Envoy proxy to write access logs to
   standard output. Read them with `kubectl logs <pod-name> -c istio-proxy`.

</details>

<details>

<summary>Part 4 — Questions</summary>

1. Add the annotation `sidecar.istio.io/inject: "false"` to the pod's `metadata.annotations`.
2. `istio-init` (init container): sets up `iptables` rules to redirect traffic through the proxy.
   `istio-proxy` (sidecar container): the Envoy proxy that intercepts and processes traffic.

</details>
