# Lab 11 — Resilience

## Objectives

By the end of this lab you will be able to:

1. Configure a VirtualService timeout and observe `504` when it triggers.
2. Configure retry policy and confirm retries on transient failures.
3. Apply connection pool limits to trigger circuit-breaker upstream overflow.
4. Use fortio to generate load and measure the overflow rate.
5. Configure outlier detection and verify endpoint ejection.

## Prerequisites

- Istio 1.31.x installed on the `ica` cluster (Kubernetes 1.36).
- `httpbin` and `sleep` samples deployed (run the commands below if not done).
- `kubectl`, `istioctl`, and `curl` available.

```bash
kubectl apply -f istio-1.31.6/samples/httpbin/httpbin.yaml
kubectl apply -f istio-1.31.6/samples/sleep/sleep.yaml
```

> **Exam environment note:** Exercise 3.2 deploys fortio from
> `raw.githubusercontent.com` — this is lab setup only; Helm and GitHub
> are not available on the exam hosts. Exam-Style Tasks in this lab assume
> fortio was already deployed during the walkthrough.

## Estimated Time

45 minutes

---

## Part 1 — Timeouts

### Exercise 1.1 — Add a timeout to the httpbin VirtualService

**Task:** Create a VirtualService for `httpbin` with a 2-second timeout.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin
  namespace: default
spec:
  host: httpbin
  subsets:
    - name: v1
      labels:
        version: v1
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin
  namespace: default
spec:
  hosts:
    - httpbin
  http:
    - timeout: 2s
      route:
        - destination:
            host: httpbin
            subset: v1
EOF
```

### Exercise 1.2 — Trigger the timeout

**Task:** Send a request to `httpbin/delay/1` (1 s, within timeout) and
`httpbin/delay/5` (5 s, exceeds timeout).

**Commands:**

```bash
# Should succeed (1s < 2s timeout)
kubectl exec deploy/sleep -- \
  curl -s -w "\nCode: %{http_code}, Time: %{time_total}s\n" -o /dev/null \
  http://httpbin:8000/delay/1

# Should time out (5s > 2s timeout)
kubectl exec deploy/sleep -- \
  curl -s -w "\nCode: %{http_code}, Time: %{time_total}s\n" -o /dev/null \
  http://httpbin:8000/delay/5
```

**Expected Output:**

```text
Code: 200, Time: 1.XXXs

Code: 504, Time: 2.XXXs
```

**Questions:**

- Which component returns the `504` — the application or the Envoy sidecar?
- What would happen if you set `perTryTimeout: 1s` and `attempts: 3` without a top-level
  timeout — how many seconds could a single request take?

---

## Part 2 — Retries

### Exercise 2.1 — Configure retries on transient failures

**Task:** Update the VirtualService to retry up to 3 times on `connect-failure` and
`gateway-error`, with a 1-second per-try timeout and a 5-second overall timeout.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin
  namespace: default
spec:
  hosts:
    - httpbin
  http:
    - timeout: 5s
      retries:
        attempts: 3
        perTryTimeout: 1s
        retryOn: "gateway-error,connect-failure,retriable-4xx"
      route:
        - destination:
            host: httpbin
            subset: v1
EOF
```

### Exercise 2.2 — Observe retry behaviour with fault injection

**Task:** Inject a 503 abort fault at 50% and observe that some requests succeed due to
retries.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin
  namespace: default
spec:
  hosts:
    - httpbin
  http:
    - fault:
        abort:
          httpStatus: 503
          percentage:
            value: 50.0
      retries:
        attempts: 3
        perTryTimeout: 1s
        retryOn: "5xx"
      route:
        - destination:
            host: httpbin
            subset: v1
EOF
```

**Commands:**

```bash
# Run 20 requests and count 503 responses
kubectl exec deploy/sleep -- \
  sh -c 'for i in $(seq 1 20); do \
    curl -s -o /dev/null -w "%{http_code}\n" http://httpbin:8000/headers; \
  done | sort | uniq -c'
```

**Expected Output:** Envoy's fault injection creates a synthetic local reply before
forwarding to the upstream, so the retry filter does **not** fire for injected faults.
The client-visible failure rate remains close to the configured 50%:

```text
   10 200
   10 503
```

(Exact numbers vary around 50/50.)

> **Note:** Retries only trigger on real upstream responses. When `fault.abort` is in the
> same route as `retries`, each injected abort is a local response — it never reaches the
> upstream, so no retry occurs. To observe retries absorbing real 5xx errors, the upstream
> itself must return them (e.g., a buggy service or a deliberately broken deployment).

**Questions:**

- If retries do not apply to fault-injected aborts, what is the client-visible failure
  rate when `fault.abort` is set to 50%?
- Remove the fault injection before continuing.

**Commands:**

```bash
# Remove the fault injection by restoring a clean VirtualService
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin
  namespace: default
spec:
  hosts:
    - httpbin
  http:
    - route:
        - destination:
            host: httpbin
            subset: v1
EOF
```

---

## Part 3 — Circuit Breaking with Connection Pool

### Exercise 3.1 — Apply strict connection pool limits

**Task:** Configure a DestinationRule that limits `httpbin` to 1 TCP connection and
1 pending HTTP request to easily trigger overflow.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin
  namespace: default
spec:
  host: httpbin
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 1
      http:
        http1MaxPendingRequests: 1
        maxRequestsPerConnection: 1
    outlierDetection:
      consecutive5xxErrors: 1
      interval: 1s
      baseEjectionTime: 3m
      maxEjectionPercent: 100
  subsets:
    - name: v1
      labels:
        version: v1
EOF
```

### Exercise 3.2 — Deploy fortio and run a load test

**Task:** Deploy the fortio load generator and send concurrent requests.

**Commands:**

```bash
# Deploy fortio
kubectl apply -f \
  https://raw.githubusercontent.com/istio/istio/release-1.31/samples/httpbin/sample-client/fortio-deploy.yaml

# Wait for the fortio pod to be ready
kubectl wait --for=condition=Ready pod -l app=fortio --timeout=60s

FORTIO_POD=$(kubectl get pod -l app=fortio -o jsonpath='{.items[0].metadata.name}')
echo "Fortio pod: $FORTIO_POD"
```

**Commands:**

```bash
# Baseline: 1 concurrent connection — expect all 200s
kubectl exec "$FORTIO_POD" -c fortio -- \
  /usr/bin/fortio load -c 1 -qps 0 -n 20 -loglevel warning \
  http://httpbin:8000/get
```

**Expected Output:**

```text
Code 200 : 20 (100.0%)
```

**Commands:**

```bash
# 3 concurrent connections — expect some 503s (circuit breaker tripping)
kubectl exec "$FORTIO_POD" -c fortio -- \
  /usr/bin/fortio load -c 3 -qps 0 -n 30 -loglevel warning \
  http://httpbin:8000/get
```

**Expected Output:**

```text
Code 200 : 10 (33.3%)
Code 503 : 20 (66.7%)
```

(Exact percentages vary; the key is that 503s appear.)

### Exercise 3.3 — Confirm overflow in Envoy stats

**Commands:**

```bash
kubectl exec "$FORTIO_POD" -c istio-proxy -- \
  pilot-agent request GET stats | grep overflow
```

**Expected Output:**

```text
cluster.outbound|8000|v1|httpbin.default.svc.cluster.local;.upstream_rq_pending_overflow: <N>
```

Where `<N>` is a positive number.

**Questions:**

- What response flag appears in the access log for overflowed requests?
- How would you distinguish circuit-breaker overflow from application-level 503s?

---

## Part 4 — Outlier Detection

### Exercise 4.1 — Trigger endpoint ejection

**Task:** With the existing DestinationRule (which has `consecutive5xxErrors: 1`), send
a request to a path that returns 500 and then verify the endpoint is ejected.

**Commands:**

```bash
# Send a request that returns 500 to trigger outlier detection
kubectl exec deploy/sleep -- curl -s -o /dev/null -w "%{http_code}\n" \
  http://httpbin:8000/status/500

# Check endpoint health from the sleep sidecar
istioctl proxy-config endpoint deploy/sleep \
  --cluster "outbound|8000|v1|httpbin.default.svc.cluster.local"
```

**Expected Output after triggering outlier detection:**

```text
ENDPOINT             STATUS      OUTLIER CHECK     CLUSTER
10.244.x.x:8080      HEALTHY     FAILED            outbound|8000|v1|httpbin.default.svc.cluster.local
```

> **Note:** In Istio 1.31 the STATUS column reflects the EDS health status (`HEALTHY` = control
> plane reports the host healthy). The OUTLIER CHECK column shows `FAILED` when the endpoint
> has been flagged or ejected by outlier detection. The endpoint is effectively removed from
> the load-balancing pool while `OUTLIER CHECK` is `FAILED`.

**Commands:**

```bash
# After baseEjectionTime (3m), the endpoint returns to healthy
# To speed up: reduce baseEjectionTime to 10s and re-apply
kubectl patch destinationrule httpbin -n default --type=merge \
  -p '{"spec":{"trafficPolicy":{"outlierDetection":{"baseEjectionTime":"10s"}}}}'

# Wait 10 seconds then recheck
sleep 10
istioctl proxy-config endpoint deploy/sleep \
  --cluster "outbound|8000|v1|httpbin.default.svc.cluster.local"
```

---

## Challenge Exercise

**Scenario:** Configure `ratings` for a production-safe resilience policy:

1. VirtualService: 3-second overall timeout, 2 retry attempts on `gateway-error`, 1-second
   per-try timeout.
2. DestinationRule: `LEAST_REQUEST` load balancing; connection pool of 100 max TCP
   connections, 50 pending HTTP requests; outlier detection ejecting after 5 consecutive
   5xx errors with a 30-second interval and 60-second base ejection time, max 50% ejected.

**Requirements:**

- Apply both resources.
- Verify the DestinationRule using `istioctl proxy-config cluster`.
- Send a delayed request (`/delay/4`) and confirm the VirtualService timeout triggers.

---

## Exam-Style Tasks

The following tasks assume the cluster state at the end of Part 4: VirtualService `httpbin`
in `default` routes traffic to subset `v1` with no timeout; DestinationRule `httpbin` in
`default` has `maxConnections: 1`, `http1MaxPendingRequests: 1`, `consecutive5xxErrors: 1`,
`baseEjectionTime: 10s` (after the patch in Exercise 4.1); fortio pod deployed in `default`.

### Task 1: Add timeout and retries to a VirtualService (5 pts)

In namespace `default`, update VirtualService `httpbin` to add a 3-second overall timeout
and a retry policy: 2 attempts, 1-second per-try timeout, retryOn `gateway-error`.
Preserve the existing route to subset `v1`.

**Time target:** 5 min

**Docs:** [Request Timeouts](https://istio.io/v1.31/docs/tasks/traffic-management/request-timeouts/) (search: "VirtualService timeout retries")

**Verify**

```bash
kubectl get virtualservice httpbin -n default \
  -o jsonpath='{.spec.http[0].timeout}{"\n"}'
# 3s
kubectl get virtualservice httpbin -n default \
  -o jsonpath='{.spec.http[0].retries.attempts}{"\n"}'
# 2
```

> **Note:** The `maxConnections: 1` from the DestinationRule applied in Exercise 3.1
> can interfere with the timeout curl test. When a retry fires after `perTryTimeout`
> expires, the previous connection is still counted against the pool of 1, causing the
> retry itself to overflow immediately with 503. To confirm the 3-second timeout
> fires correctly with curl, temporarily raise the connection pool limit:
>
> ```bash
> kubectl patch destinationrule httpbin -n default --type=merge \
>   -p '{"spec":{"trafficPolicy":{"connectionPool":{"tcp":{"maxConnections":10},"http":{"http1MaxPendingRequests":10}}}}}'
> kubectl exec deploy/sleep -- \
>   curl -s -w "\nCode: %{http_code}, Time: %{time_total}s\n" -o /dev/null \
>   http://httpbin:8000/delay/5
> # Code: 504, Time: 3.XXXs
> ```

<details>
<summary>Solution</summary>

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin
  namespace: default
spec:
  hosts:
    - httpbin
  http:
    - timeout: 3s
      retries:
        attempts: 2
        perTryTimeout: 1s
        retryOn: "gateway-error"
      route:
        - destination:
            host: httpbin
            subset: v1
EOF
```

</details>

### Task 2: Confirm circuit-breaker overflow with fortio (8 pts)

The DestinationRule `httpbin` in `default` limits TCP to 1 connection and HTTP pending
requests to 1. The fortio pod is already deployed in `default`. Run a load test with
5 concurrent connections and 20 total requests against `http://httpbin:8000/get`. Confirm
that the `upstream_rq_pending_overflow` counter on the fortio sidecar is positive.

**Time target:** 7 min

**Docs:** [Circuit Breaking](https://istio.io/v1.31/docs/tasks/traffic-management/circuit-breaking/) (search: "connectionPool upstream_rq_pending_overflow")

**Verify**

```bash
FORTIO_POD=$(kubectl get pod -l app=fortio -o jsonpath='{.items[0].metadata.name}')
kubectl exec "$FORTIO_POD" -c fortio -- \
  /usr/bin/fortio load -c 5 -qps 0 -n 20 -loglevel warning \
  http://httpbin:8000/get
# Code 503 count > 0 in output
kubectl exec "$FORTIO_POD" -c istio-proxy -- \
  pilot-agent request GET stats | grep pending_overflow
# upstream_rq_pending_overflow: <N>  where N > 0
```

<details>
<summary>Solution</summary>

No resource changes are needed. The DestinationRule `httpbin` already has the strict limits
from Exercise 3.1. Run the fortio load test and read the stats:

```bash
FORTIO_POD=$(kubectl get pod -l app=fortio -o jsonpath='{.items[0].metadata.name}')

kubectl exec "$FORTIO_POD" -c fortio -- \
  /usr/bin/fortio load -c 5 -qps 0 -n 20 -loglevel warning \
  http://httpbin:8000/get

kubectl exec "$FORTIO_POD" -c istio-proxy -- \
  pilot-agent request GET stats | grep pending_overflow
```

The 503 responses have response flag `UO` (upstream overflow) in the access log, not `5xx`
from the application. The `upstream_rq_pending_overflow` counter confirms the circuit
breaker tripped.

</details>

### Task 3: Trigger and confirm endpoint ejection (7 pts)

In namespace `default`, using the `sleep` pod, send a single HTTP request to
`http://httpbin:8000/status/500` to trigger the outlier detection configured in
DestinationRule `httpbin` (`consecutive5xxErrors: 1`). Then verify via `istioctl proxy-config
endpoint` that the httpbin endpoint is ejected.

**Time target:** 7 min

**Docs:** [Circuit Breaking](https://istio.io/v1.31/docs/tasks/traffic-management/circuit-breaking/) (search: "outlierDetection ejected")

**Verify**

```bash
kubectl exec deploy/sleep -- curl -s -o /dev/null -w "%{http_code}\n" \
  http://httpbin:8000/status/500
# 500
istioctl proxy-config endpoint deploy/sleep \
  --cluster "outbound|8000|v1|httpbin.default.svc.cluster.local"
# ENDPOINT  STATUS   OUTLIER CHECK  CLUSTER
# 10.x.x.x  HEALTHY  FAILED         outbound|8000|v1|httpbin.default.svc.cluster.local
```

<details>
<summary>Solution</summary>

```bash
# Step 1: trigger a 500 to satisfy consecutive5xxErrors: 1
kubectl exec deploy/sleep -- curl -s -o /dev/null -w "%{http_code}\n" \
  http://httpbin:8000/status/500

# Step 2: check ejection status
istioctl proxy-config endpoint deploy/sleep \
  --cluster "outbound|8000|v1|httpbin.default.svc.cluster.local"
```

`OUTLIER CHECK: FAILED` means the endpoint has been ejected by outlier detection. It
returns to the pool after `baseEjectionTime` (currently 10 s after the patch in Exercise
4.1). The `STATUS` column remains `HEALTHY` because that reflects the EDS health from the
control plane, not the runtime ejection state.

</details>

---

## Cleanup

```bash
kubectl delete virtualservice httpbin ratings -n default --ignore-not-found
kubectl delete destinationrule httpbin ratings -n default --ignore-not-found
kubectl delete -f \
  https://raw.githubusercontent.com/istio/istio/release-1.31/samples/httpbin/sample-client/fortio-deploy.yaml \
  --ignore-not-found
```

---

## Summary

In this lab you:

- Configured VirtualService timeouts and triggered `504` on slow upstreams.
- Added retry policies and observed that they do not re-attempt aborts injected by a fault in the same route.
- Applied strict connection pool limits and used fortio to trigger overflow.
- Observed outlier detection ejecting unhealthy endpoints.

## Solutions

<details>
<summary>Challenge Solution</summary>

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings
  namespace: default
spec:
  hosts:
    - ratings
  http:
    - timeout: 3s
      retries:
        attempts: 2
        perTryTimeout: 1s
        retryOn: "gateway-error"
      route:
        - destination:
            host: ratings
            subset: v1
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: ratings
  namespace: default
spec:
  host: ratings
  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 60s
      maxEjectionPercent: 50
  subsets:
    - name: v1
      labels:
        version: v1
```

```bash
istioctl proxy-config cluster deploy/sleep \
  --fqdn ratings.default.svc.cluster.local -o json | grep -E '"lbPolicy"|"maxConnections"'

kubectl exec deploy/sleep -- \
  curl -s -w "\nCode: %{http_code}, Time: %{time_total}s\n" -o /dev/null \
  http://ratings:9080/delay/4
```

Expected: `Code: 504, Time: 3.XXXs`

</details>
