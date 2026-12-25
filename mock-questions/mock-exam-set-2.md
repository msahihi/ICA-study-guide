# ICA Mock Exam - Set 2

> **Exam format**: 16 hands-on tasks on a live Kubernetes cluster. No multiple-choice questions.
> This is a simulation of the real Istio Certified Associate (ICA) performance-based exam.

## Exam Information

| Item | Value |
| ------ | ------- |
| Format | Performance-based, hands-on cluster tasks |
| Tasks | 16 |
| Duration | 120 minutes |
| Total points | 100 (each task has an individual point value) |
| Passing benchmark | **68%** (official ICA passing score) |
| Istio version | 1.31.x (commands written for 1.31.6) |
| Kubernetes version | 1.36 (kind cluster named `ica`; see [labs/README.md](../labs/README.md)) |
| Allowed references | <https://istio.io/> and <https://kubernetes.io/> (bookmarked tabs only; no AI tools) |

This set is intentionally **harder** than Set 1. Tasks involve multi-step scenarios, combined features,
and troubleshooting broken configurations. Expect 7–10 minutes per task on average.

## Domain Distribution

| Domain | Tasks | Points | Weight |
| -------- | ------- | -------- | -------- |
| 1 — Installation, Upgrades & Configuration | Tasks 1–3 | 20 | 20% |
| 2 — Traffic Management | Tasks 4–9 | 35 | 35% |
| 3 — Securing Workloads | Tasks 10–13 | 25 | 25% |
| 4 — Troubleshooting | Tasks 14–16 | 20 | 20% |

**Points per task**:

| Task | Points | Domain |
| ------ | -------- | -------- |
| 1 | 7 | Installation, Upgrades & Configuration |
| 2 | 7 | Installation, Upgrades & Configuration |
| 3 | 6 | Installation, Upgrades & Configuration |
| 4 | 6 | Traffic Management |
| 5 | 6 | Traffic Management |
| 6 | 6 | Traffic Management |
| 7 | 7 | Traffic Management |
| 8 | 5 | Traffic Management |
| 9 | 5 | Traffic Management |
| 10 | 7 | Securing Workloads |
| 11 | 6 | Securing Workloads |
| 12 | 6 | Securing Workloads |
| 13 | 6 | Securing Workloads |
| 14 | 7 | Troubleshooting |
| 15 | 7 | Troubleshooting |
| 16 | 6 | Troubleshooting |

## Setup

### Prerequisites

Complete the cluster and tool setup from [labs/README.md](../labs/README.md) before continuing. You need:

- A running `ica` kind cluster (Kubernetes v1.36)
- `istioctl` 1.31.6 in your `PATH`
- `kubectl` with the `ica` context active

Add the shell shortcuts that also help on exam day:

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
```

### Install Istio

This exam assumes Istio is installed with the **default profile** using `istioctl`. Run this once before
starting the tasks:

```bash
istioctl install --set profile=default -y
kubectl -n istio-system wait --for=condition=available deployment/istiod --timeout=120s
```

Install the **Gateway API CRDs** (required for Task 4):

> **Note**: Gateway API CRD installation uses a GitHub URL and is **not part of the exam** (exam
> hosts have no internet access to `github.com`). Run this in your local setup only.

```bash
kubectl get crd gateways.gateway.networking.k8s.io &>/dev/null || \
  kubectl apply -f \
  https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.0/standard-install.yaml
```

Confirm the `istio` GatewayClass is present:

```bash
kubectl get gatewayclass istio
```

### Create the demo JWT file

Create a local copy of the Istio demo JWT for use in security tasks (Tasks 10 and 12). This is
**setup only** — on a real exam the token file would be pre-staged on the exam host.

```bash
# Download the Istio published demo JWT once and save it locally
curl -sL \
  https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/demo.jwt \
  -o /tmp/demo.jwt
# Confirm it was saved
test -s /tmp/demo.jwt && echo "demo.jwt ready" || echo "ERROR: download failed"
```

> **Note**: This download step is **not part of the exam**. The JWT token and its matching public
> key (JWKS) are inline in the task solutions below so tasks do not depend on GitHub access.

### Deploy Exam Workloads

Run this script once to create the `shop` namespace and all sample applications:

```bash
# 1. Create the shop namespace with sidecar injection enabled
kubectl create namespace shop
kubectl label namespace shop istio-injection=enabled

# 2. Deploy httpbin v1 and v2 with separate Services
kubectl apply -n shop -f - <<'MANIFEST'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: httpbin
  namespace: shop
---
apiVersion: v1
kind: Service
metadata:
  name: httpbin
  namespace: shop
  labels:
    app: httpbin
    service: httpbin
spec:
  ports:
  - name: http
    port: 80
    targetPort: 8080
  selector:
    app: httpbin
---
apiVersion: v1
kind: Service
metadata:
  name: httpbin-v1
  namespace: shop
  labels:
    app: httpbin
    version: v1
spec:
  ports:
  - name: http
    port: 80
    targetPort: 8080
  selector:
    app: httpbin
    version: v1
---
apiVersion: v1
kind: Service
metadata:
  name: httpbin-v2
  namespace: shop
  labels:
    app: httpbin
    version: v2
spec:
  ports:
  - name: http
    port: 80
    targetPort: 8080
  selector:
    app: httpbin
    version: v2
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpbin-v1
  namespace: shop
spec:
  replicas: 1
  selector:
    matchLabels:
      app: httpbin
      version: v1
  template:
    metadata:
      labels:
        app: httpbin
        version: v1
    spec:
      serviceAccountName: httpbin
      containers:
      - name: httpbin
        image: docker.io/mccutchen/go-httpbin:v2.15.0
        ports:
        - containerPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpbin-v2
  namespace: shop
spec:
  replicas: 1
  selector:
    matchLabels:
      app: httpbin
      version: v2
  template:
    metadata:
      labels:
        app: httpbin
        version: v2
    spec:
      serviceAccountName: httpbin
      containers:
      - name: httpbin
        image: docker.io/mccutchen/go-httpbin:v2.15.0
        ports:
        - containerPort: 8080
MANIFEST

# 3. Deploy the sleep (curl) sample from the Istio release directory
# Run this from the directory where you downloaded Istio (same as labs/README.md convention)
ISTIO_DIR="${ISTIO_DIR:-$PWD/istio-1.31.6}"
kubectl apply -n shop -f "$ISTIO_DIR/samples/sleep/sleep.yaml"

# 4. Deploy fortio for circuit-breaking tests
kubectl apply -n shop -f - <<'MANIFEST'
apiVersion: v1
kind: Service
metadata:
  name: fortio
  namespace: shop
  labels:
    app: fortio
spec:
  ports:
  - port: 8080
    name: http
  selector:
    app: fortio
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fortio-deploy
  namespace: shop
spec:
  replicas: 1
  selector:
    matchLabels:
      app: fortio
  template:
    metadata:
      labels:
        app: fortio
      annotations:
        proxy.istio.io/config: |
          proxyStatsMatcher:
            inclusionPrefixes:
            - cluster.outbound
            - cluster_manager
            - listener_manager
            - server
            - cluster.xds-grpc
    spec:
      containers:
      - name: fortio
        image: docker.io/fortio/fortio:latest_release
        ports:
        - containerPort: 8080
          name: http
MANIFEST

# 5. Wait for all pods (each should show 2/2 — app + Envoy sidecar)
kubectl -n shop rollout status deployment/httpbin-v1
kubectl -n shop rollout status deployment/httpbin-v2
kubectl -n shop rollout status deployment/sleep
kubectl -n shop rollout status deployment/fortio-deploy

kubectl get pods -n shop
```

**Expected output**: All pods show `2/2` in the READY column.

### Exam Rules

- **Allowed docs**: <https://istio.io/> and <https://kubernetes.io/> only. No other browser tabs.
- **Shell alias**: `k` is aliased to `kubectl`; use it to save time.
- **Target pace**: ~7 minutes per task. Skip blocked tasks and return to them.
- **Resources accumulate**: do not recreate the cluster between tasks unless a task explicitly says so.
- **Verify everything**: each task has verification steps — run them before moving on.
- **Copy from docs**: find a YAML example in the Istio docs and adapt it rather than typing from scratch.

> **How exam hosts work**: On the real ICA exam each task specifies a host (`Context: host base`,
> `Context: host node1`, etc.) and you `ssh <host>` before working and `exit` back to `base`
> between tasks. On this kind setup there is no `ssh`; run everything directly from your
> workstation terminal. The Setup section above is **not part of the exam** — the exam environment
> is pre-configured.

---

## Section 1: Domain 1 — Installation, Upgrades & Configuration

### Task 1 (7 points)

**Context**: host `base`, cluster `ica`, namespace `istio-system`

**Time target**: 7 min

**Scenario**: Istio is already running (installed with `istioctl install --set profile=default`).
Customize the existing installation using an `IstioOperator` overlay — without uninstalling and
reinstalling. The mesh must emit Envoy access logs and the ingress gateway must have CPU and memory
resource requests configured.

**Requirements**:

- Create an `IstioOperator` overlay file named `/tmp/istio-overlay.yaml` that:
  - Sets `meshConfig.accessLogFile` to `/dev/stdout`
  - Sets the ingress gateway component (`istio-ingressgateway`) CPU request to `100m` and memory
    request to `128Mi`
- Apply the overlay with `istioctl install -f /tmp/istio-overlay.yaml -y` (Istio merges this
  overlay into the existing installation).
- Verify that the `istio` ConfigMap in `istio-system` reflects the `accessLogFile` setting.
- Verify the ingress gateway Deployment's container resource requests show the new values.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
# Access logging should be set in the mesh ConfigMap
kubectl -n istio-system get configmap istio -o jsonpath='{.data.mesh}' | grep accessLogFile
# Expected: accessLogFile: /dev/stdout

# Ingress gateway resource requests
kubectl -n istio-system get deployment istio-ingressgateway \
  -o jsonpath='{.spec.template.spec.containers[0].resources.requests}'
# Expected: {"cpu":"100m","memory":"128Mi"}
```

**Solution**:

```yaml
# /tmp/istio-overlay.yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    accessLogFile: /dev/stdout
  components:
    ingressGateways:
    - name: istio-ingressgateway
      enabled: true
      k8s:
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
```

```bash
kubectl apply -f /tmp/istio-overlay.yaml --dry-run=client   # preview (optional)
istioctl install -f /tmp/istio-overlay.yaml -y
kubectl -n istio-system rollout status deployment/istio-ingressgateway
```

**Common mistakes**:

- Including `profile: default` in the overlay; because `istioctl install` merges the overlay on
  top of the running install, `profile:` is not needed and can cause unintended component changes.
- Nesting the resource requests under `pilot` instead of the ingress gateway component; `pilot`
  refers to `istiod`, not the gateway.
- Forgetting to restart the ingress gateway after changing its resources; `istioctl install`
  performs a rolling update automatically, but verify with `rollout status`.
- Using `istioctl manifest generate -f overlay.yaml | kubectl apply -f -` instead of
  `istioctl install -f overlay.yaml`; `manifest generate` does not apply changes, it only renders
  them.

**Docs**: [Customizing the installation](https://istio.io/v1.31/docs/setup/additional-setup/customize-installation/) (search: "IstioOperator overlay")

</details>

### Task 2 (7 points)

**Context**: host `base`, cluster `ica`, namespace `istio-system`

**Time target**: 8 min

**Scenario**: Istio is running with revision `default`. The platform team wants to perform a **canary
upgrade** to validate a new istiod before migrating all workloads.

**Requirements**:

- Install a second `istiod` with revision label `1-31-upgrade` using `istioctl` with the `minimal`
  profile (to avoid creating duplicate gateway Pods).
- Create a revision tag named `stable` that points to the new `1-31-upgrade` revision.
- Migrate the `shop` namespace to the tag: remove the `istio-injection=enabled` label and
  add `istio.io/rev=stable`.
- Restart all Deployments in `shop` so pods receive the new proxy.
- Confirm the proxy version in `shop` has changed using `istioctl proxy-status`.

> **Prerequisite**: Istio with revision `default` must already be installed (the standard setup
> script installs it).

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
# Two istiod Pods should be running
kubectl get pods -n istio-system -l app=istiod

# Tag should appear
istioctl tag list

# Shop pods should reference the new revision in PROXY VERSION
istioctl proxy-status -n shop
```

**Solution**:

```bash
# Install new istiod (minimal = control-plane only, no duplicate gateways)
istioctl install --set profile=minimal --set revision=1-31-upgrade -y

# Create a revision tag 'stable' pointing to the new revision
istioctl tag set stable --revision 1-31-upgrade

# Migrate shop: remove old label, label the namespace with the tag
kubectl label namespace shop istio-injection-
kubectl label namespace shop istio.io/rev=stable

# Restart deployments so pods pick up the new sidecar
kubectl rollout restart deployment -n shop

# Wait for rollouts to finish
kubectl -n shop rollout status deployment/httpbin-v1
kubectl -n shop rollout status deployment/httpbin-v2
kubectl -n shop rollout status deployment/sleep

# Verify proxy versions
istioctl proxy-status -n shop
```

**Common mistakes**:

- Forgetting to remove `istio-injection=enabled` before adding `istio.io/rev`; both labels conflict
  and leave the namespace in an ambiguous state.
- Using `--set profile=default` for the new revision, which creates duplicate gateway Pods. Use
  `minimal` to install only istiod.
- Not restarting deployments; existing pods keep their old proxy version until restarted.
- Running `istioctl tag set` with the wrong `--revision` value; the tag must point at the new
  revision (`1-31-upgrade`). Check with `istioctl tag list` and
  `kubectl get pods -n istio-system -l app=istiod --show-labels`.

**Docs**: [Canary Upgrades](https://istio.io/v1.31/docs/setup/upgrade/canary/) (search: "canary upgrade revision tag")

</details>

### Task 3 (6 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 5 min

**Scenario**: The `shop` namespace is memory-constrained. To reduce sidecar memory usage, limit each
proxy's service-discovery scope to only the `shop` namespace and `istio-system` — it should not
accumulate endpoints from every other namespace in the cluster.

**Requirements**:

- Create a `Sidecar` resource named `shop-default` in the `shop` namespace (no `workloadSelector`, so
  it applies to all pods in the namespace).
- Configure it to restrict **egress** to only: all services in the current namespace (`./*`) and all
  services in `istio-system` (`istio-system/*`).
- Verify the sleep pod's cluster table no longer includes services from unrelated namespaces (e.g.,
  `kube-system`).

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
SLEEP_POD=$(kubectl get pod -n shop -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Before: may show services from many namespaces
istioctl proxy-config cluster "$SLEEP_POD" -n shop | wc -l

# After: count clusters from kube-system (should be 0)
istioctl proxy-config cluster "$SLEEP_POD" -n shop | grep kube-system | wc -l
```

**Solution**:

```yaml
# sidecar-shop.yaml
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: shop-default
  namespace: shop
spec:
  egress:
  - hosts:
    - "./*"
    - "istio-system/*"
```

```bash
kubectl apply -f sidecar-shop.yaml
# Wait a few seconds for config propagation
istioctl proxy-config cluster "$SLEEP_POD" -n shop | grep kube-system
```

**Common mistakes**:

- Using the wrong host format; the correct pattern is `<namespace>/*`. The special value `.` means
  the sidecar's own namespace, not a literal dot-namespace.
- Applying the Sidecar in `istio-system` instead of `shop`; a Sidecar with no `workloadSelector`
  applies to all pods in the namespace where the resource lives.
- Omitting `istio-system/*`, which breaks telemetry reporting because sidecar proxies can no longer
  reach the Istio control-plane endpoints.

**Docs**: [Sidecar resource](https://istio.io/v1.31/docs/reference/config/networking/sidecar/) (search: "Sidecar egress hosts")

</details>

---

## Section 2: Domain 2 — Traffic Management

### Task 4 (6 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 7 min

**Scenario**: The `shop` platform team wants to gradually migrate httpbin traffic to v2. QA testers
who send the header `x-version: v2` should always reach v2, while regular users receive an 80/20
split between v1 and v2.

**Requirements**:

- Create a `Gateway` (API version `gateway.networking.k8s.io/v1`, GatewayClass `istio`) named
  `shop-gateway` in the `shop` namespace, listening on HTTP port 80.
- Create an `HTTPRoute` named `httpbin-route` in the `shop` namespace attached to `shop-gateway`
  for hostname `shop.example.com` with two ordered rules:
  1. Requests with header `x-version: v2` (exact match) route 100% to service `httpbin-v2` on port 80.
  2. All other requests route 80% to `httpbin-v1` and 20% to `httpbin-v2` (both on port 80).
- Verify by using `kubectl port-forward` on the Gateway Pod.

> **Prerequisite**: Gateway API CRDs installed and `istio` GatewayClass present (see Setup).

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
# Istio provisions a Pod for each Gateway resource
GATEWAY_POD=$(kubectl get pod -n shop \
  -l gateway.networking.k8s.io/gateway-name=shop-gateway \
  -o jsonpath='{.items[0].metadata.name}')
kubectl port-forward -n shop "$GATEWAY_POD" 8080:80 &

# Without header: mix of v1 and v2 (run several times to see spread)
curl -s -H "Host: shop.example.com" http://localhost:8080/get | grep version

# With header: always routes to v2
curl -s -H "Host: shop.example.com" -H "x-version: v2" \
  http://localhost:8080/get | grep version
```

**Solution**:

```yaml
# shop-gateway-api.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: shop-gateway
  namespace: shop
spec:
  gatewayClassName: istio
  listeners:
  - name: http
    protocol: HTTP
    port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: httpbin-route
  namespace: shop
spec:
  parentRefs:
  - name: shop-gateway
    namespace: shop
  hostnames:
  - "shop.example.com"
  rules:
  - matches:
    - headers:
      - name: x-version
        value: v2
    backendRefs:
    - name: httpbin-v2
      port: 80
  - backendRefs:
    - name: httpbin-v1
      port: 80
      weight: 80
    - name: httpbin-v2
      port: 80
      weight: 20
```

```bash
kubectl apply -f shop-gateway-api.yaml
kubectl get gtw,httproute -n shop
```

**Common mistakes**:

- Using `apiVersion: networking.istio.io/v1` for the Gateway; Gateway API resources use
  `gateway.networking.k8s.io/v1` (a separate CRD group, unrelated to `networking.istio.io`).
- Forgetting `parentRefs` on the HTTPRoute; without it the route is not attached to any gateway.
- Placing the weighted catch-all rule **before** the header-match rule; HTTPRoute rules are evaluated
  in order and the first match wins — specific rules must come first.
- Confusing the `istio` GatewayClass (Gateway API) with the `selector: istio: ingressgateway`
  pattern used by the classic Istio `networking.istio.io/v1` Gateway resource.

**Docs**: [Gateway API](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/gateway-api/) (search: "Gateway API HTTPRoute")

</details>

### Task 5 (6 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 7 min

**Scenario**: The `httpbin` service in `shop` is unstable under high concurrency. Apply circuit
breaking to protect the upstream pods, then verify it triggers using `fortio`.

**Requirements**:

- Create a `DestinationRule` named `httpbin-cb` in the `shop` namespace for host `httpbin` with:
  - `connectionPool.http.http1MaxPendingRequests: 1`
  - `connectionPool.http.maxRequestsPerConnection: 1`
  - `outlierDetection.consecutive5xxErrors: 1`
  - `outlierDetection.interval: 1s`
  - `outlierDetection.baseEjectionTime: 3m`
  - `outlierDetection.maxEjectionPercent: 100`
- Run fortio with 2 concurrent connections and 20 total requests targeting `http://httpbin/get`.
- Check the `upstream_rq_pending_overflow` stat in the fortio pod's proxy to confirm the circuit
  breaker tripped.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
# Confirm DestinationRule is accepted
kubectl get destinationrule httpbin-cb -n shop -o yaml

FORTIO_POD=$(kubectl get pod -n shop -l app=fortio -o jsonpath='{.items[0].metadata.name}')

# Run load test (expect a mix of 200 and 503 responses)
kubectl exec -n shop "$FORTIO_POD" -- \
  fortio load -c 2 -qps 0 -n 20 -loglevel Warning http://httpbin/get

# Check circuit-breaker overflow counter via Envoy admin API
kubectl exec -n shop "$FORTIO_POD" -c istio-proxy -- \
  curl -s localhost:15000/stats | grep pending_overflow
```

**Solution**:

```yaml
# httpbin-circuit-breaker.yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin-cb
  namespace: shop
spec:
  host: httpbin
  trafficPolicy:
    connectionPool:
      http:
        http1MaxPendingRequests: 1
        maxRequestsPerConnection: 1
    outlierDetection:
      consecutive5xxErrors: 1
      interval: 1s
      baseEjectionTime: 3m
      maxEjectionPercent: 100
```

```bash
kubectl apply -f httpbin-circuit-breaker.yaml

FORTIO_POD=$(kubectl get pod -n shop -l app=fortio -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n shop "$FORTIO_POD" -- \
  fortio load -c 2 -qps 0 -n 20 -loglevel Warning http://httpbin/get
```

The output will show a mix of `Code 200` and `Code 503` entries. The
`upstream_rq_pending_overflow` counter confirms requests were shed by the circuit breaker.

**Common mistakes**:

- Setting `http1MaxPendingRequests: 1` but omitting `maxRequestsPerConnection: 1`; without the
  per-connection limit, long-lived connections can bypass the pending request cap.
- Using `consecutiveGatewayErrors` instead of `consecutive5xxErrors`; the former counts only
  gateway-class errors (502, 503, 504) while the latter counts all 5xx responses.
- Applying the DestinationRule to the versioned `httpbin-v1` service instead of the shared
  `httpbin` service; the fortio test targets `httpbin`, not the versioned service.

**Docs**: [Circuit Breaking](https://istio.io/v1.31/docs/tasks/traffic-management/circuit-breaking/) (search: "circuit breaking outlierDetection")

</details>

### Task 6 (6 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 6 min

**Scenario**: Before releasing a new version of httpbin, the team wants to simulate degraded
performance using Istio fault injection to test client resilience.

**Requirements**:

- Create a `VirtualService` named `httpbin-fault` in the `shop` namespace for host `httpbin` that
  applies to **all HTTP traffic** and:
  - Injects a **2-second fixed delay** for **50%** of requests.
  - Injects a **503 HTTP abort** for **10%** of requests.
  - Configures **3 retry attempts** with `retryOn: 5xx` and `perTryTimeout: 1s`.
- Verify the delay by timing `curl` requests from the sleep pod.
- Observe that some requests return 503 and some experience a 2-second delay.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
SLEEP_POD=$(kubectl get pod -n shop -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Run 10 requests and report HTTP code plus total time
for i in $(seq 1 10); do
  kubectl exec -n shop "$SLEEP_POD" -- \
    curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" http://httpbin/get
done
```

Expect some lines showing `200 2.xxxs` (delay) and some showing `503 0.xxxs` (abort).

**Solution**:

```yaml
# httpbin-fault.yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin-fault
  namespace: shop
spec:
  hosts:
  - httpbin
  http:
  - fault:
      delay:
        percentage:
          value: 50
        fixedDelay: 2s
      abort:
        percentage:
          value: 10
        httpStatus: 503
    retries:
      attempts: 3
      retryOn: 5xx
      perTryTimeout: 1s
    route:
    - destination:
        host: httpbin
```

```bash
kubectl apply -f httpbin-fault.yaml
```

> **Important**: The fault filter runs before the router, so fault-injected aborts are answered
> locally and **are not retried** — the proxy never sees them as upstream failures. Clients
> will still observe roughly 10% 503 responses despite the retry rule. The 2-second delay is
> *not* a 5xx error and is therefore not retried either. To have retries meaningfully reduce
> 5xx responses, place the fault on the callee's VirtualService and the retry rule on the
> caller's route.

**Common mistakes**:

- Using `percent` (integer, deprecated) instead of `percentage.value` (float under a
  `percentage` object); prefer the `percentage.value` form.
- Placing `fault` and `retries` in separate HTTP route entries; both must live in the **same** route
  for them to interact as intended.
- Expecting retries to eliminate all 503s; the fault is injected on the **upstream** side, so each
  retry attempt can still hit the 10% abort rate.

**Docs**: [Fault Injection](https://istio.io/v1.31/docs/tasks/traffic-management/fault-injection/) (search: "fault injection delay abort")

</details>

### Task 7 (7 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 8 min

**Scenario**: The `sleep` pod in `shop` must reach `httpbin.org` (an external HTTPS service). The
team requires **TLS origination**: the application sends plain HTTP to port 80 and the sidecar
transparently upgrades the connection to HTTPS on port 443.

**Requirements**:

- Create a `ServiceEntry` named `httpbin-external` in the `shop` namespace for host `httpbin.org` with:
  - Port 80, protocol `HTTP`, name `http-port`
  - Port 443, protocol `HTTPS`, name `https-port`
  - `resolution: DNS`, `location: MESH_EXTERNAL`
- Create a `VirtualService` named `httpbin-external` in `shop` that rewrites port-80 traffic to
  port 443 on `httpbin.org`.
- Create a `DestinationRule` named `httpbin-external` in `shop` that enables `tls.mode: SIMPLE` on
  port 443 for host `httpbin.org`.
- Verify the cluster entry appears in the sleep pod's proxy config.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
SLEEP_POD=$(kubectl get pod -n shop -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Confirm Envoy has a cluster entry for httpbin.org
istioctl proxy-config cluster "$SLEEP_POD" -n shop | grep httpbin.org

# Test actual connectivity (requires internet access from the kind node)
kubectl exec -n shop "$SLEEP_POD" -- \
  curl -s -o /dev/null -w "%{http_code}" http://httpbin.org/get
```

**Solution**:

```yaml
# httpbin-external-tls.yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: httpbin-external
  namespace: shop
spec:
  hosts:
  - httpbin.org
  ports:
  - number: 80
    name: http-port
    protocol: HTTP
  - number: 443
    name: https-port
    protocol: HTTPS
  resolution: DNS
  location: MESH_EXTERNAL
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin-external
  namespace: shop
spec:
  hosts:
  - httpbin.org
  http:
  - match:
    - port: 80
    route:
    - destination:
        host: httpbin.org
        port:
          number: 443
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin-external
  namespace: shop
spec:
  host: httpbin.org
  trafficPolicy:
    portLevelSettings:
    - port:
        number: 443
      tls:
        mode: SIMPLE
```

```bash
kubectl apply -f httpbin-external-tls.yaml
```

**Common mistakes**:

- Omitting `location: MESH_EXTERNAL`; without it the ServiceEntry is treated as internal mesh
  traffic and may not be resolved correctly.
- Placing `tls.mode: SIMPLE` at the top-level `trafficPolicy` instead of inside
  `portLevelSettings` for port 443; without scoping it, TLS origination is applied to port 80 as
  well, which corrupts the HTTP connection.
- Forgetting the VirtualService; without the port rewrite, the application's plain HTTP request
  goes to port 80 on the external host instead of port 443.
- Setting `protocol: HTTPS` on port 80 in the ServiceEntry; keep port 80 as `HTTP` so the sidecar
  can intercept plain HTTP before upgrading.

**Docs**: [Egress TLS Origination](https://istio.io/v1.31/docs/tasks/traffic-management/egress/egress-tls-origination/) (search: "TLS origination ServiceEntry")

</details>

### Task 8 (5 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 5 min

**Scenario**: The `shop` team wants a canary traffic shift using Istio sidecar-based routing (not
Gateway API): send **80%** of requests to httpbin v1 and **20%** to httpbin v2.

**Requirements**:

- Create a `DestinationRule` named `httpbin-subsets` in the `shop` namespace for host `httpbin`
  that defines two subsets: `v1` (label `version: v1`) and `v2` (label `version: v2`).
- Create a `VirtualService` named `httpbin-weight` in the `shop` namespace for host `httpbin`
  that routes 80% to subset `v1` and 20% to subset `v2`.
- Verify by sending 20 requests from the sleep pod and checking which pods receive traffic via
  their access logs.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
SLEEP_POD=$(kubectl get pod -n shop -l app=sleep -o jsonpath='{.items[0].metadata.name}')

for i in $(seq 1 20); do
  kubectl exec -n shop "$SLEEP_POD" -- \
    curl -s -o /dev/null -w "%{http_code}\n" http://httpbin/get
done

# Check access log counts on each deployment's pods
kubectl logs -n shop -l version=v1 -c httpbin --tail=5
kubectl logs -n shop -l version=v2 -c httpbin --tail=5
```

**Solution**:

```yaml
# httpbin-traffic-split.yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin-subsets
  namespace: shop
spec:
  host: httpbin
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin-weight
  namespace: shop
spec:
  hosts:
  - httpbin
  http:
  - route:
    - destination:
        host: httpbin
        subset: v1
      weight: 80
    - destination:
        host: httpbin
        subset: v2
      weight: 20
```

```bash
kubectl apply -f httpbin-traffic-split.yaml
```

**Common mistakes**:

- Weights not summing to 100; Istio requires the weights to total exactly 100 when multiple
  weighted destinations are present.
- Creating the VirtualService before the DestinationRule; `istioctl analyze` will warn that the
  referenced subsets are undefined.
- Using the full FQDN in one resource but the short name in the other (e.g., `httpbin.shop.svc.cluster.local`
  vs `httpbin`); both resources must reference the same host name string.

**Docs**: [Traffic Shifting](https://istio.io/v1.31/docs/tasks/traffic-management/traffic-shifting/) (search: "VirtualService weight traffic shifting")

</details>

### Task 9 (5 points)

**Context**: host `base`, cluster `ica`, namespace `istio-system`

**Time target**: 6 min

**Scenario**: The shop platform team wants external HTTPS traffic to terminate at the Istio ingress
gateway using a self-signed certificate.

**Requirements**:

- Generate a self-signed TLS certificate and key for `shop.example.com`.
- Create a Kubernetes `Secret` of type `tls` named `shop-tls-cert` in the `istio-system` namespace.
- Create an Istio `Gateway` named `shop-tls-gateway` in the `istio-system` namespace that:
  - Selects the ingress gateway pod with label `istio: ingressgateway`
  - Listens on port 443, protocol `HTTPS`, TLS mode `SIMPLE`, `credentialName: shop-tls-cert`
  - Hosts `shop.example.com`
- Create a `VirtualService` named `shop-tls-vs` in the `shop` namespace routing traffic from the
  gateway to the `httpbin` service on port 80.
- Verify with `curl -k` through a port-forward on port 443.

> **Prerequisite**: This task uses the classic `istio-ingressgateway` Deployment in `istio-system`
> with pod label `istio: ingressgateway`. The Setup installs Istio with `--set profile=default`,
> which includes this gateway. Confirm it is running before starting:
>
> ```bash
> kubectl get deploy istio-ingressgateway -n istio-system
> ```
>
> Also note: when Gateway API CRDs are installed (Task 4 Setup), the short command
> `kubectl get gateway` resolves to `gateways.gateway.networking.k8s.io` (Gateway API), not
> Istio's `gateways.networking.istio.io`. Use the full resource name for Istio gateways.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
kubectl get gateways.networking.istio.io shop-tls-gateway -n istio-system
kubectl get secret shop-tls-cert -n istio-system

# Port-forward and test (-k skips certificate verification for self-signed cert)
kubectl -n istio-system port-forward service/istio-ingressgateway 8443:443 &
curl -k --connect-to shop.example.com:443:127.0.0.1:8443 \
  https://shop.example.com/get
```

**Solution**:

```bash
# Generate a self-signed certificate
openssl req -x509 -newkey rsa:4096 \
  -keyout /tmp/shop.key -out /tmp/shop.crt \
  -days 365 -nodes \
  -subj "/CN=shop.example.com" \
  -addext "subjectAltName=DNS:shop.example.com"

# Create TLS secret in istio-system (credential must live with the gateway pod)
kubectl create secret tls shop-tls-cert \
  -n istio-system \
  --key /tmp/shop.key \
  --cert /tmp/shop.crt
```

```yaml
# shop-tls-gateway.yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: shop-tls-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 443
      name: https
      protocol: HTTPS
    tls:
      mode: SIMPLE
      credentialName: shop-tls-cert
    hosts:
    - "shop.example.com"
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: shop-tls-vs
  namespace: shop
spec:
  hosts:
  - "shop.example.com"
  gateways:
  - istio-system/shop-tls-gateway
  http:
  - route:
    - destination:
        host: httpbin
        port:
          number: 80
```

```bash
kubectl apply -f shop-tls-gateway.yaml
```

**Common mistakes**:

- Creating the secret in the `shop` namespace; the Istio ingress gateway reads credentials from
  its **own** namespace (`istio-system`), not from where the VirtualService lives.
- Using `mode: PASSTHROUGH`; that mode does not decrypt TLS — the backend service would need to
  handle TLS itself.
- Forgetting to list the gateway in the VirtualService `gateways` field; without it the VS
  applies only to mesh-internal traffic, not to ingress.

**Docs**: [Secure Gateways](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/secure-ingress/) (search: "secure ingress TLS credentialName")

</details>

---

## Section 3: Domain 3 — Securing Workloads

### Task 10 (7 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 7 min

**Scenario**: The `httpbin` service in `shop` must accept only requests accompanied by a valid JWT
from issuer `testing@secure.istio.io`. Requests without a JWT must be rejected. Among requests with
a valid JWT, only those carrying claim `group=shop-team` may proceed. This task demonstrates
**DENY-before-ALLOW** policy evaluation order.

**Requirements**:

- Create a `RequestAuthentication` named `httpbin-jwt` in the `shop` namespace for workloads with
  label `app: httpbin`:
  - `issuer: "testing@secure.istio.io"`
  - `jwks:` set to the inline JWKS JSON (see solution below — use the inline `jwks` field, not
    `jwksUri`, so no network access to `raw.githubusercontent.com` is needed)
- Create a DENY `AuthorizationPolicy` named `deny-no-jwt` in `shop` for `app: httpbin` that denies
  requests where `notRequestPrincipals: ["*"]` (no valid JWT present).
- Create an ALLOW `AuthorizationPolicy` named `allow-shop-team` in `shop` for `app: httpbin` that
  allows requests when JWT claim `group` equals `shop-team`.
- Verify that requests without a JWT receive 403, and that the policies appear in `istioctl`
  output.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
SLEEP_POD=$(kubectl get pod -n shop -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Without JWT: DENY rule matches → 403
kubectl exec -n shop "$SLEEP_POD" -- \
  curl -s -o /dev/null -w "%{http_code}" http://httpbin/get
# Expected: 403

# Check applied policies
kubectl get requestauthentication,authorizationpolicy -n shop

# Inspect RBAC config pushed to the httpbin proxy (server-side enforcement)
HTTPBIN_POD=$(kubectl get pod -n shop -l app=httpbin -o jsonpath='{.items[0].metadata.name}')
istioctl proxy-config listener "$HTTPBIN_POD" -n shop --port 8080 -o json | \
  python3 -c "import sys,json; d=json.load(sys.stdin); print('rbac' if any('rbac' in str(x) for x in d) else 'no rbac')"
```

**Solution**:

```yaml
# httpbin-jwt-policies.yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: httpbin-jwt
  namespace: shop
spec:
  selector:
    matchLabels:
      app: httpbin
  jwtRules:
  - issuer: "testing@secure.istio.io"
    jwks: '{"keys":[{"e":"AQAB","kid":"DHFbpoIUqrY8t2zpA2qXfCmr5VO5ZEr4RzHU_-envvQ","kty":"RSA","n":"xAE7eB6qugXyCAG3yhh7pkDkT65pHymX-P7KfIupjf59vsdo91bSP9C8H07pSAGQO1MV_xFj9VswgsCg4R6otmg5PV2He95lZdHtOcU5DXIg_pbhLdKXbi66GlVeK6ABZOUW3WYtnNHD-91gVuoeJT_DwtGGcp4ignkgXfkiEm4sw-4sfb4qdt5oLbyVpmW6x9cfa7vs2WTfURiCrBoUqgBo_-4WTiULmmHSGZHOjzwa8WtrtOQGsAFjIbno85jp6MnGGGZPYZbDAa_b3y5u-YpW7ypZrvD8BgtKVjgtQgZhLAGezMt0ua3DRrWnKqTZ0BJ_EyxOGuHJrLsn00fnMQ"}]}'
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-no-jwt
  namespace: shop
spec:
  selector:
    matchLabels:
      app: httpbin
  action: DENY
  rules:
  - from:
    - source:
        notRequestPrincipals:
        - "*"
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-shop-team
  namespace: shop
spec:
  selector:
    matchLabels:
      app: httpbin
  action: ALLOW
  rules:
  - when:
    - key: request.auth.claims[group]
      values:
      - shop-team
```

```bash
kubectl apply -f httpbin-jwt-policies.yaml
```

Evaluation order: DENY is checked first. A request with no JWT matches the DENY rule (no request
principal) and is blocked with 403. A request with a valid JWT but without `group=shop-team` passes
the DENY check but fails the ALLOW check — because an ALLOW policy exists, only matching requests
are allowed. A request with a valid JWT and `group=shop-team` passes both checks.

**Common mistakes**:

- Confusing `requestPrincipals` and `principals`; `requestPrincipals` are JWT-derived
  (`<iss>/<sub>`), while `principals` are mTLS SPIFFE identities from the client certificate.
- Using `notPrincipals` instead of `notRequestPrincipals` for the DENY rule; this checks the mTLS
  identity, not the JWT.
- Forgetting that ALLOW policies are **restrictive**: once any ALLOW policy targets a workload,
  only matching requests are permitted — a valid JWT without the required claim is still rejected.
- Writing `request.auth.claims.group` (dot notation); the correct syntax is
  `request.auth.claims[group]` (bracket notation).

**Docs**: [JWT Authentication](https://istio.io/v1.31/docs/tasks/security/authorization/authz-jwt/) (search: "JWT RequestAuthentication AuthorizationPolicy")

</details>

### Task 11 (6 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 6 min

**Scenario**: The `shop` namespace must enforce **strict mutual TLS** for all pod-to-pod
communication. Additionally, the `httpbin` service must accept requests only from the `sleep`
service account within `shop`.

**Requirements**:

- Create a `PeerAuthentication` named `shop-strict-mtls` in the `shop` namespace (no workload
  selector, so it applies to all pods in the namespace) with `mtls.mode: STRICT`.
- Create an `AuthorizationPolicy` named `allow-sleep-only` in the `shop` namespace for workloads
  labeled `app: httpbin` with action `ALLOW`, permitting only source principal
  `cluster.local/ns/shop/sa/sleep`.
- Verify that the sleep pod can reach httpbin (200) while fortio cannot (403).

> **Prerequisite**: Remove JWT policies created in Task 10 before applying this task. The
> `deny-no-jwt` DENY policy blocks all requests without a JWT, including those from the sleep
> service account, which would make the expected 200 result impossible:
>
> ```bash
> kubectl delete requestauthentication httpbin-jwt -n shop --ignore-not-found
> kubectl delete authorizationpolicy deny-no-jwt allow-shop-team -n shop --ignore-not-found
> ```

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
SLEEP_POD=$(kubectl get pod -n shop -l app=sleep -o jsonpath='{.items[0].metadata.name}')
FORTIO_POD=$(kubectl get pod -n shop -l app=fortio -o jsonpath='{.items[0].metadata.name}')

# From sleep (allowed) — expect 200
kubectl exec -n shop "$SLEEP_POD" -- \
  curl -s -o /dev/null -w "%{http_code}" http://httpbin/get

# From fortio (blocked) — expect 403
kubectl exec -n shop "$FORTIO_POD" -- \
  fortio load -c 1 -n 1 -qps 1 http://httpbin/get

# Confirm STRICT mode is active
kubectl get peerauthentication shop-strict-mtls -n shop -o yaml
```

**Solution**:

```yaml
# shop-mtls-and-authz.yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: shop-strict-mtls
  namespace: shop
spec:
  mtls:
    mode: STRICT
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-sleep-only
  namespace: shop
spec:
  selector:
    matchLabels:
      app: httpbin
  action: ALLOW
  rules:
  - from:
    - source:
        principals:
        - "cluster.local/ns/shop/sa/sleep"
```

```bash
kubectl apply -f shop-mtls-and-authz.yaml
```

**Common mistakes**:

- Using `namespaces: ["shop"]` instead of `principals`; `namespaces` restricts by namespace but
  allows any service account within that namespace.
- Specifying the trust domain incorrectly; the default Istio trust domain is `cluster.local`, so
  the full principal path is `cluster.local/ns/<namespace>/sa/<serviceaccount>`.
- Setting `mtls.mode: STRICT` in `istio-system` without a workload selector; that creates a
  mesh-wide policy, potentially breaking workloads that have no sidecar in other namespaces.
- Forgetting that STRICT mode will break any pod in `shop` that does not have an injected sidecar.

**Docs**: [Mutual TLS](https://istio.io/v1.31/docs/tasks/security/authentication/mtls-migration/) (search: "PeerAuthentication STRICT mTLS")

</details>

### Task 12 (6 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 6 min

**Scenario**: The `httpbin` application code should receive the authenticated user's identity as
HTTP headers without having to parse the JWT itself. Configure the proxy to forward specific JWT
claims as request headers.

**Requirements**:

- Create a `RequestAuthentication` named `httpbin-jwt-claims` in the `shop` namespace for
  workloads labeled `app: httpbin` with:
  - `issuer: "testing@secure.istio.io"`
  - `jwks:` set to the inline JWKS JSON (see solution — same public key as Task 10)
  - `outputClaimToHeaders` mapping:
    - Claim `sub` → header `x-jwt-sub`
    - Claim `email` → header `x-jwt-email`
- Verify that after sending a valid JWT, the header `x-jwt-sub` appears in the
  echoed request headers returned by httpbin's `/headers` endpoint.

> **Note**: The Istio release-1.31 demo JWT contains a `sub` claim (`testing@secure.istio.io`)
> but no `email` claim. Only `x-jwt-sub` will appear when using the demo token.
> `x-jwt-email` is included to show the mapping syntax. Use `TOKEN=$(cat /tmp/demo.jwt)`
> (created in Setup) for verification.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
SLEEP_POD=$(kubectl get pod -n shop -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Use the demo JWT created during Setup (no internet access required from inside the cluster)
TOKEN=$(cat /tmp/demo.jwt)

# Request /headers and confirm claim headers are forwarded
kubectl exec -n shop "$SLEEP_POD" -- \
  curl -s -H "Authorization: Bearer $TOKEN" http://httpbin/headers | grep -i "x-jwt"
```

**Solution**:

```yaml
# httpbin-jwt-claims.yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: httpbin-jwt-claims
  namespace: shop
spec:
  selector:
    matchLabels:
      app: httpbin
  jwtRules:
  - issuer: "testing@secure.istio.io"
    jwks: '{"keys":[{"e":"AQAB","kid":"DHFbpoIUqrY8t2zpA2qXfCmr5VO5ZEr4RzHU_-envvQ","kty":"RSA","n":"xAE7eB6qugXyCAG3yhh7pkDkT65pHymX-P7KfIupjf59vsdo91bSP9C8H07pSAGQO1MV_xFj9VswgsCg4R6otmg5PV2He95lZdHtOcU5DXIg_pbhLdKXbi66GlVeK6ABZOUW3WYtnNHD-91gVuoeJT_DwtGGcp4ignkgXfkiEm4sw-4sfb4qdt5oLbyVpmW6x9cfa7vs2WTfURiCrBoUqgBo_-4WTiULmmHSGZHOjzwa8WtrtOQGsAFjIbno85jp6MnGGGZPYZbDAa_b3y5u-YpW7ypZrvD8BgtKVjgtQgZhLAGezMt0ua3DRrWnKqTZ0BJ_EyxOGuHJrLsn00fnMQ"}]}'
    outputClaimToHeaders:
    - header: x-jwt-sub
      claim: sub
    - header: x-jwt-email
      claim: email
```

```bash
kubectl apply -f httpbin-jwt-claims.yaml
```

**Common mistakes**:

- Confusing `outputClaimToHeaders` and `outputPayloadToHeader`; the former maps individual claims
  to individual headers, while the latter encodes the entire payload as base64 JSON in a single
  header.
- Specifying a claim that the test JWT does not contain (e.g., `email` may not be present in the
  demo token); only `x-jwt-sub` will appear when using the Istio demo token.
- The claim header is added only when the JWT is valid; if a DENY policy blocks unauthenticated
  requests, the header will not appear on unauthenticated test calls.

**Docs**: [JWT Claim Headers](https://istio.io/v1.31/docs/reference/config/security/request_authentication/#JWTRule) (search: "outputClaimToHeaders JWT")

</details>

### Task 13 (6 points)

**Context**: host `base`, cluster `ica`, namespace `istio-system`

**Time target**: 8 min

**Scenario**: External clients must authenticate to the Istio ingress gateway using a **client
TLS certificate** (mutual TLS at the edge). The gateway must only admit clients presenting a
certificate signed by the shop's internal CA.

**Requirements**:

- Generate a CA certificate, a server certificate (CN `shop.example.com`), and a client
  certificate, all signed by the same CA.
- Create a Kubernetes `Secret` of type `generic` named `shop-mtls-certs` in `istio-system`
  with keys `tls.key`, `tls.crt`, and `ca.crt`.
- Create an Istio `Gateway` named `shop-mtls-gateway` in `istio-system` with TLS mode `MUTUAL`,
  `credentialName: shop-mtls-certs`, port 443, protocol `HTTPS`, host `shop.example.com`.
- Create a `VirtualService` named `shop-mtls-vs` in `shop` routing traffic through the gateway
  to `httpbin` on port 80.
- Verify that a request without a client certificate is rejected and a request with the client
  certificate returns 200.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
# Port-forward the gateway HTTPS port
kubectl -n istio-system port-forward service/istio-ingressgateway 8443:443 &

# Without client cert: SSL handshake error (curl exit 56 or 35)
curl -k --connect-to shop.example.com:443:127.0.0.1:8443 \
  https://shop.example.com/get

# With client cert: 200 JSON response
curl -k --connect-to shop.example.com:443:127.0.0.1:8443 \
  --cert /tmp/client.crt --key /tmp/client.key \
  https://shop.example.com/get
```

**Solution**:

```bash
# Generate CA
openssl req -x509 -newkey rsa:4096 -keyout /tmp/ca.key -out /tmp/ca.crt \
  -days 365 -nodes -subj "/CN=shop-ca"

# Generate server cert signed by CA
openssl req -newkey rsa:4096 -keyout /tmp/server.key -out /tmp/server.csr \
  -nodes -subj "/CN=shop.example.com"
openssl x509 -req -days 365 -CA /tmp/ca.crt -CAkey /tmp/ca.key \
  -CAcreateserial -in /tmp/server.csr -out /tmp/server.crt

# Generate client cert signed by same CA
openssl req -newkey rsa:4096 -keyout /tmp/client.key -out /tmp/client.csr \
  -nodes -subj "/CN=shop-client"
openssl x509 -req -days 365 -CA /tmp/ca.crt -CAkey /tmp/ca.key \
  -CAcreateserial -in /tmp/client.csr -out /tmp/client.crt

# Create secret (generic type required; tls type only holds tls.crt + tls.key, no ca.crt)
kubectl create secret generic shop-mtls-certs -n istio-system \
  --from-file=tls.key=/tmp/server.key \
  --from-file=tls.crt=/tmp/server.crt \
  --from-file=ca.crt=/tmp/ca.crt
```

```yaml
# shop-mtls-gateway.yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: shop-mtls-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 443
      name: https-mutual
      protocol: HTTPS
    tls:
      mode: MUTUAL
      credentialName: shop-mtls-certs
    hosts:
    - "shop.example.com"
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: shop-mtls-vs
  namespace: shop
spec:
  hosts:
  - "shop.example.com"
  gateways:
  - istio-system/shop-mtls-gateway
  http:
  - route:
    - destination:
        host: httpbin
        port:
          number: 80
```

```bash
kubectl apply -f shop-mtls-gateway.yaml
```

**Common mistakes**:

- Using `kubectl create secret tls` for a MUTUAL gateway; the `tls` Secret type does not have a
  `ca.crt` field. Use `create secret generic` with explicit `--from-file` keys.
- Using `mode: SIMPLE` instead of `MUTUAL`; SIMPLE terminates TLS but does not verify the client
  certificate.
- Creating the secret in the `shop` namespace; Istio reads gateway credentials from the namespace
  where the gateway pod runs (`istio-system`).
- Signing the client certificate with a different CA than the one stored in `ca.crt`; the gateway
  rejects clients signed by an untrusted CA.

**Docs**: [Mutual TLS Ingress](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/secure-ingress/#configure-a-mutual-tls-ingress-gateway) (search: "mutual TLS ingress gateway MUTUAL")

</details>

---

## Section 4: Domain 4 — Troubleshooting

### Task 14 (7 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 7 min

**Scenario**: A team member applied ingress configuration for the `shop` namespace but traffic is
not reaching `httpbin`. Apply the broken manifests below, then identify and fix **all** issues
using `istioctl analyze` and `kubectl`.

Apply the broken configuration:

```bash
kubectl apply -n shop -f - <<'MANIFEST'
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: broken-gateway
  namespace: shop
spec:
  selector:
    app: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "shop.example.com"
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: broken-vs
  namespace: shop
spec:
  hosts:
  - "shop.example.com"
  gateways:
  - shop/broken-gateway
  http:
  - route:
    - destination:
        host: httpbin.shoop.svc.cluster.local
        port:
          number: 80
MANIFEST
```

**Requirements**:

- Run `istioctl analyze -n shop` and identify all warnings and errors reported for `broken-gateway`
  and `broken-vs`.
- Fix `broken-gateway`: the selector must match the actual Istio ingress gateway pod label
  (`istio: ingressgateway`, not `app: ingressgateway`).
- Fix `broken-vs`: the destination host contains a typo (`shoop` instead of `shop`).
- Confirm `istioctl analyze -n shop` reports no errors related to these resources after both fixes.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
# Before fix: errors should be visible
istioctl analyze -n shop

# Check actual ingress gateway pod labels
kubectl get pod -n istio-system -l istio=ingressgateway --show-labels

# After fix: no errors
istioctl analyze -n shop
```

Example `istioctl analyze` output before fix:

```text
Error [IST0101] (Gateway shop/broken-gateway) Referenced selector not found: "app=ingressgateway"
Error [IST0101] (VirtualService shop/broken-vs) Referenced host not found: "httpbin.shoop.svc.cluster.local"
```

> **Note**: When Gateway API CRDs are installed alongside Istio CRDs, `kubectl get/edit/patch gateway`
> resolves to `gateways.gateway.networking.k8s.io` (Gateway API) instead of Istio's
> `gateways.networking.istio.io`. Use the full resource name for Istio gateways.

**Solution**:

```bash
# Fix 1: Correct the Gateway selector (use full resource name when Gateway API CRDs are installed)
kubectl edit gateways.networking.istio.io broken-gateway -n shop
# Change: app: ingressgateway → istio: ingressgateway

# Fix 2: Correct the VirtualService destination host
kubectl edit virtualservice broken-vs -n shop
# Change: httpbin.shoop.svc.cluster.local → httpbin.shop.svc.cluster.local

# Or use patch commands
kubectl patch gateways.networking.istio.io broken-gateway -n shop --type=json \
  -p '[{"op":"replace","path":"/spec/selector","value":{"istio":"ingressgateway"}}]'

kubectl patch virtualservice broken-vs -n shop --type=json \
  -p '[{"op":"replace","path":"/spec/http/0/route/0/destination/host",
       "value":"httpbin.shop.svc.cluster.local"}]'
```

**Common mistakes**:

- Fixing only one of the two issues; `istioctl analyze` flags both and both must be corrected.
- Using `app: istio-ingressgateway` (the app label) instead of `istio: ingressgateway`; always
  verify the actual pod labels with `kubectl get pod -n istio-system --show-labels`.
- Assuming `istioctl analyze` catches all issues; some problems (like weight mismatches) are only
  visible at runtime.

**Docs**: [istioctl analyze](https://istio.io/v1.31/docs/reference/commands/istioctl/#istioctl-analyze) (search: "istioctl analyze Gateway selector")

</details>

### Task 15 (7 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 7 min

**Scenario**: A new VirtualService was deployed for `httpbin` in `shop` and all traffic is now
returning 503. Apply the broken manifests, diagnose the root cause using `istioctl proxy-config`,
and fix the issue.

Apply the broken configuration:

> **Prerequisite**: Remove the `httpbin-weight` VirtualService created in Task 8. If it exists,
> Istio merges it with `httpbin-broken` and the 503 scenario does not reproduce — the existing
> VS takes precedence and traffic continues to reach v1/v2:
>
> ```bash
> kubectl delete virtualservice httpbin-weight -n shop --ignore-not-found
> kubectl delete destinationrule httpbin-subsets -n shop --ignore-not-found
> ```

```bash
kubectl apply -n shop -f - <<'MANIFEST'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin-with-subsets
  namespace: shop
spec:
  host: httpbin
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin-broken
  namespace: shop
spec:
  hosts:
  - httpbin
  http:
  - route:
    - destination:
        host: httpbin
        subset: v3
      weight: 100
MANIFEST
```

**Requirements**:

- Send a request from the `sleep` pod to `http://httpbin/get` and confirm you receive 503.
- Use `istioctl proxy-config cluster` on the sleep pod to list available `httpbin` clusters and
  identify that subset `v3` does not exist.
- Fix the VirtualService to route 100% of traffic to subset `v1`.
- Verify requests return 200 after the fix.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
SLEEP_POD=$(kubectl get pod -n shop -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Step 1: Confirm 503
kubectl exec -n shop "$SLEEP_POD" -- \
  curl -s -o /dev/null -w "%{http_code}" http://httpbin/get
# Expected: 503

# Step 2: Inspect available httpbin clusters in Envoy
istioctl proxy-config cluster "$SLEEP_POD" -n shop | grep httpbin
# Shows: httpbin|80|v1|... and httpbin|80|v2|... but NOT httpbin|80|v3|...

# Step 3: After fix, confirm 200
kubectl exec -n shop "$SLEEP_POD" -- \
  curl -s -o /dev/null -w "%{http_code}" http://httpbin/get
```

**Solution**:

```bash
# Check the DestinationRule to see which subsets exist
kubectl get destinationrule httpbin-with-subsets -n shop -o yaml

# Fix: change the VirtualService subset from v3 to v1
kubectl patch virtualservice httpbin-broken -n shop --type=json \
  -p '[{"op":"replace","path":"/spec/http/0/route/0/destination/subset","value":"v1"}]'

# Or edit directly
kubectl edit virtualservice httpbin-broken -n shop
# Change: subset: v3 → subset: v1
```

When a VirtualService route references a subset that has no matching cluster in Envoy, Envoy
returns 503 `no healthy upstream`. The `proxy-config cluster` output shows available clusters
(`v1`, `v2`) but not the requested `v3`.

**Common mistakes**:

- Trying to fix by adding `v3` to the DestinationRule instead of fixing the VirtualService; adding
  a subset with a non-existent label still results in zero endpoints and 503s.
- Checking `istioctl proxy-config route` instead of `cluster`; the route table correctly shows
  the `v3` route instruction, but only the cluster table reveals that no `v3` cluster exists.
- Not running `istioctl analyze` first; it would have reported the undefined subset reference
  immediately.

**Docs**: [Troubleshooting](https://istio.io/v1.31/docs/ops/diagnostic-tools/proxy-cmd/) (search: "proxy-config cluster subset 503")

</details>

### Task 16 (6 points)

**Context**: host `base`, cluster `ica`, namespace `shop`

**Time target**: 7 min

**Scenario**: A `PeerAuthentication` with `STRICT` mode was applied in `shop`. A new workload
`nginx-nosidecar` was then deployed and is now unreachable **from** sidecar-bearing pods when a
mesh-wide `DestinationRule` forces `ISTIO_MUTUAL` for all in-mesh hosts. Identify the root cause
and fix the connectivity issue.

> **Istio 1.31 auto-mTLS note**: Without a `DestinationRule` forcing `ISTIO_MUTUAL`, Istio 1.31's
> auto-mTLS detects that `nginx-nosidecar` has no sidecar and falls back to plaintext — the STRICT
> `PeerAuthentication` has no effect on a pod that lacks a sidecar to enforce it. The scenario
> requires an explicit `DestinationRule` with `tls.mode: ISTIO_MUTUAL` for nginx-nosidecar's
> service so that the calling sidecar is forced to attempt mTLS (which then fails because the
> destination cannot handle it).

Apply the broken configuration:

```bash
# Ensure PeerAuthentication STRICT is applied
kubectl apply -n shop -f - <<'MANIFEST'
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: shop-strict
  namespace: shop
spec:
  mtls:
    mode: STRICT
MANIFEST

# Deploy a workload with sidecar injection explicitly disabled
kubectl apply -n shop -f - <<'MANIFEST'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-nosidecar
  namespace: shop
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-nosidecar
  template:
    metadata:
      labels:
        app: nginx-nosidecar
      annotations:
        sidecar.istio.io/inject: "false"
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-nosidecar
  namespace: shop
spec:
  ports:
  - port: 80
    targetPort: 80
    name: http
  selector:
    app: nginx-nosidecar
MANIFEST

# Force ISTIO_MUTUAL for nginx-nosidecar so the calling sidecar always attempts mTLS
# (without this, Istio 1.31 auto-mTLS falls back to plaintext for sidecar-less destinations)
kubectl apply -n shop -f - <<'MANIFEST'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: nginx-force-mtls
  namespace: shop
spec:
  host: nginx-nosidecar.shop.svc.cluster.local
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL
MANIFEST
```

**Requirements**:

- Confirm the `nginx-nosidecar` pod has only 1/1 containers (no sidecar) using `kubectl get pod`.
- Use `istioctl proxy-status -n shop` to confirm the pod is absent from the proxy sync list.
- Explain why connectivity fails: the `nginx-force-mtls` DestinationRule forces `ISTIO_MUTUAL`,
  so the calling sidecar always attempts mTLS — but `nginx-nosidecar` has no Envoy sidecar to
  complete the mTLS handshake, causing a connection error.
- Fix the issue using **one** of:
  - **Option A**: Remove the `sidecar.istio.io/inject: "false"` annotation and restart the
    deployment so a sidecar is injected (and can complete the mTLS handshake).
  - **Option B**: Delete the `nginx-force-mtls` DestinationRule so auto-mTLS falls back to
    plaintext for this sidecar-less destination.
- Verify the sleep pod can reach `nginx-nosidecar` after the fix.

<details>
<summary>Show Verification, Solution, and Common Mistakes</summary>

**Verification**:

```bash
# Confirm 1/1 (no sidecar)
kubectl get pod -n shop -l app=nginx-nosidecar
kubectl describe pod -n shop -l app=nginx-nosidecar | grep -A5 Annotations

# Not present in proxy-status
istioctl proxy-status -n shop | grep nginx

# Test connectivity before fix (503 — forced ISTIO_MUTUAL, but no sidecar to perform handshake)
SLEEP_POD=$(kubectl get pod -n shop -l app=sleep -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n shop "$SLEEP_POD" -- \
  curl -s -o /dev/null -w "%{http_code}" http://nginx-nosidecar/
# Expected: 503

# Test after fix (200)
kubectl exec -n shop "$SLEEP_POD" -- \
  curl -s -o /dev/null -w "%{http_code}" http://nginx-nosidecar/
```

**Option A — Enable sidecar injection**:

```bash
# Remove the annotation that prevents injection
kubectl patch deployment nginx-nosidecar -n shop --type=json \
  -p '[{"op":"remove","path":"/spec/template/metadata/annotations/sidecar.istio.io~1inject"}]'

# Restart so the new pod gets an injected sidecar
kubectl rollout restart deployment/nginx-nosidecar -n shop
kubectl -n shop rollout status deployment/nginx-nosidecar

# Confirm 2/2 containers
kubectl get pod -n shop -l app=nginx-nosidecar
```

**Option B — Remove the forced ISTIO_MUTUAL DestinationRule**:

```bash
# Delete the DestinationRule that forced ISTIO_MUTUAL for nginx-nosidecar
kubectl delete destinationrule nginx-force-mtls -n shop
# Auto-mTLS now detects no sidecar on the destination and falls back to plaintext
```

> **Note**: Option B is a quick workaround that restores auto-mTLS behaviour: the calling sidecar
> detects no sidecar on nginx-nosidecar and falls back to plaintext. Option A is the preferred
> long-term solution — it makes nginx-nosidecar a full mesh participant with mTLS.

**Common mistakes**:

- Assuming a namespace-wide `STRICT` PeerAuthentication alone makes sidecar-less pods unreachable
  in Istio 1.31; auto-mTLS detects the absence of a sidecar and falls back to plaintext.
  A `DestinationRule` with `ISTIO_MUTUAL` is needed to force the calling sidecar to attempt mTLS
  regardless of endpoint metadata.
- Specifying the JSON Pointer path incorrectly when removing the annotation with `kubectl patch
  --type=json`; the annotation key contains a slash, which must be percent-encoded as `~1`:
  `sidecar.istio.io~1inject`.
- Applying Option B without a `selector`; a PeerAuthentication without a selector applies to the
  entire namespace, overriding the STRICT policy for all pods.
- Forgetting to restart the deployment after removing the annotation (Option A); running pods
  retain their original container count until they restart.

**Docs**: [Troubleshooting mTLS](https://istio.io/v1.31/docs/ops/diagnostic-tools/proxy-cmd/#envoy-is-not-ready) (search: "`ISTIO_MUTUAL` DestinationRule sidecar-less")

</details>

---

## Scoring Guide

Sum the points for every task you completed and verified:

| Score | Percentage | Assessment |
| ------- | ----------- | ------------ |
| 85–100 | 85–100% | Exam ready — well prepared |
| 68–84 | 68–84% | Passing range — review the domains where you lost points |
| 55–67 | 55–67% | Not yet — targeted study on weak domains required |
| Below 55 | Below 55% | Review all — revisit domain topics, labs, and cheatsheet |

The official ICA passing score is **68%**.

**Common time sinks in Set 2**:

- IstioOperator overlay pitfalls (Task 1) — do not include `profile:` in an overlay; use `istioctl install -f overlay.yaml`, not `manifest generate`
- Canary upgrade label conflicts (Task 2) — always remove the old injection label before adding the
  `rev` label
- Gateway API vs classic Istio Gateway confusion (Task 4 vs Task 9) — different `apiVersion` groups
- Circuit breaking not triggering (Task 5) — `http1MaxPendingRequests` must be set to a low value
  (1) and you need concurrent connections to overflow it
- MUTUAL TLS secret type (Task 13) — use `generic`, not `tls`, because `tls` Secrets cannot
  carry `ca.crt`
- Annotation JSON Pointer encoding (Task 16) — `sidecar.istio.io~1inject` in `kubectl patch
  --type=json`

---

## Study Recommendations by Score

### Below 55%: Foundation Review

Review all four domains from the beginning:

- [Domain 1: Installation, Upgrades & Configuration](../domains/01-installation-upgrades-configuration/README.md)
- [Domain 2: Traffic Management](../domains/02-traffic-management/README.md)
- [Domain 3: Securing Workloads](../domains/03-securing-workloads/README.md)
- [Domain 4: Troubleshooting](../domains/04-troubleshooting/README.md)

Complete all labs before retaking:

- [Labs 01–05: Installation & Upgrades](../labs/01-installation-upgrades-configuration/README.md)
- [Labs 06–12: Traffic Management](../labs/02-traffic-management/README.md)
- [Labs 13–16: Securing Workloads](../labs/03-securing-workloads/README.md)
- [Labs 17–20: Troubleshooting](../labs/04-troubleshooting/README.md)

Review the [ICA Cheatsheet](../ICA_CHEATSHEET.md) daily.

### 55–67%: Targeted Study

Focus on the domains where you lost the most points.

**Domain 1 weak points** — IstioOperator overlays, canary upgrades, Sidecar resources:

- [Customizing Installation](../domains/01-installation-upgrades-configuration/customizing-installation.md)
- [Upgrading Istio](../domains/01-installation-upgrades-configuration/upgrading-istio.md)
- [Lab 04: Customize Installation](../labs/01-installation-upgrades-configuration/lab-04-customize-installation.md)
- [Lab 05: Canary Upgrade](../labs/01-installation-upgrades-configuration/lab-05-canary-upgrade.md)

**Domain 2 weak points** — Gateway API, circuit breaking, egress, fault injection:

- [Ingress Gateways](../domains/02-traffic-management/ingress-gateways.md)
- [Virtual Services & Routing](../domains/02-traffic-management/virtual-services-routing.md)
- [DestinationRules & Traffic Policies](../domains/02-traffic-management/destination-rules-traffic-policies.md)
- [Resilience](../domains/02-traffic-management/resilience.md)
- [Fault Injection](../domains/02-traffic-management/fault-injection.md)
- [Egress & External Services](../domains/02-traffic-management/egress-and-external-services.md)
- [Lab 06: Ingress Gateway](../labs/02-traffic-management/lab-06-ingress-gateway.md)
- [Lab 11: Resilience](../labs/02-traffic-management/lab-11-resilience.md)
- [Lab 12: Fault Injection](../labs/02-traffic-management/lab-12-fault-injection.md)

**Domain 3 weak points** — JWT, PeerAuthentication, AuthorizationPolicy, edge TLS:

- [Mutual TLS & PeerAuthentication](../domains/03-securing-workloads/mutual-tls-peer-authentication.md)
- [JWT Request Authentication](../domains/03-securing-workloads/jwt-request-authentication.md)
- [Authorization Policies](../domains/03-securing-workloads/authorization-policies.md)
- [Securing Edge Traffic with TLS](../domains/03-securing-workloads/securing-edge-traffic-tls.md)
- [Lab 13: Mutual TLS](../labs/03-securing-workloads/lab-13-mutual-tls.md)
- [Lab 14: JWT Authentication](../labs/03-securing-workloads/lab-14-jwt-authentication.md)
- [Lab 15: Authorization Policies](../labs/03-securing-workloads/lab-15-authorization-policies.md)
- [Lab 16: Edge TLS](../labs/03-securing-workloads/lab-16-edge-tls.md)

**Domain 4 weak points** — `istioctl analyze`, `proxy-config`, `proxy-status`:

- [Troubleshooting Configuration](../domains/04-troubleshooting/troubleshooting-configuration.md)
- [Troubleshooting Data Plane](../domains/04-troubleshooting/troubleshooting-data-plane.md)
- [Lab 17: Troubleshooting Configuration](../labs/04-troubleshooting/lab-17-troubleshooting-configuration.md)
- [Lab 20: Broken Mesh Challenge](../labs/04-troubleshooting/lab-20-broken-mesh-challenge.md)

### 68–84%: Polish

You are in the passing range. Focus on:

- **Speed**: redo all tasks without looking at the solution, using only <https://istio.io/> as a
  reference — simulate real exam conditions.
- Review the [ICA Cheatsheet](../ICA_CHEATSHEET.md) for fast command recall.
- Practice Task 2 (canary upgrade) and Task 13 (MUTUAL gateway TLS) again — these are the most
  time-intensive tasks.
- Complete [Mock Exam Set 1](mock-exam-set-1.md) if you have not already.

### 85–100%: Exam Ready

- Verify you can complete all 16 tasks without notes in under 100 minutes.
- Read the [ICA Cheatsheet](../ICA_CHEATSHEET.md) the morning of the exam.
- Skim the [Istio 1.31 release notes](https://istio.io/v1.31/news/releases/) for last-minute
  gotchas.
