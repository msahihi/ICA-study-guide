# ICA Mock Exam - Set 1

## Exam Information

- **Format:** Performance-based (hands-on tasks on a live cluster)
- **Tasks:** 16
- **Time:** 120 minutes
- **Total points:** 100 (each task is weighted individually; see Domain Distribution below)
- **Passing target:** **68%** (the official ICA passing score). Check the
  [official exam page](https://training.linuxfoundation.org/certification/istio-certified-associate-ica/)
  for any updates.
- **Istio version:** 1.31.x (commands written for 1.31.6)
- **Kubernetes version:** 1.36 on kind (see [../labs/README.md](../labs/README.md))

## Domain Distribution

| Domain | Weight | Tasks | Points |
| ------ | ------ | ----- | ------ |
| 1 - Installation, Upgrades & Configuration | 20% | Tasks 1-3 | 20 |
| 2 - Traffic Management | 35% | Tasks 4-9 | 35 |
| 3 - Securing Workloads | 25% | Tasks 10-13 | 25 |
| 4 - Troubleshooting | 20% | Tasks 14-16 | 20 |

**Points per task:**

| Task | Domain | Points | Time |
| ---- | ------ | ------ | ---- |
| 1 | Installation: install with istioctl | 5 | 5 min |
| 2 | Installation: customize with IstioOperator | 7 | 7 min |
| 3 | Installation: canary upgrade | 8 | 8 min |
| 4 | Traffic: ingress gateway | 5 | 5 min |
| 5 | Traffic: request routing by header | 7 | 7 min |
| 6 | Traffic: traffic shifting | 7 | 7 min |
| 7 | Traffic: external service access | 5 | 6 min |
| 8 | Traffic: circuit breaker | 5 | 6 min |
| 9 | Traffic: fault injection | 6 | 7 min |
| 10 | Security: mesh-wide strict mTLS | 6 | 6 min |
| 11 | Security: JWT authentication | 6 | 7 min |
| 12 | Security: authorization policy | 7 | 8 min |
| 13 | Security: edge TLS | 6 | 7 min |
| 14 | Troubleshooting: configuration analysis | 7 | 8 min |
| 15 | Troubleshooting: control plane | 6 | 7 min |
| 16 | Troubleshooting: data plane (two faults) | 7 | 9 min |

## Setup

> **Exam environment note:** The kind cluster, Docker, and `istioctl` download
> are local lab setup only. Helm and GitHub are not available on exam hosts.
> Run the setup below **before** starting the timer.

Run the following script **before** starting the timer. It creates the kind
cluster, installs Istio 1.31.6 (demo profile), and deploys the sample
applications used by most tasks.

```bash
# 1. Create the kind cluster (matches labs/README.md config)
cat <<'EOF' | kind create cluster --name ica --image kindest/node:v1.36.4 --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 8080
        protocol: TCP
      - containerPort: 30443
        hostPort: 8443
        protocol: TCP
  - role: worker
  - role: worker
EOF

# 2. Download Istio 1.31.6 and add istioctl to PATH
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.31.6 sh -
export PATH="$PWD/istio-1.31.6/bin:$PATH"

# 3. Install Istio with the demo profile
istioctl install --set profile=demo -y

# 4. Enable automatic sidecar injection in the default namespace
kubectl label namespace default istio-injection=enabled

# 5. Deploy bookinfo sample app
kubectl apply -f istio-1.31.6/samples/bookinfo/platform/kube/bookinfo.yaml

# 6. Deploy httpbin sample app
kubectl apply -f istio-1.31.6/samples/httpbin/httpbin.yaml

# 7. Deploy curl (sleep) pod for making requests from inside the mesh
kubectl apply -f istio-1.31.6/samples/sleep/sleep.yaml

# 8. Wait for all pods to be ready
kubectl wait --for=condition=Ready pod --all -n default --timeout=120s
kubectl wait --for=condition=Ready pod --all -n istio-system --timeout=120s

# 9. Convenience aliases
alias k=kubectl
export do="--dry-run=client -o yaml"

# 10. Store the demo JWT for Task 11 (token is from Istio test fixtures;
#     the JWKS inline in Task 11 validates it)
cat > /tmp/demo.jwt <<'JWTEOF'
eyJhbGciOiJSUzI1NiIsImtpZCI6IkRIRmJwb0lVcXJZOHQyenBBMnFYZkNtcjVWTzVaRXI0UnpIVV8tZW52dlEiLCJ0eXAiOiJKV1QifQ.eyJleHAiOjQ2ODU5ODk3MDAsImZvbyI6ImJhciIsImlhdCI6MTUzMjM4OTcwMCwiaXNzIjoidGVzdGluZ0BzZWN1cmUuaXN0aW8uaW8iLCJzdWIiOiJ0ZXN0aW5nQHNlY3VyZS5pc3Rpby5pbyJ9.CfNnxWP2tcnR9q0vxyxweaF3ovQYHYZl82hAUsn21bwQd9zP7c-LS9qd_vpdLG4Tn1A15NxfCjp5f7QNBUo-KC9PJqYpgGbaXhaGx7bEdFWjcwv3nZzvc7M__ZpaCERdwU7igUmJqYGBYQ51vr2njU9ZimyKkfDe3axcyiBZde7G6dabliUosJvvKOPcKIWPccCgefSj_GNfwIip3-SsFdlR7BtbVUcqR-yv-XOxJ3Uc1MI0tz3uMiiZcyPV7sNCU4KRnemRIMHVOfuvHsU60_GhGbiSFzgPTAa9WTltbnarTbxudb_YEOx12JiwYToeX0DCPb43W1tzIBxgm8NxUg
JWTEOF
```

**Exam rules (simulate the real exam):**

- Allowed references during the exam: [`istio.io/v1.31`](https://istio.io/v1.31/docs/)
  and [`kubernetes.io`](https://kubernetes.io/docs/)
- Use the `k` alias instead of `kubectl` to save time
- Each task has its own **Time target**; all 16 targets sum to 110 minutes,
  leaving ~10 minutes for review
- All tasks run on the same cluster; some tasks build state used in later tasks
  (noted where relevant)
- For ingress access, use `kubectl port-forward` because kind has no cloud
  load balancer (the `EXTERNAL-IP` will stay `<pending>`)

**How exam hosts work:**

On the real ICA exam each task specifies a host (`Context: host base`, etc.)
and you `ssh <host>`, complete the task, then `exit` back to `base` before
the next task. On this kind setup there is no SSH; run everything from your
workstation. The **Setup** section above is *not part of the exam*.

---

## Section 1: Installation, Upgrades & Configuration

### Task 1 (5 points)

**Scenario:** Your team has decided to adopt Istio on a new Kubernetes cluster
using `istioctl`. Install Istio 1.31.6 using the **demo** profile and confirm
the control plane is healthy.

**Context:** Cluster: `ica` | Namespace: `istio-system`
**Time target:** 5 min

**Requirements:**

- Use `istioctl install` with `--set profile=demo`
- Confirm `istiod` is running in the `istio-system` namespace
- Confirm the ingress and egress gateways are running
- Check that `istioctl version` shows matching client and control plane versions

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
# Control plane pods should be Running
kubectl get pods -n istio-system

# Both client and control plane should show 1.31.x
istioctl version
```

Expected output (abbreviated):

```text
NAME                                    READY   STATUS    RESTARTS   AGE
istio-egressgateway-...                 1/1     Running   0          ...
istio-ingressgateway-...                1/1     Running   0          ...
istiod-...                              1/1     Running   0          ...
```

**Solution:**

**Docs:** [Getting Started](https://istio.io/v1.31/docs/setup/getting-started/) (search: "istioctl install demo profile")

```bash
istioctl install --set profile=demo -y
```

Verify the installation (`istioctl verify-install` no longer exists in 1.31):

```bash
kubectl get pods -n istio-system
istioctl version
```

All three pods (`istiod`, `istio-ingressgateway`, `istio-egressgateway`) should be `Running`,
and `istioctl version` should report 1.31.6 for both the client and the control plane.

**Common mistakes:** Using `--set profile=minimal` (no gateways) or `default`
(no egress gateway) when the task asks for `demo`. The `demo` profile enables
both gateways and verbose access logs.

</details>

---

### Task 2 (7 points)

**Scenario:** The operations team requires all services to log every request to
standard output for aggregation by the logging stack. Additionally, the mesh
must enforce a 5-second global default HTTP request timeout.

**Context:** Cluster: `ica` | Namespace: `istio-system`
**Time target:** 7 min

**Requirements:**

- Enable Envoy access logging to `/dev/stdout` mesh-wide via an `IstioOperator`
  resource
- Set `meshConfig.defaultHttpRetryPolicy` **off** (set `attempts: 0`) so
  retries do not mask errors during testing
- Apply the customization with `istioctl install -f` (not with `kubectl apply`)
- Verify the `accessLogFile` setting is reflected in the `istio` ConfigMap

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
# Check the ConfigMap for the accessLogFile field
kubectl get cm istio -n istio-system -o jsonpath='{.data.mesh}' | grep accessLogFile
```

Expected output:

```text
accessLogFile: /dev/stdout
```

**Docs:** [Install with istioctl / Customizing the installation](https://istio.io/v1.31/docs/setup/install/istioctl/) (search: "IstioOperator meshConfig accessLogFile")

**Solution:**

```bash
cat <<'EOF' > /tmp/custom-mesh.yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: custom-mesh
spec:
  meshConfig:
    accessLogFile: /dev/stdout
    defaultHttpRetryPolicy:
      attempts: 0
EOF

istioctl install -f /tmp/custom-mesh.yaml -y
```

**Common mistakes:** Using `kubectl apply` instead of `istioctl install -f`
(the operator resource is an installation directive, not a live CRD object in
standard Istio installations). The `apiVersion` must be
`install.istio.io/v1alpha1`.

</details>

---

### Task 3 (8 points)

**Scenario:** You need to upgrade the mesh from revision `default` to a new
control plane revision `1-31-6` without disrupting running workloads, using a
canary upgrade strategy.

**Context:** Cluster: `ica` | Namespaces: `istio-system`, `canary-test`
**Time target:** 8 min

**Prerequisites:** Istio is installed (from Task 1). The `default` namespace
has sidecar injection via `istio-injection=enabled`.

**Requirements:**

- Install a second Istio control plane with revision label `1-31-6` alongside
  the existing one
- Create a namespace `canary-test` with a sample `sleep` pod
- Migrate `canary-test` to the new revision by removing the `istio-injection`
  label and adding `istio.io/rev=1-31-6`, then restarting the pod
- Verify the pod in `canary-test` is now connected to the new control plane
- Leave the `default` namespace connected to the original control plane

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
# Check which control plane each pod is using
# Canary-revision pods only appear when --revision is supplied
istioctl proxy-status --revision 1-31-6 | grep canary-test
```

The pod in `canary-test` should show `istiod-1-31-6-...` as its control plane.

```bash
# Confirm default namespace still uses the original control plane
istioctl proxy-status | grep default
```

**Docs:** [Canary Upgrades](https://istio.io/v1.31/docs/setup/upgrade/canary/) (search: "canary upgrade revision label")

**Solution:**

```bash
# Install the canary control plane (revision names cannot contain dots)
istioctl install --set revision=1-31-6 -y

# Create the test namespace and deploy a pod
kubectl create namespace canary-test
kubectl apply -n canary-test -f istio-1.31.6/samples/sleep/sleep.yaml

# Wait for pod with old injection (canary-test has no injection yet)
kubectl wait --for=condition=Ready pod -l app=sleep -n canary-test --timeout=60s

# Migrate the namespace to the new revision
kubectl label namespace canary-test istio-injection- istio.io/rev=1-31-6

# Restart the pod to pick up the new sidecar injector
kubectl rollout restart deployment sleep -n canary-test
kubectl wait --for=condition=Ready pod -l app=sleep -n canary-test --timeout=60s

# Confirm
istioctl proxy-status --revision 1-31-6 -n canary-test
```

**Common mistakes:** Using dots in the revision name (e.g., `1.31.6` is
invalid; use `1-31-6`). Forgetting to remove the `istio-injection` label before
adding `istio.io/rev` - the former takes precedence and the namespace will keep
using the default injector.

</details>

---

## Section 2: Traffic Management

### Task 4 (5 points)

**Scenario:** Expose the bookinfo `productpage` service externally through the
Istio ingress gateway.

**Context:** Cluster: `ica` | Namespace: `default`
**Time target:** 5 min

**Prerequisites:** Bookinfo is deployed in the `default` namespace (from setup).

**Requirements:**

- Create a `Gateway` resource that listens on port 80, protocol HTTP, for
  host `bookinfo.example.com`
- Create a `VirtualService` that routes requests from that Gateway to the
  `productpage` service on port 9080
- Verify the productpage is reachable by port-forwarding the ingress gateway
  and curling with the `Host` header

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
# Port-forward the ingress gateway (run in a second terminal or background)
kubectl port-forward -n istio-system svc/istio-ingressgateway 8080:80 &

# Test the route
curl -s -o /dev/null -w "%{http_code}" \
  -H "Host: bookinfo.example.com" \
  http://localhost:8080/productpage
```

Expected: `200`

**Docs:** [Ingress Gateways](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/ingress-control/) (search: "Gateway VirtualService ingress productpage")

**Solution:**

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: bookinfo-gateway
  namespace: default
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - "bookinfo.example.com"
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: bookinfo
  namespace: default
spec:
  hosts:
    - "bookinfo.example.com"
  gateways:
    - bookinfo-gateway
  http:
    - match:
        - uri:
            prefix: /productpage
        - uri:
            prefix: /static
        - uri:
            exact: /login
        - uri:
            exact: /logout
        - uri:
            prefix: /api/v1/products
      route:
        - destination:
            host: productpage
            port:
              number: 9080
EOF
```

**Common mistakes:** Setting the VirtualService `gateways` field to `mesh`
(the default) instead of `bookinfo-gateway`. Omitting the `/static` and API
paths causes page assets to fail to load. The `selector` on the Gateway must
match the ingress gateway pod labels (`istio: ingressgateway`).

</details>

---

### Task 5 (7 points)

**Scenario:** Test a new version of the `reviews` service by routing a subset
of users to `reviews-v2`. Users who send the header `end-user: jason` should
see `reviews-v2` (with ratings); all other users should see `reviews-v1`
(no ratings).

**Context:** Cluster: `ica` | Namespace: `default`
**Time target:** 7 min

**Prerequisites:** Bookinfo is deployed in the `default` namespace.

**Requirements:**

- Create a `DestinationRule` for the `reviews` service with subsets `v1`, `v2`,
  and `v3` selecting pods by the `version` label
- Create a `VirtualService` for `reviews` that:
  - Routes requests with HTTP header `end-user: jason` to subset `v2`
  - Routes all other requests to subset `v1`
- Verify the routing by running `curl` commands from the `sleep` pod

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
SLEEP=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Without header -> should hit reviews-v1 (no stars in HTML)
kubectl exec "$SLEEP" -- curl -s http://reviews:9080/reviews/1 | grep -c '"color"'
# Expected: 0  (v1 has no ratings)

# With header -> should hit reviews-v2 (black stars)
kubectl exec "$SLEEP" -- curl -s \
  -H "end-user: jason" \
  http://reviews:9080/reviews/1 | grep '"color"'
# Expected: "color": "black"
```

**Docs:** [Request Routing](https://istio.io/v1.31/docs/tasks/traffic-management/request-routing/) (search: "header-based routing reviews subset DestinationRule")

**Solution:**

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
  namespace: default
spec:
  host: reviews
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
    - name: v3
      labels:
        version: v3
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: default
spec:
  hosts:
    - reviews
  http:
    - match:
        - headers:
            end-user:
              exact: jason
      route:
        - destination:
            host: reviews
            subset: v2
    - route:
        - destination:
            host: reviews
            subset: v1
EOF
```

**Common mistakes:** Subset names in the VirtualService must exactly match
those defined in the DestinationRule. The catch-all route (no `match`) must be
the **last** entry in `http`. Without a DestinationRule, subset names are
undefined and Istio will return a 503.

</details>

---

### Task 6 (7 points)

**Scenario:** Roll out `reviews-v3` as a canary. Send 20% of traffic to
`reviews-v3` and 80% to `reviews-v1`.

**Context:** Cluster: `ica` | Namespace: `default`
**Time target:** 7 min

**Prerequisites:** The `reviews` DestinationRule from Task 5 is applied (or
apply it again here if needed).

**Requirements:**

- Update (or recreate) the `reviews` VirtualService to split traffic with
  weights 80/20 between subsets `v1` and `v3`
- Verify the split by running 10 requests and observing both versions respond
- The two weights must sum to 100

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
SLEEP=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')

for i in $(seq 1 10); do
  kubectl exec "$SLEEP" -- curl -s http://reviews:9080/reviews/1 \
    | python3 -c "import sys,json; r=json.load(sys.stdin); print(r.get('reviews',[])[0].get('rating',{}).get('color','none') if r.get('reviews') else 'none')" 2>/dev/null || echo "unknown"
done
```

You should see roughly 8 responses with `none` (v1) and 2 with `red` (v3).
Exact counts vary due to randomness.

**Docs:** [Traffic Shifting](https://istio.io/v1.31/docs/tasks/traffic-management/traffic-shifting/) (search: "weighted traffic shifting canary VirtualService")

**Solution:**

```bash
# Apply DestinationRule if not already present
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
  namespace: default
spec:
  host: reviews
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
    - name: v3
      labels:
        version: v3
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: default
spec:
  hosts:
    - reviews
  http:
    - route:
        - destination:
            host: reviews
            subset: v1
          weight: 80
        - destination:
            host: reviews
            subset: v3
          weight: 20
EOF
```

**Common mistakes:** Weights must sum to exactly 100 or Istio will reject the
resource. A single destination with no `weight` field gets 100% automatically,
but when multiple destinations are listed, each must have an explicit weight.

</details>

---

### Task 7 (5 points)

**Scenario:** An application pod needs to call `httpbin.org` (an external
service). By default, Istio's demo profile allows outbound traffic, but you
must register the external service explicitly and enforce a 3-second timeout.

**Context:** Cluster: `ica` | Namespace: `default`
**Time target:** 6 min

**Requirements:**

- Create a `ServiceEntry` for `httpbin.org` on port 80 (HTTP) and 443 (HTTPS),
  with `resolution: DNS` and `location: MESH_EXTERNAL`
- Create a `VirtualService` for `httpbin.org` that sets a 3-second timeout on
  HTTP routes
- Verify from the `sleep` pod that `curl http://httpbin.org/get` succeeds and
  that requests exceeding 3 seconds are cut off

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
SLEEP=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Should return the httpbin JSON response
kubectl exec "$SLEEP" -- curl -s http://httpbin.org/get | grep '"url"'
# Expected: "url": "http://httpbin.org/get"

# A slow endpoint should time out at 3 s
kubectl exec "$SLEEP" -- curl -sv http://httpbin.org/delay/5 2>&1 | grep -E "upstream|timeout|error" | head -5
```

**Docs:** [Accessing External Services](https://istio.io/v1.31/docs/tasks/traffic-management/egress/egress-control/) (search: "ServiceEntry MESH_EXTERNAL DNS resolution timeout")

**Solution:**

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: httpbin-external
  namespace: default
spec:
  hosts:
    - httpbin.org
  ports:
    - number: 80
      name: http
      protocol: HTTP
    - number: 443
      name: https
      protocol: HTTPS
  resolution: DNS
  location: MESH_EXTERNAL
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin-external
  namespace: default
spec:
  hosts:
    - httpbin.org
  http:
    - timeout: 3s
      route:
        - destination:
            host: httpbin.org
            port:
              number: 80
EOF
```

**Common mistakes:** Using `resolution: STATIC` without endpoints will cause
DNS failures. For external hostnames, `DNS` resolution is correct. The timeout
VirtualService must list the same host as the ServiceEntry.

</details>

---

### Task 8 (5 points)

**Scenario:** The `httpbin` service is known to become unstable. Configure
circuit-breaking on the `httpbin` service so that any pod with 1 or more
consecutive 5xx errors is ejected from the load-balancing pool for 30 seconds.

**Context:** Cluster: `ica` | Namespace: `default`
**Time target:** 6 min

**Prerequisites:** `httpbin` is deployed in the `default` namespace (from setup).

**Requirements:**

- Create a `DestinationRule` for `httpbin` with an `outlierDetection` policy:
  - Eject after `1` consecutive 5xx error
  - Ejection interval: `10s`
  - Base ejection time: `30s`
  - Max ejection percentage: `100%`
- Verify the policy is reflected in the Envoy cluster config for `httpbin`

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
SLEEP=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Check the cluster config - should show outlierDetection fields
istioctl proxy-config cluster "$SLEEP" --fqdn httpbin.default.svc.cluster.local -o json \
  | grep -A 10 outlierDetection
```

Expected: JSON block showing `consecutive5xx`, `interval`,
`baseEjectionTime`, and `maxEjectionPercent` fields.

**Docs:** [Circuit Breaking](https://istio.io/v1.31/docs/tasks/traffic-management/circuit-breaking/) (search: "outlierDetection DestinationRule consecutive5xxErrors")

**Solution:**

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin
  namespace: default
spec:
  host: httpbin
  trafficPolicy:
    outlierDetection:
      consecutive5xxErrors: 1
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 100
EOF
```

**Common mistakes:** Confusing `consecutive5xxErrors` (HTTP 5xx status codes)
with `consecutiveGatewayErrors` (502/503/504 specifically). Setting
`maxEjectionPercent` too low (default is 10%) means Istio will not eject more
than that percentage of endpoints, which can allow requests to keep hitting the
failing pod.

</details>

---

### Task 9 (6 points)

**Scenario:** Test how the `productpage` frontend handles failures in the
`ratings` backend. Inject a 7-second delay for 50% of requests to `ratings-v1`,
and an HTTP 500 abort for 10% of requests.

**Context:** Cluster: `ica` | Namespace: `default`
**Time target:** 7 min

**Prerequisites:** Bookinfo is deployed in the `default` namespace.

**Requirements:**

- Apply a DestinationRule for `ratings` with a subset `v1`
- Create a `VirtualService` for `ratings` that:
  - Injects a 7-second fixed delay for 50% of requests
  - Injects an HTTP 500 abort for 10% of requests
  - Routes all traffic to subset `v1`
- Verify delays and aborts are observed from the `sleep` pod

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
SLEEP=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Run several requests; some should be very slow, some should return 500
for i in $(seq 1 5); do
  kubectl exec "$SLEEP" -- \
    curl -s -o /dev/null -w "HTTP %{http_code} in %{time_total}s\n" \
    http://ratings:9080/ratings/1
done
```

Expected: a mix of fast `200` responses, delayed (7s+) `200` responses, and
`500` responses.

**Docs:** [Fault Injection](https://istio.io/v1.31/docs/tasks/traffic-management/fault-injection/) (search: "fault delay abort VirtualService percentage")

**Solution:**

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: ratings
  namespace: default
spec:
  host: ratings
  subsets:
    - name: v1
      labels:
        version: v1
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings
  namespace: default
spec:
  hosts:
    - ratings
  http:
    - fault:
        delay:
          percentage:
            value: 50
          fixedDelay: 7s
        abort:
          percentage:
            value: 10
          httpStatus: 500
      route:
        - destination:
            host: ratings
            subset: v1
EOF
```

**Common mistakes:** A VirtualService `timeout` in the same route as the
injected delay does not cut the delay short: the fault filter runs before the
router, so the request waits the full delay and then succeeds. To see a `504`,
put the timeout on the calling service's VirtualService. Likewise, `retries`
in the same route do not re-attempt injected aborts. The `percentage.value` field takes a
float (0.0-100.0), not a string. Both `delay` and `abort` can appear in the
same `fault` block.

</details>

---

## Section 3: Securing Workloads

### Task 10 (6 points)

**Scenario:** Harden the mesh by enforcing mutual TLS for all service-to-service
communication. No plaintext connections should be accepted anywhere in the mesh.

**Context:** Cluster: `ica` | Namespace: `istio-system`
**Time target:** 6 min

**Requirements:**

- Apply a mesh-wide `PeerAuthentication` policy in the `istio-system` namespace
  with `mtls.mode: STRICT`
- Verify that a request using plaintext (bypassing the sidecar) is rejected
- Verify that normal in-mesh communication still works

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
# In-mesh traffic should still work (sidecar handles mTLS automatically)
SLEEP=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')
kubectl exec "$SLEEP" -- curl -s -o /dev/null -w "%{http_code}" \
  http://httpbin:8000/get
# Expected: 200

# Plaintext from a pod WITHOUT a sidecar must now be rejected
kubectl create namespace legacy
kubectl run plain-curl -n legacy --image=curlimages/curl --restart=Never \
  --command -- sleep 3600
kubectl wait -n legacy --for=condition=Ready pod/plain-curl --timeout=60s
kubectl exec -n legacy plain-curl -- curl -s -o /dev/null -w "%{http_code}\n" \
  http://httpbin.default.svc.cluster.local:8000/get
# Expected: curl fails with "Recv failure: Connection reset by peer" (exit code 56)
# and prints 000, instead of 200

# Confirm the effective policy on the workload
istioctl x describe pod "$(kubectl get pod -l app=httpbin -o jsonpath='{.items[0].metadata.name}')"
# Expected: the output mentions the STRICT PeerAuthentication policy
```

Clean up the test namespace afterwards with `kubectl delete namespace legacy`.

**Docs:** [Mutual TLS Migration](https://istio.io/v1.31/docs/tasks/security/authentication/mtls-migration/) (search: "PeerAuthentication STRICT mesh-wide root namespace")

**Solution:**

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
EOF
```

To revert to permissive (do this after verification if other tasks need
plaintext):

```bash
kubectl delete peerauthentication default -n istio-system
```

**Common mistakes:** Applying the PeerAuthentication in the `default` namespace
instead of `istio-system` affects only workloads in `default`, not the whole
mesh. A mesh-wide policy must be in the **root namespace** (`istio-system`).
Switching to `STRICT` before all sidecars are injected will break pods without
sidecars.

</details>

---

### Task 11 (6 points)

**Scenario:** Protect the `httpbin` service so that only requests carrying a
valid JWT issued by a trusted authority are accepted. Requests without a token
must be rejected with HTTP 401/403.

**Context:** Cluster: `ica` | Namespace: `default`
**Time target:** 7 min

**Requirements:**

- Create a `RequestAuthentication` for `httpbin` in the `default` namespace
  that validates JWTs from issuer `testing@secure.istio.io` using an inline
  JWKS (provided in the solution — no external URL needed on the exam)
- Create an `AuthorizationPolicy` for `httpbin` with action `DENY` that blocks
  requests where `request.auth.principal` is not set (i.e., no valid token)
- Verify: requests without a token return 403; requests with the sample token
  (pre-staged in `/tmp/demo.jwt` by the Setup script) return 200

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
SLEEP=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Without token - should return 403
kubectl exec "$SLEEP" -- curl -s -o /dev/null -w "%{http_code}" \
  http://httpbin:8000/get
# Expected: 403

# With sample token (pre-staged during Setup)
TOKEN=$(cat /tmp/demo.jwt)
kubectl exec "$SLEEP" -- curl -s -o /dev/null -w "%{http_code}" \
  -H "Authorization: Bearer $TOKEN" \
  http://httpbin:8000/get
# Expected: 200
```

**Docs:** [Authentication Policy](https://istio.io/v1.31/docs/tasks/security/authentication/authn-policy/) (search: "RequestAuthentication JWT issuer jwks inline")

**Solution:**

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: httpbin-jwt
  namespace: default
spec:
  selector:
    matchLabels:
      app: httpbin
  jwtRules:
    - issuer: "testing@secure.istio.io"
      jwks: |
        {"keys":[{"e":"AQAB","kid":"DHFbpoIUqrY8t2zpA2qXfCmr5VO5ZEr4RzHU_-envvQ","kty":"RSA","n":"xAE7eB6qugXyCAG3yhh7pkDkT65pHymX-P7KfIupjf59vsdo91bSP9C8H07pSAGQO1MV_xFj9VswgsCg4R6otmg5PV2He95lZdHtOcU5DXIg_pbhLdKXbi66GlVeK6ABZOUW3WYtnNHD-91gVuoeJT_DwtGGcp4ignkgXfkiEm4sw-4sfb4qdt5oLbyVpmW6x9cfa7vs2WTfURiCrBoUqgBo_-4WTiULmmHSGZHOjzwa8WtrtOQGsAFjIbno85jp6MnGGGZPYZbDAa_b3y5u-YpW7ypZrvD8BgtKVjgtQgZhLAGezMt0ua3DRrWnKqTZ0BJ_EyxOGuHJrLsn00fnMQ"}]}
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: httpbin-require-jwt
  namespace: default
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
EOF
```

**Common mistakes:** `RequestAuthentication` alone does **not** block
unauthenticated requests - it only validates tokens that are present. You need
the `AuthorizationPolicy` to block requests without a principal. Using
`action: ALLOW` with `requestPrincipals: ["*"]` is an equivalent pattern.

</details>

---

### Task 12 (7 points)

**Scenario:** Implement fine-grained access control on the `reviews` service.
Only the `productpage` service account should be allowed to call `reviews`.
Additionally, only `GET` requests to paths starting with `/reviews` are
permitted.

**Context:** Cluster: `ica` | Namespace: `default`
**Time target:** 8 min

**Prerequisites:** Strict mTLS must be active for principal-based policies to
work. Apply the PeerAuthentication from Task 10 if not already applied.

**Requirements:**

- Create an `AuthorizationPolicy` for the `reviews` service in `default`:
  - `action: ALLOW`
  - Source: principal matching
    `cluster.local/ns/default/sa/bookinfo-productpage`
  - Operation: method `GET`, paths matching prefix `/reviews`
- Verify: a request from `productpage` succeeds; a request from the `sleep`
  pod (different service account) is denied

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
SLEEP=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# From sleep pod (sa: sleep) - should be denied
kubectl exec "$SLEEP" -- curl -s -o /dev/null -w "%{http_code}" \
  http://reviews:9080/reviews/1
# Expected: 403

# productpage calls reviews internally; check productpage still works
kubectl exec "$SLEEP" -- curl -s -o /dev/null -w "%{http_code}" \
  http://productpage:9080/productpage
# Expected: 200 (productpage -> reviews path is allowed)
```

**Docs:** [Authorization Policy](https://istio.io/v1.31/docs/tasks/security/authorization/authz-http/) (search: "AuthorizationPolicy principal ALLOW method path")

**Solution:**

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: reviews-allow-productpage
  namespace: default
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - "cluster.local/ns/default/sa/bookinfo-productpage"
      to:
        - operation:
            methods:
              - GET
            paths:
              - "/reviews*"
EOF
```

**Common mistakes:** `methods` and `paths` are HTTP-only fields - they require
either mTLS (to establish the peer identity) or request authentication to be
active. The `principals` field uses the full SPIFFE URI path format
(`cluster.local/ns/<namespace>/sa/<serviceaccount>`). An `ALLOW` policy is
deny-by-default: any source not listed is blocked.

</details>

---

### Task 13 (6 points)

**Scenario:** Secure the bookinfo ingress gateway by adding TLS termination.
External clients must connect over HTTPS, and the gateway should use a
certificate stored in a Kubernetes secret.

**Context:** Cluster: `ica` | Namespace: `default` (secret in `istio-system`)
**Time target:** 7 min

**Prerequisites:** The `bookinfo-gateway` Gateway from Task 4 is applied.
Istio must be installed and the ingress gateway must be running.

**Requirements:**

- Create a self-signed TLS certificate and store it in a secret named
  `bookinfo-tls-cert` in the `istio-system` namespace using keys `tls.crt` and
  `tls.key`
- Update the `bookinfo-gateway` Gateway to listen on port 443, protocol HTTPS,
  with `tls.mode: SIMPLE` and `tls.credentialName: bookinfo-tls-cert`
- Verify that `curl --insecure https://localhost:8443/productpage` returns 200
  (after port-forwarding port 443 of the ingress gateway)

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
# Port-forward gateway port 443
kubectl port-forward -n istio-system svc/istio-ingressgateway 8443:443 &

# --resolve sends the correct SNI so Istio's TLS listener matches the host
curl -s -o /dev/null -w "%{http_code}" \
  --insecure \
  --resolve "bookinfo.example.com:8443:127.0.0.1" \
  https://bookinfo.example.com:8443/productpage
# Expected: 200
```

**Docs:** [Secure Gateways](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/secure-ingress/) (search: "Gateway TLS SIMPLE credentialName secret")

**Solution:**

```bash
# Generate a self-signed certificate (requires openssl)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /tmp/bookinfo.key \
  -out /tmp/bookinfo.crt \
  -subj "/CN=bookinfo.example.com/O=bookinfo" \
  -addext "subjectAltName=DNS:bookinfo.example.com"

# Store it in a Kubernetes TLS secret in istio-system
kubectl create secret tls bookinfo-tls-cert \
  --cert=/tmp/bookinfo.crt \
  --key=/tmp/bookinfo.key \
  -n istio-system

# Update the Gateway to serve HTTPS
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: bookinfo-gateway
  namespace: default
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
        credentialName: bookinfo-tls-cert
      hosts:
        - "bookinfo.example.com"
EOF
```

**Common mistakes:** The TLS secret must be in the **`istio-system`** namespace
(the same namespace as the ingress gateway pod), not in the application
namespace. `kubectl create secret tls` automatically creates `tls.crt` and
`tls.key` keys, which match what Istio expects for `credentialName`. Using
`MUTUAL` mode also requires a CA certificate in the secret.

</details>

---

## Section 4: Troubleshooting

### Task 14 (7 points)

**Scenario:** A developer deployed a VirtualService for the `details` service
but is getting 503 errors. The VirtualService references a subset that is
defined incorrectly. Use `istioctl analyze` to find and fix the issue.

**Context:** Cluster: `ica` | Namespace: `default`
**Time target:** 8 min

**Setup (not part of the task):**

```bash
# Apply a broken DestinationRule - subset label value is wrong
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: details-broken
  namespace: default
spec:
  host: details
  subsets:
    - name: v1
      labels:
        version: "VERSION_ONE"
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: details-broken
  namespace: default
spec:
  hosts:
    - details
  http:
    - route:
        - destination:
            host: details
            subset: v1
EOF
```

**Requirements:**

- Run `istioctl analyze` and identify the warning or error produced
- Fix the DestinationRule so that the subset label matches the actual pod label
  (`version: v1`)
- Confirm `istioctl analyze` returns no errors for `default` namespace
- Verify that curling `details` from the `sleep` pod returns HTTP 200

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
# Should show no errors after fix
istioctl analyze -n default

SLEEP=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')
kubectl exec "$SLEEP" -- curl -s -o /dev/null -w "%{http_code}" \
  http://details:9080/details/0
# Expected: 200
```

**Docs:** [Diagnose with istioctl](https://istio.io/v1.31/docs/ops/diagnostic-tools/istioctl-analyze/) (search: "istioctl analyze subset no healthy upstream")

**Solution:**

```bash
# 1. Run analyze to see what is wrong
istioctl analyze -n default
# Output will include a warning about subsets with no matching endpoints

# 2. Check actual pod labels
kubectl get pods -l app=details --show-labels

# 3. Fix the DestinationRule
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: details-broken
  namespace: default
spec:
  host: details
  subsets:
    - name: v1
      labels:
        version: v1
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: details-broken
  namespace: default
spec:
  hosts:
    - details
  http:
    - route:
        - destination:
            host: details
            subset: v1
EOF

# 4. Confirm
istioctl analyze -n default
```

**Common mistakes:** `istioctl analyze` warns about subsets with no matching
endpoints, which is exactly this scenario. Ignoring `Warning` level messages
(not just `Error`) means you miss real traffic problems. Always check
`kubectl get pods --show-labels` to verify selector accuracy.

</details>

---

### Task 15 (6 points)

**Scenario:** After a team member accidentally deleted and re-applied a
namespace label, some pods report they are **not** enrolled in the mesh (no
sidecar). Diagnose and fix the injection issue.

**Context:** Cluster: `ica` | Namespace: `injection-test`
**Time target:** 7 min

**Setup (not part of the task):**

```bash
# Create a namespace with injection disabled by mistake
kubectl create namespace injection-test
kubectl label namespace injection-test istio-injection=disabled

# Deploy a pod into it
kubectl run debug-pod --image=curlimages/curl:latest \
  -n injection-test \
  --command -- sleep 3600
kubectl wait --for=condition=Ready pod/debug-pod -n injection-test --timeout=60s
```

**Requirements:**

- Confirm the pod has only 1 container (no sidecar)
- Identify the namespace label that is preventing injection
- Fix the namespace label so injection is enabled
- Restart the pod and confirm it now shows `2/2` READY (`istio-proxy` is
  injected as a native sidecar init container on Kubernetes 1.36 + Istio 1.31)
- Show the `istioctl proxy-status` entry for the pod

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
# After fix and restart, the pod should show 2/2 READY.
# On Kubernetes 1.36 + Istio 1.31, istio-proxy is a native sidecar (init
# container with restartPolicy: Always), not in .spec.containers.
kubectl get pod debug-pod -n injection-test
# Expected: 2/2 Running

# Confirm istio-proxy is in initContainers (native sidecar)
kubectl get pod debug-pod -n injection-test -o jsonpath='{.spec.initContainers[*].name}'
# Expected: istio-init istio-proxy

istioctl proxy-status -n injection-test
# Expected: debug-pod listed and SYNCED
```

**Docs:** [Sidecar Injection](https://istio.io/v1.31/docs/setup/additional-setup/sidecar-injection/) (search: "namespace injection label enabled disabled webhook")

**Solution:**

```bash
# 1. Check current labels
kubectl get namespace injection-test --show-labels
# Shows: istio-injection=disabled

# 2. Check pod container count
kubectl get pod debug-pod -n injection-test -o jsonpath='{.spec.containers}' | python3 -c "import sys,json; c=json.load(sys.stdin); print(len(c), 'container(s)')"

# 3. Fix: remove the disabled label and add the enabled label
kubectl label namespace injection-test istio-injection-
kubectl label namespace injection-test istio-injection=enabled

# 4. Restart the pod to trigger re-injection
kubectl delete pod debug-pod -n injection-test
kubectl run debug-pod --image=curlimages/curl:latest \
  -n injection-test \
  --command -- sleep 3600
kubectl wait --for=condition=Ready pod/debug-pod -n injection-test --timeout=60s

# 5. Verify
kubectl get pod debug-pod -n injection-test
istioctl proxy-status -n injection-test
```

**Common mistakes:** Sidecar injection happens at **pod creation** via the
mutating webhook. Changing the namespace label does not re-inject existing pods;
you must delete and recreate them (or use `kubectl rollout restart` for
Deployments). Note the `-` suffix in `kubectl label` to remove a label.

</details>

---

### Task 16 (7 points)

**Scenario:** A service owner reports that requests from `sleep` to `httpbin`
are failing with 503 errors even though `httpbin` pods are running. There are
**two** independent configuration faults. Use `istioctl proxy-config`,
`istioctl analyze`, and `kubectl` to find and fix both.

**Context:** Cluster: `ica` | Namespace: `default`
**Time target:** 9 min

**Setup (not part of the task):**

```bash
# Clean up JWT policies from Task 11 so plain requests work
kubectl delete authorizationpolicy httpbin-require-jwt -n default --ignore-not-found
kubectl delete requestauthentication httpbin-jwt -n default --ignore-not-found

# Fault 1: DestinationRule routes all traffic to a non-existent subset v99
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin-broken
  namespace: default
spec:
  host: httpbin
  subsets:
    - name: v99
      labels:
        version: "v99"
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin-broken
  namespace: default
spec:
  hosts:
    - httpbin
  http:
    - route:
        - destination:
            host: httpbin
            subset: v99
EOF

# Fault 2: Sidecar resource restricts sleep's egress to port 9080 only;
# httpbin listens on port 8000 and will be blackholed even after Fault 1 is fixed
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: sleep-restrict
  namespace: default
spec:
  workloadSelector:
    labels:
      app: sleep
  outboundTrafficPolicy:
    mode: REGISTRY_ONLY
  egress:
    - port:
        number: 9080
        protocol: HTTP
      hosts:
        - "./*"
    - hosts:
        - "istio-system/*"
EOF
```

**Requirements:**

- Confirm that `curl http://httpbin:8000/get` from `sleep` returns 000 (BlackHoleCluster, exit code 56)
- Use `istioctl proxy-config cluster` and `istioctl proxy-config endpoint` to
  identify the empty endpoint set for subset `v99` (Fault 1)
- Delete `httpbin-broken` DestinationRule and VirtualService; confirm traffic
  is **still** broken (Fault 2 remains)
- Find the second fault using `kubectl get sidecar` and `istioctl proxy-config cluster`
  (look for `BlackHoleCluster` in `istioctl proxy-config cluster "$SLEEP" | grep BlackHole`)
- Delete the `sleep-restrict` Sidecar resource and verify 200 is returned

<details>
<summary>Verification and Solution</summary>

**Verification:**

```bash
SLEEP=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')

kubectl exec "$SLEEP" -- curl -s -o /dev/null -w "%{http_code}" \
  http://httpbin:8000/get
# Expected after both fixes: 200
```

**Docs:** [Diagnose with istioctl](https://istio.io/v1.31/docs/ops/diagnostic-tools/istioctl-analyze/) (search: "proxy-config cluster endpoint BlackHoleCluster Sidecar egress")

**Solution:**

```bash
SLEEP=$(kubectl get pod -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# --- Fix Fault 1: broken subset ---

# Step 1: Confirm 503
kubectl exec "$SLEEP" -- curl -v http://httpbin:8000/get 2>&1 | tail -5

# Step 2: Check cluster config - shows the v99 subset cluster exists
istioctl proxy-config cluster "$SLEEP" --fqdn httpbin.default.svc.cluster.local

# Step 3: Check endpoints for the broken subset - should be empty (NC error)
istioctl proxy-config endpoint "$SLEEP" \
  --cluster "outbound|8000|v99|httpbin.default.svc.cluster.local"

# Step 4: Analyze confirms the warning
istioctl analyze -n default
# Warning: subset v99 has no matching endpoints

# Step 5: Remove the broken resources
kubectl delete virtualservice httpbin-broken -n default
kubectl delete destinationrule httpbin-broken -n default

# Step 6: Test again - still failing (Fault 2)
kubectl exec "$SLEEP" -- curl -s -o /dev/null -w "%{http_code}" \
  http://httpbin:8000/get
# Still 000 (Sidecar REGISTRY_ONLY is blackholing port 8000)

# --- Fix Fault 2: Sidecar port restriction ---

# Step 7: Check for Sidecar resources in the namespace
kubectl get sidecar -n default
# Shows: sleep-restrict

# Step 8: Inspect - egress only allows port 9080
kubectl get sidecar sleep-restrict -n default -o yaml

# Step 9: Check cluster config in sleep proxy for BlackHoleCluster
istioctl proxy-config cluster "$SLEEP" | grep BlackHole
# Shows BlackHoleCluster (REGISTRY_ONLY Sidecar blocks all unlisted ports)

# Step 10: Delete the Sidecar restriction
kubectl delete sidecar sleep-restrict -n default

# Step 11: Verify - both faults fixed
kubectl exec "$SLEEP" -- curl -s -o /dev/null -w "%{http_code}" \
  http://httpbin:8000/get
# Expected: 200
```

**Common mistakes:** After fixing Fault 1, it is tempting to assume traffic
will immediately recover; always re-test before closing the ticket. Sidecar
resources apply at **pod creation** only for injection, but Envoy configuration
updates are pushed via xDS and take effect within a few seconds of the resource
change. The cluster name format for a subset is
`outbound|<port>|<subset>|<fqdn>`. A `BlackHoleCluster` entry in
`istioctl proxy-config cluster` means `outboundTrafficPolicy.mode: REGISTRY_ONLY`
is set in the Sidecar and the destination service is not listed in its egress
rules — the connection is dropped immediately.

</details>

---

## Scoring Guide

Add up the points for each task you completed fully and correctly.

| Score | Rating | Recommendation |
| ----- | ------ | -------------- |
| 85-100 | Ready | Strong preparation; sit the exam |
| 68-84 | Passing (review) | Likely to pass; revisit weak domains before exam |
| 55-67 | Not yet | More lab practice needed; re-attempt weak tasks |
| Below 55 | Review all | Full domain review + lab run-through recommended |

The official ICA passing score is **68%** (68 points on this 100-point mock).
Score your result against that threshold before booking the exam.

---

## Study Recommendations by Score

### Domain 1 gaps (Tasks 1-3)

Review the installation and upgrade content, then work through the labs:

- [../domains/01-installation-upgrades-configuration/README.md](../domains/01-installation-upgrades-configuration/README.md)
- [../domains/01-installation-upgrades-configuration/installing-with-istioctl.md](../domains/01-installation-upgrades-configuration/installing-with-istioctl.md)
- [`../domains/01-installation-upgrades-configuration/installing-with-helm.md`](../domains/01-installation-upgrades-configuration/installing-with-helm.md)
- [../domains/01-installation-upgrades-configuration/customizing-installation.md](../domains/01-installation-upgrades-configuration/customizing-installation.md)
- [`../domains/01-installation-upgrades-configuration/upgrading-istio.md`](../domains/01-installation-upgrades-configuration/upgrading-istio.md)
- Lab: [../labs/01-installation-upgrades-configuration/lab-01-install-with-istioctl.md](../labs/01-installation-upgrades-configuration/lab-01-install-with-istioctl.md)
- Lab: [../labs/01-installation-upgrades-configuration/lab-05-canary-upgrade.md](../labs/01-installation-upgrades-configuration/lab-05-canary-upgrade.md)

### Domain 2 gaps (Tasks 4-9)

- [../domains/02-traffic-management/README.md](../domains/02-traffic-management/README.md)
- [../domains/02-traffic-management/ingress-gateways.md](../domains/02-traffic-management/ingress-gateways.md)
- [../domains/02-traffic-management/virtual-services-routing.md](../domains/02-traffic-management/virtual-services-routing.md)
- [../domains/02-traffic-management/destination-rules-traffic-policies.md](../domains/02-traffic-management/destination-rules-traffic-policies.md)
- [../domains/02-traffic-management/traffic-shifting.md](../domains/02-traffic-management/traffic-shifting.md)
- [../domains/02-traffic-management/egress-and-external-services.md](../domains/02-traffic-management/egress-and-external-services.md)
- [../domains/02-traffic-management/resilience.md](../domains/02-traffic-management/resilience.md)
- [../domains/02-traffic-management/fault-injection.md](../domains/02-traffic-management/fault-injection.md)
- Labs: [../labs/02-traffic-management/README.md](../labs/02-traffic-management/README.md)

### Domain 3 gaps (Tasks 10-13)

- [../domains/03-securing-workloads/README.md](../domains/03-securing-workloads/README.md)
- [../domains/03-securing-workloads/mutual-tls-peer-authentication.md](../domains/03-securing-workloads/mutual-tls-peer-authentication.md)
- [../domains/03-securing-workloads/jwt-request-authentication.md](../domains/03-securing-workloads/jwt-request-authentication.md)
- [../domains/03-securing-workloads/authorization-policies.md](../domains/03-securing-workloads/authorization-policies.md)
- [../domains/03-securing-workloads/securing-edge-traffic-tls.md](../domains/03-securing-workloads/securing-edge-traffic-tls.md)
- Labs: [../labs/03-securing-workloads/README.md](../labs/03-securing-workloads/README.md)

### Domain 4 gaps (Tasks 14-16)

- [../domains/04-troubleshooting/README.md](../domains/04-troubleshooting/README.md)
- [../domains/04-troubleshooting/troubleshooting-configuration.md](../domains/04-troubleshooting/troubleshooting-configuration.md)
- [../domains/04-troubleshooting/troubleshooting-control-plane.md](../domains/04-troubleshooting/troubleshooting-control-plane.md)
- [../domains/04-troubleshooting/troubleshooting-data-plane.md](../domains/04-troubleshooting/troubleshooting-data-plane.md)
- Labs: [../labs/04-troubleshooting/README.md](../labs/04-troubleshooting/README.md)

### Quick reference

Keep [../ICA_CHEATSHEET.md](../ICA_CHEATSHEET.md) open during review.
It lists the most common `istioctl` and `kubectl` one-liners you'll reach for
on exam day.
