# Lab 03 — Ambient Mode

## Objectives

By the end of this lab you will be able to:

1. Install Istio using the `ambient` profile.
2. Understand the components installed by the ambient profile.
3. Enroll a namespace in the ambient mesh without restarting pods.
4. Verify ztunnel is handling traffic with mTLS.
5. Create a waypoint proxy for Layer 7 features.

## Prerequisites

- Kubernetes 1.36 cluster (kind cluster named `ica`; see [../README.md](../README.md)).
- Istio not currently installed (clean cluster or run cleanup from Lab 02).
- `istioctl` 1.31.6 on your PATH.
- Istio version: **1.31.6**.
- Approximately 25 minutes.

## Estimated Time

40 minutes.

---

## Part 1 — Install Istio in Ambient Mode

**Task:** Install Istio using the `ambient` profile and confirm the new components.

**Commands:**

```bash
# Install with the ambient profile
istioctl install --set profile=ambient --skip-confirmation

# Verify all pods are running
kubectl get pods -n istio-system
```

**Expected Output:**

```text
NAME                     READY   STATUS    RESTARTS   AGE
istio-cni-node-...       1/1     Running   0          ...
istio-cni-node-...       1/1     Running   0          ...
istio-cni-node-...       1/1     Running   0          ...
istiod-...               1/1     Running   0          ...
ztunnel-...              1/1     Running   0          ...
ztunnel-...              1/1     Running   0          ...
ztunnel-...              1/1     Running   0          ...
```

On the 3-node kind cluster (`ica`) you will see 3 `istio-cni-node` pods and 3 `ztunnel` pods
(one per node), plus one `istiod` pod.

**Questions:**

1. How many `ztunnel` pods do you expect on a 3-node kind cluster?
2. What is the purpose of the `istio-cni-node` DaemonSet in ambient mode?

---

## Part 2 — Deploy Test Workloads

**Task:** Deploy `httpbin` and `sleep` sample applications without sidecar injection labels.

**Commands:**

```bash
# Install Kubernetes Gateway API CRDs (required for waypoints)
kubectl get crd gateways.gateway.networking.k8s.io &>/dev/null || \
  kubectl apply --server-side -f \
  https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.0/standard-install.yaml

# Deploy workloads to default namespace (no injection label yet)
kubectl apply -f samples/httpbin/httpbin.yaml -n default
kubectl apply -f samples/sleep/sleep.yaml -n default

# Wait for pods
kubectl get pods -n default -w
```

Once pods are running, check for sidecars — there should be none:

```bash
kubectl get pod -l app=httpbin -o jsonpath='{.items[0].spec.containers[*].name}'
```

**Expected Output:**

```text
httpbin
```

Only one container (the application). No `istio-proxy` sidecar.

**Questions:**

1. In sidecar mode, what would you need to do before deploying to get the sidecar injected?
2. Why is there no `istio-proxy` container here even though Istio is installed?

---

## Part 3 — Enroll the Namespace in Ambient Mode

**Task:** Add the namespace label to enroll the `default` namespace in the ambient mesh.
No pod restarts are required.

**Commands:**

```bash
kubectl label namespace default istio.io/dataplane-mode=ambient

# Verify the label
kubectl get namespace default --show-labels
```

Check that ztunnel is tracking the workloads:

```bash
istioctl ztunnel-config workload
```

**Expected Output** (abbreviated, all namespaces shown):

```text
NAMESPACE  POD NAME       ADDRESS   NODE    WAYPOINT  PROTOCOL
default    httpbin-...    ...       ...     None      HBONE
default    sleep-...      ...       ...     None      HBONE
```

> `PROTOCOL=HBONE` confirms the pods are enrolled in ambient mode: ztunnel is handling their
> L4 traffic with mTLS over HBONE (HTTP-Based Overlay Network Environment). Non-enrolled pods
> show `TCP`.
> **Note:** `istioctl ztunnel-config workload` lists all namespaces; the command does not
> support `-n` for namespace filtering. Pipe to `grep default` to narrow the output.

**Questions:**

1. What is the key operational advantage of namespace enrollment in ambient mode vs. sidecar mode?
2. What does `WAYPOINT=None` mean for the enrolled workloads?

---

## Part 4 — Test L4 Connectivity

**Task:** Verify that traffic between the enrolled workloads is encrypted by ztunnel.

**Commands:**

```bash
# Get the sleep pod name
SLEEP_POD=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Send a request from sleep to httpbin
kubectl exec "$SLEEP_POD" -- curl -s http://httpbin:8000/headers
```

**Expected Output** (abbreviated):

```json
{
  "headers": {
    "Host": "httpbin:8000",
    "User-Agent": "curl/8.16.0",
    ...
  }
}
```

The request succeeds, confirming L4 connectivity through ztunnel. At this layer ztunnel
establishes mTLS between the two ztunnel instances (one on each workload's node) using
HBONE tunneling, but it does not modify HTTP application headers. To observe L7 headers
(such as `X-Forwarded-Client-Cert`) you need a waypoint proxy (see Part 5).

**Questions:**

1. How can you confirm that ztunnel is providing mTLS without seeing application-layer headers?
2. Where does ztunnel run, and how does it differ from a sidecar?

---

## Part 5 — Add a Waypoint for Layer 7 Features

**Task:** Create a waypoint proxy for the `default` namespace to enable L7 traffic management.

**Commands:**

```bash
# Create a waypoint for the default namespace
istioctl waypoint apply --enroll-namespace --namespace default

# Verify the waypoint was created
# Use the full resource name to avoid ambiguity with the Istio networking.istio.io Gateway CRD
kubectl get gateway.gateway.networking.k8s.io -n default
kubectl get pods -n default -l gateway.istio.io/managed=istio.io-mesh-controller
```

**Expected Output (gateway):**

```text
NAME       CLASS            ADDRESS   PROGRAMMED   AGE
waypoint   istio-waypoint   ...       True         ...
```

Verify which services now send their traffic through the waypoint:

```bash
istioctl ztunnel-config service | awk 'NR==1 || $1=="default"'
```

**Expected Output** (one line per Service; other columns trimmed):

```text
NAMESPACE    SERVICE NAME   SERVICE VIP     WAYPOINT   ENDPOINTS
default      httpbin        10.96.x.x       waypoint   1/1
default      waypoint       10.96.x.x       None       1/1
```

> **Note:** A waypoint handles traffic addressed to **services** by default (when its Gateway
> has no `istio.io/waypoint-for` label, or the label is `service`). That is why
> the service view above shows `WAYPOINT=waypoint`, while `istioctl ztunnel-config workload`
> keeps showing `WAYPOINT=None` for the pods. A workload-level assignment only appears there
> when the waypoint is created with `--for workload` or `--for all`.

**Questions:**

1. What additional Istio features become available once a waypoint is deployed?
2. How is a waypoint different from an ingress gateway?

---

## Challenge Exercise

**Scenario:** Your team wants to use ambient mode for a `testing` namespace but sidecar mode for
the `production` namespace, all within the same cluster and the same Istio installation.

**Requirements:**

1. Create a `testing` namespace enrolled in ambient mode.
2. Create a `production` namespace with sidecar injection enabled.
3. Deploy `sleep` to both namespaces.
4. Verify that the `testing/sleep` pod has no sidecar but is enrolled in ambient, while
   `production/sleep` has an `istio-proxy` sidecar.

**Hints:**

- Both modes can coexist in the same cluster.
- The ambient profile installs istiod which also handles sidecar injection.

<details>

<summary>Solution</summary>

```bash
# Create and configure namespaces
kubectl create namespace testing
kubectl label namespace testing istio.io/dataplane-mode=ambient

kubectl create namespace production
kubectl label namespace production istio-injection=enabled

# Deploy sleep to both
kubectl apply -f samples/sleep/sleep.yaml -n testing
kubectl apply -f samples/sleep/sleep.yaml -n production

# Wait for pods
kubectl get pods -n testing
kubectl get pods -n production

# Verify testing: no sidecar, enrolled in ambient (1/1 READY)
kubectl get pods -n testing -l app=sleep
# Expected: sleep-... 1/1 Running

istioctl ztunnel-config workload | grep testing
# Expected: PROTOCOL=HBONE

# Verify production: has sidecar injected (2/2 READY)
kubectl get pods -n production -l app=sleep
# Expected: sleep-... 2/2 Running
```

</details>

---

## Exam-Style Tasks

The tasks below run against the cluster state at the end of Part 5: Istio ambient installed,
`default` namespace enrolled in ambient with `httpbin` and `sleep` running, waypoint deployed
in `default`. Tasks are independent and use fresh namespace names where new resources are created.

### Task 1: Enroll a new namespace in ambient mode (4 pts)

Create namespace `ambient-verify` and enroll it in the ambient mesh.
Confirm the namespace label is correctly set.

**Time target:** 4 min

**Docs:** [Ambient Getting Started](https://istio.io/v1.31/docs/ambient/getting-started/) (search: `ambient mode namespace label`)

**Verify:**

```bash
kubectl get namespace ambient-verify --show-labels | grep "istio.io/dataplane-mode=ambient"
# Expected: ambient-verify  Active  ... istio.io/dataplane-mode=ambient ...
```

<details><summary>Solution</summary>

```bash
kubectl create namespace ambient-verify
kubectl label namespace ambient-verify istio.io/dataplane-mode=ambient
kubectl get namespace ambient-verify --show-labels
```

</details>

### Task 2: Confirm httpbin is enrolled in ambient mode (3 pts)

Verify that the `httpbin` pod in the `default` namespace is enrolled in the ambient mesh.
Use `istioctl ztunnel-config workload` and confirm `PROTOCOL=HBONE` for `httpbin`.

**Time target:** 4 min

**Docs:** [Verify ambient mode](https://istio.io/v1.31/docs/ambient/getting-started/) (search: `ztunnel-config workload HBONE`)

**Verify:**

```bash
istioctl ztunnel-config workload | grep "^default.*httpbin"
# Expected: default  httpbin-...  ...  HBONE
```

<details><summary>Solution</summary>

```bash
istioctl ztunnel-config workload | grep default
# Confirm the httpbin pod row shows PROTOCOL=HBONE
```

</details>

### Task 3: Deploy a waypoint in a new namespace (3 pts)

Create namespace `waypoint-test`, enroll it in ambient mode, and deploy a waypoint proxy for
the namespace using `istioctl waypoint apply`. Verify the waypoint `Gateway` resource exists
in `waypoint-test`.

**Time target:** 5 min

**Docs:** [Waypoint proxies](https://istio.io/v1.31/docs/ambient/usage/waypoint/) (search: `istioctl waypoint apply`)

**Verify:**

```bash
kubectl get gateway.gateway.networking.k8s.io -n waypoint-test
# Expected: NAME=waypoint  CLASS=istio-waypoint  PROGRAMMED=True
```

<details><summary>Solution</summary>

```bash
kubectl create namespace waypoint-test
kubectl label namespace waypoint-test istio.io/dataplane-mode=ambient
istioctl waypoint apply --enroll-namespace --namespace waypoint-test
kubectl get gateway.gateway.networking.k8s.io -n waypoint-test
kubectl get pods -n waypoint-test -l gateway.istio.io/managed=istio.io-mesh-controller
```

</details>

---

## Cleanup

```bash
# Remove waypoint
istioctl waypoint delete waypoint --namespace default

# Remove workloads
kubectl delete -f samples/httpbin/httpbin.yaml
kubectl delete -f samples/sleep/sleep.yaml
kubectl delete namespace testing production

# Remove ambient label from default
kubectl label namespace default istio.io/dataplane-mode-

# Uninstall Istio
istioctl uninstall --purge -y
kubectl delete namespace istio-system
```

---

## Summary

In this lab you:

- Installed Istio with the `ambient` profile, which adds istiod, Istio CNI, and ztunnel.
- Enrolled a namespace in the ambient mesh with a single `kubectl label` command and no pod
  restarts.
- Confirmed ztunnel is providing L4 mTLS by verifying `PROTOCOL=HBONE` in `istioctl ztunnel-config workload`.
- Created a waypoint proxy to unlock L7 Istio features for the namespace.

> **Exam-speed tip:** Know these two commands cold:
>
> - Enroll: `kubectl label namespace <ns> istio.io/dataplane-mode=ambient`
> - Waypoint: `istioctl waypoint apply --enroll-namespace --namespace <ns>`
> - Verify: `istioctl ztunnel-config workload`

---

## Solutions

<details>

<summary>Part 1 — Questions</summary>

1. One `ztunnel` pod per node — so 3 pods on a 3-node kind cluster (1 control plane + 2 workers).
   `ztunnel` runs as a `DaemonSet`.
2. The Istio CNI plugin intercepts pod scheduling events and configures iptables rules on the
   node to redirect traffic through ztunnel, without needing an `istio-init` init container.

</details>

<details>

<summary>Part 2 — Questions</summary>

1. In sidecar mode you would label the namespace with `istio-injection=enabled` before deploying
   (or restart pods after labeling).
2. Ambient mode does not use sidecars. The namespace hasn't been enrolled in ambient mode yet, so
   there is no proxy involvement at all — traffic flows natively.

</details>

<details>

<summary>Part 3 — Questions</summary>

1. No pod restart is required. In sidecar mode, pods must be restarted after adding the injection
   label to get the sidecar injected.
2. `WAYPOINT=None` means no waypoint is assigned to the workload itself, so ztunnel only
   provides L4 processing (mTLS, L4 authorization) for traffic addressed to the pod. Before a
   waypoint exists that is true for every enrolled workload. Later, in Part 5, service-addressed
   traffic goes through the waypoint, which shows in `istioctl ztunnel-config service`.

</details>

<details>

<summary>Part 4 — Questions</summary>

1. Check `istioctl ztunnel-config workload` and confirm `PROTOCOL=HBONE` for the pods. You can
   also inspect ztunnel logs (`kubectl logs -l app=ztunnel -n istio-system`) to see connection
   events, or check that ztunnel certificates were issued with
   `istioctl ztunnel-config certificate`.
2. ztunnel runs as a DaemonSet with one pod per node — it is a node-level proxy shared by all
   pods on that node. A sidecar runs inside the pod, one per workload.

</details>

<details>

<summary>Part 5 — Questions</summary>

1. With a waypoint, you can use `VirtualService`, `DestinationRule`, `AuthorizationPolicy` for
   HTTP-based authorization, `RequestAuthentication` for JWT validation, fault injection, retries,
   timeouts, and traffic shifting.
2. A waypoint is an internal mesh proxy for L7 processing between workloads inside the mesh. An
   ingress gateway is an edge proxy that handles traffic entering the mesh from outside the
   cluster.

</details>
