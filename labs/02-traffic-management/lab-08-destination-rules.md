# Lab 08 — DestinationRules

## Objectives

By the end of this lab you will be able to:

1. Create a DestinationRule with subsets and verify subset routing.
2. Configure load balancing policies (ROUND_ROBIN, LEAST_REQUEST, consistent hash).
3. Set connection pool limits and trigger upstream overflow.
4. Configure outlier detection and observe endpoint ejection.
5. Apply per-port TLS settings in a DestinationRule.

## Prerequisites

- Istio 1.31.x installed on the `ica` cluster (Kubernetes 1.36).
- Bookinfo and httpbin samples deployed with sidecar injection.
- `kubectl`, `istioctl`, and `curl` available.

## Estimated Time

35 minutes

---

## Part 1 — Subsets and Subset Routing

### Exercise 1.1 — Create a DestinationRule with subsets

**Task:** Create a DestinationRule for `reviews` with three subsets.

**Commands:**

```bash
kubectl apply -f - <<EOF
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
EOF
```

### Exercise 1.2 — Route to a specific subset

**Task:** Send all reviews traffic to v2 using a VirtualService.

**Commands:**

```bash
kubectl apply -f - <<EOF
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
            subset: v2
EOF
```

**Commands:**

```bash
# Verify — all responses should include ratings (v2 has black star ratings)
for i in $(seq 1 5); do
  kubectl exec deploy/sleep -- curl -s http://reviews:9080/reviews/1 | grep -c '"color"'
done
```

**Expected Output:** Each iteration should print `1` (ratings found in response).

**Commands:**

```bash
# Inspect the cluster config for the reviews subsets
istioctl proxy-config cluster deploy/sleep \
  --fqdn reviews.default.svc.cluster.local
```

**Questions:**

- What happens to traffic if you delete the VirtualService but keep the DestinationRule?
- What response do you get if the VirtualService references a subset that does not exist
  in the DestinationRule?

---

## Part 2 — Load Balancing Policies

### Exercise 2.1 — Set LEAST_REQUEST load balancing

**Task:** Update the `reviews` DestinationRule to use `LEAST_REQUEST`.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
  namespace: default
spec:
  host: reviews
  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST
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
EOF
```

**Commands:**

```bash
# Check that the DestinationRule applied
istioctl proxy-config cluster deploy/sleep \
  --fqdn reviews.default.svc.cluster.local -o json | grep lbPolicy
```

**Expected Output:**

```text
        "lbPolicy": "LEAST_REQUEST",
        "lbPolicy": "LEAST_REQUEST",
        "lbPolicy": "LEAST_REQUEST",
        "lbPolicy": "LEAST_REQUEST",
```

(One entry per cluster variant: base cluster plus v1, v2, v3 subsets.)

### Exercise 2.2 — Consistent-hash load balancing

**Task:** Configure `httpbin` with consistent-hash load balancing based on the `x-user`
request header.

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
    loadBalancer:
      consistentHash:
        httpHeaderName: "x-user"
EOF
```

**Commands:**

```bash
# Requests with the same x-user header should land on the same upstream pod
kubectl exec deploy/sleep -- curl -s -H "x-user: alice" http://httpbin:8000/headers
kubectl exec deploy/sleep -- curl -s -H "x-user: alice" http://httpbin:8000/headers
```

**Questions:**

- With only one `httpbin` replica, what does consistent-hash do?
- What other hash input methods does Istio support (instead of `httpHeaderName`)?

---

## Part 3 — Connection Pool and Overflow

### Exercise 3.1 — Apply strict connection pool limits

**Task:** Limit `httpbin` to 1 TCP connection and 1 pending HTTP request to make the
circuit breaker easy to trigger.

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
EOF
```

### Exercise 3.2 — Trigger overflow with concurrent requests

**Task:** Send 5 concurrent requests to `httpbin` and observe overflow responses.

**Commands:**

```bash
# Run 5 parallel requests
kubectl exec deploy/sleep -- \
  sh -c 'for i in 1 2 3 4 5; do curl -s -o /dev/null -w "%{http_code}\n" http://httpbin:8000/delay/1 & done; wait'
```

**Expected Output:** A mix of `200` and `503` responses.

**Commands:**

```bash
# Check the circuit breaker limit and request counters on the sleep sidecar
# (per-cluster stats such as upstream_rq_pending_overflow are only emitted for pods
# with a proxyStatsMatcher annotation, which the sleep sample does not have; the
# fortio sample in Lab 11 has it, so Lab 11 reads the overflow counter directly)
kubectl exec deploy/sleep -c istio-proxy -- curl -s localhost:15000/clusters \
  | grep "httpbin.*max_pending_requests\|httpbin.*rq_total"
```

**Expected Output:**

```text
outbound|8000||httpbin.default.svc.cluster.local::default_priority::max_pending_requests::1
outbound|8000||httpbin.default.svc.cluster.local::10.244.x.x:8080::rq_total::<N>
```

The `max_pending_requests::1` confirms the connection pool limit is applied.
The 503 responses from the concurrent request test confirm overflow is occurring
(Envoy response flag `UO` = UpstreamOverflow).

**Questions:**

- What HTTP status code does the Envoy proxy return when a request is overflowed?
- What is the difference between `upstream_rq_pending_overflow` and
  `upstream_cx_overflow` in the Envoy stats?

---

## Part 4 — Outlier Detection

### Exercise 4.1 — Observe endpoint ejection

**Task:** With the outlier detection from Exercise 3.1 still in place, verify that the
`httpbin` endpoint can be ejected.

**Commands:**

```bash
# Check the current health status of httpbin endpoints as seen from sleep
istioctl proxy-config endpoint deploy/sleep \
  --cluster "outbound|8000||httpbin.default.svc.cluster.local"
```

**Expected Output (before ejection):**

```text
ENDPOINT             STATUS      OUTLIER CHECK     CLUSTER
10.244.x.x:8080      HEALTHY     OK                outbound|8000||httpbin...
```

**Commands:**

```bash
# Force an ejection by sending requests to a path that returns 500
kubectl exec deploy/sleep -- \
  sh -c 'for i in $(seq 1 10); do curl -s -o /dev/null http://httpbin:8000/status/500; done'

# Re-check endpoint health
istioctl proxy-config endpoint deploy/sleep \
  --cluster "outbound|8000||httpbin.default.svc.cluster.local"
```

**Expected Output (after ejection):**

```text
ENDPOINT             STATUS      OUTLIER CHECK     CLUSTER
10.244.x.x:8080      HEALTHY     FAILED            outbound|8000||httpbin...
```

> **Note:** `STATUS` remains `HEALTHY` (EDS health from the control plane). Ejection
> is shown by `OUTLIER CHECK: FAILED` — Envoy will not route to this endpoint and
> returns `503 no healthy upstream`. Once the `baseEjectionTime` expires the endpoint
> returns to `OK` automatically.

---

## Part 5 — Per-Port TLS Settings

### Exercise 5.1 — Apply subset-level and port-level policies

**Task:** Configure the `ratings` DestinationRule with a global `LEAST_REQUEST` policy
and a subset-specific outlier detection override.

**Commands:**

```bash
kubectl apply -f - <<EOF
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
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
      trafficPolicy:
        outlierDetection:
          consecutive5xxErrors: 2  # stricter for v2
          interval: 5s
          baseEjectionTime: 60s
EOF
```

**Commands:**

```bash
# Verify the subset-level policy is present
kubectl get destinationrule ratings -n default -o jsonpath='{.spec.subsets[1].trafficPolicy}'
```

---

## Challenge Exercise

**Scenario:** Configure `details` service with:

- Three subsets: v1, v2, v3
- Global policy: `RANDOM` load balancing
- Port-level policy: for port 9080, use `ROUND_ROBIN`
- Outlier detection: eject after 3 gateway errors, 20 s interval, 2-minute base ejection
  time, max 50% of endpoints ejected

**Requirements:**

- Apply the DestinationRule.
- Verify the port-level policy using `istioctl proxy-config cluster`.

**Hints:**

- Use `trafficPolicy.portLevelSettings` with a single entry for port 9080.
- `istioctl proxy-config cluster` with `--port 9080` filters results.

---

## Exam-Style Tasks

### Task 1: Create a DestinationRule with circuit-breaker limits (5 pts)

In namespace `default`, create a DestinationRule named `details` for the `details` service
with subsets `v1` (label `version: v1`) and `v2` (label `version: v2`), global `RANDOM`
load balancing, and a connection pool of `maxConnections: 10` (TCP) and
`http1MaxPendingRequests: 10` (HTTP).

**Time target:** 5 min

**Docs:** [DestinationRule reference](https://istio.io/v1.31/docs/reference/config/networking/destination-rule/) (search: "connectionPool RANDOM")

**Verify:**

```bash
kubectl get destinationrule details -n default \
  -o jsonpath='{.spec.trafficPolicy.connectionPool}'
# Expected: {"http":{"http1MaxPendingRequests":10},"tcp":{"maxConnections":10}}
```

<details><summary>Solution</summary>

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: details
  namespace: default
spec:
  host: details
  trafficPolicy:
    loadBalancer:
      simple: RANDOM
    connectionPool:
      tcp:
        maxConnections: 10
      http:
        http1MaxPendingRequests: 10
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
EOF
```

</details>

### Task 2: Add per-subset outlier detection (5 pts)

The `ratings` DestinationRule in namespace `default` has subsets `v1` and `v2` with a
global `LEAST_REQUEST` policy and outlier detection. Add a stricter outlier detection
override to subset `v2` only: eject after `2` consecutive 5xx errors, `5s` interval,
`60s` base ejection time. Keep all existing global settings.

**Time target:** 5 min

**Docs:** [DestinationRule reference](https://istio.io/v1.31/docs/reference/config/networking/destination-rule/) (search: "trafficPolicy outlierDetection subset")

**Verify:**

```bash
kubectl get destinationrule ratings -n default \
  -o jsonpath='{.spec.subsets[1].trafficPolicy.outlierDetection}'
# Expected output contains: "consecutive5xxErrors":2
```

<details><summary>Solution</summary>

```bash
kubectl apply -f - <<EOF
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
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
      trafficPolicy:
        outlierDetection:
          consecutive5xxErrors: 2
          interval: 5s
          baseEjectionTime: 60s
EOF
```

</details>

### Task 3: Add a port-level load balancing override (5 pts)

The `reviews` DestinationRule in namespace `default` uses `LEAST_REQUEST` globally with
subsets `v1`, `v2`, and `v3`. Add a port-level policy so that port `9080` uses `ROUND_ROBIN`
instead. Keep the existing global `LEAST_REQUEST` and all subsets.

**Time target:** 5 min

**Docs:** [DestinationRule reference](https://istio.io/v1.31/docs/reference/config/networking/destination-rule/) (search: "portLevelSettings loadBalancer")

**Verify:**

```bash
kubectl get destinationrule reviews -n default \
  -o jsonpath='{.spec.trafficPolicy.portLevelSettings[0].loadBalancer.simple}'
# Expected: ROUND_ROBIN
```

<details><summary>Solution</summary>

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
  namespace: default
spec:
  host: reviews
  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST
    portLevelSettings:
      - port:
          number: 9080
        loadBalancer:
          simple: ROUND_ROBIN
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
EOF
```

</details>

---

## Cleanup

```bash
kubectl delete destinationrule reviews ratings httpbin details -n default --ignore-not-found
kubectl delete virtualservice reviews -n default --ignore-not-found
```

---

## Summary

In this lab you:

- Created DestinationRule subsets and verified subset-based routing.
- Configured LEAST_REQUEST and consistent-hash load balancing.
- Set connection pool limits and triggered upstream overflow.
- Observed endpoint ejection via outlier detection.
- Applied per-subset traffic policy overrides.

## Solutions

<details>
<summary>Challenge Solution</summary>

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: details
  namespace: default
spec:
  host: details
  trafficPolicy:
    loadBalancer:
      simple: RANDOM
    outlierDetection:
      consecutiveGatewayErrors: 3
      interval: 20s
      baseEjectionTime: 2m
      maxEjectionPercent: 50
    portLevelSettings:
      - port:
          number: 9080
        loadBalancer:
          simple: ROUND_ROBIN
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
```

```bash
istioctl proxy-config cluster deploy/sleep \
  --fqdn details.default.svc.cluster.local --port 9080 -o json | grep lbPolicy
```

</details>
