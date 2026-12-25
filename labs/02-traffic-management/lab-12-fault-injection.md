# Lab 12 — Fault Injection

## Objectives

By the end of this lab you will be able to:

1. Inject a delay fault on 100% of requests to a service and measure the impact.
2. Inject an abort fault (HTTP 500) on a subset of requests.
3. Target fault injection at a specific user using HTTP header matching.
4. Combine a fault with a VirtualService timeout to observe the interaction.
5. Remove fault injection and restore normal traffic.

## Prerequisites

- Istio 1.31.x installed on the `ica` cluster (Kubernetes 1.36).
- Bookinfo sample deployed with sidecar injection (run the commands below if not done).
- `kubectl`, `istioctl`, and `curl` available.

```bash
kubectl apply -f istio-1.31.6/samples/bookinfo/platform/kube/bookinfo.yaml
kubectl apply -f istio-1.31.6/samples/bookinfo/networking/destination-rule-all.yaml
```

## Estimated Time

40 minutes

---

## Part 1 — Delay Fault (100%)

### Exercise 1.1 — Inject a 7-second delay on the ratings service

**Task:** Create a VirtualService that injects a 7-second delay on 100% of requests
to the `ratings` service.

**Commands:**

```bash
kubectl apply -f - <<EOF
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
          fixedDelay: 7s
          percentage:
            value: 100.0
      route:
        - destination:
            host: ratings
            subset: v1
EOF
```

### Exercise 1.2 — Measure the delay

**Commands:**

```bash
# Time a request to ratings — it should take ~7 seconds
kubectl exec deploy/sleep -- \
  curl -s -w "\nCode: %{http_code}, Time: %{time_total}s\n" \
  http://ratings:9080/ratings/1
```

**Expected Output:**

```text
{"id":1,"ratings":{"Reviewer1":5,"Reviewer2":4}}
Code: 200, Time: 7.0XXs
```

The request still succeeds (200) — the delay is added before the response, not in place
of it.

**Commands:**

```bash
# Check the proxy-config to confirm the fault filter is present
# Note: the bookinfo ratings deployment is named ratings-v1
istioctl proxy-config listener deploy/ratings-v1 | grep -i fault || \
  istioctl proxy-config route deploy/sleep --name "9080" -o json | grep fixedDelay
```

**Questions:**

- Which pod's sidecar applies the delay — the `sleep` (caller) sidecar or the `ratings`
  (destination) sidecar?
- If `productpage` has a 1-second timeout on `ratings`, what HTTP status would
  `productpage` return when ratings is delayed by 7 seconds?

---

## Part 2 — Abort Fault

### Exercise 2.1 — Inject HTTP 500 on 100% of requests

**Task:** Replace the delay with an abort fault that returns `500` on every request.

**Commands:**

```bash
kubectl apply -f - <<EOF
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
        abort:
          httpStatus: 500
          percentage:
            value: 100.0
      route:
        - destination:
            host: ratings
            subset: v1
EOF
```

### Exercise 2.2 — Verify the abort

**Commands:**

```bash
kubectl exec deploy/sleep -- \
  curl -s -o /dev/null -w "%{http_code}\n" http://ratings:9080/ratings/1
```

**Expected Output:** `500`

**Commands:**

```bash
# Confirm it is the proxy returning 500, not the application
# The response will arrive immediately (no delay) with 500
kubectl exec deploy/sleep -- \
  curl -s -w "\nTime: %{time_total}s, Code: %{http_code}\n" -o /dev/null \
  http://ratings:9080/ratings/1
```

**Expected Output:**

```text
Time: 0.00Xs, Code: 500
```

The near-zero response time confirms Envoy returns the fault immediately without
connecting to the application.

---

## Part 3 — Partial Fault Injection

### Exercise 3.1 — Inject 500 on 50% of requests

**Task:** Inject an abort on only 50% of requests to simulate an intermittent failure.

**Commands:**

```bash
kubectl apply -f - <<EOF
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
        abort:
          httpStatus: 500
          percentage:
            value: 50.0
      route:
        - destination:
            host: ratings
            subset: v1
EOF
```

**Commands:**

```bash
# Run 20 requests and count 500 responses
kubectl exec deploy/sleep -- \
  sh -c 'for i in $(seq 1 20); do \
    curl -s -o /dev/null -w "%{http_code}\n" http://ratings:9080/ratings/1; \
  done | sort | uniq -c'
```

**Expected Output:**

```text
  10 200
  10 500
```

(Approximately 50/50.)

---

## Part 4 — Header-Based Fault Injection

### Exercise 4.1 — Inject a delay only for user "jason"

**Task:** Create a VirtualService that injects a 7-second delay only when the
`end-user: jason` header is present, and routes all other users normally.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings
  namespace: default
spec:
  hosts:
    - ratings
  http:
    - match:
        - headers:
            end-user:
              exact: jason
      fault:
        delay:
          fixedDelay: 7s
          percentage:
            value: 100.0
      route:
        - destination:
            host: ratings
            subset: v1
    - route:
        - destination:
            host: ratings
            subset: v1
EOF
```

**Commands:**

```bash
# Normal user — fast response
kubectl exec deploy/sleep -- \
  curl -s -w "\nTime: %{time_total}s, Code: %{http_code}\n" -o /dev/null \
  http://ratings:9080/ratings/1

# User jason — 7-second delay
kubectl exec deploy/sleep -- \
  curl -s -w "\nTime: %{time_total}s, Code: %{http_code}\n" -o /dev/null \
  -H "end-user: jason" http://ratings:9080/ratings/1
```

**Expected Output:**

```text
Time: 0.0XXs, Code: 200

Time: 7.0XXs, Code: 200
```

**Questions:**

- How could you use this pattern to test the resilience of `reviews` without affecting
  other services or users?

---

## Part 5 — Fault Injection with Timeout Interaction

### Exercise 5.1 — Observe timeout interaction through a calling service

**Task:** Demonstrate that a VirtualService `timeout` on the *calling* service fires when
the upstream is delayed by fault injection. Keep the 7-second delay for user "jason" on
`ratings` and add a 2.5-second timeout to the `reviews` VirtualService (routing to
`reviews-v3`, which calls `ratings`).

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
    - timeout: 2.5s
      route:
        - destination:
            host: reviews
            subset: v3
EOF
```

**Commands:**

```bash
# Normal user calling reviews-v3 (which calls ratings): ratings is NOT delayed
kubectl exec deploy/sleep -- \
  curl -s -w "\nTime: %{time_total}s, Code: %{http_code}\n" -o /dev/null \
  http://reviews:9080/reviews/1

# User jason: reviews sidecar applies the 7s ratings delay, reviews VS timeout fires
kubectl exec deploy/sleep -- \
  curl -s -w "\nTime: %{time_total}s, Code: %{http_code}\n" -o /dev/null \
  -H "end-user: jason" http://reviews:9080/reviews/1
```

**Expected Output:**

```text
Time: 0.0XXs, Code: 200

Time: 2.5XXs, Code: 504
```

The 504 is returned by the *sleep* sidecar after the reviews timeout fires. The reviews
service was waiting for `ratings`, which is delayed 7 seconds for user jason.

> **Exam tip:** The VirtualService `timeout` applies to the upstream response time starting
> *after* any injected delay completes when both are in the same HTTP route. To trigger a
> 504 from fault injection, configure the timeout on the **calling** service's VirtualService
> (here: `reviews`), not on the same VirtualService that holds the fault (here: `ratings`).
> This matches the classic bookinfo scenario where `productpage`'s hardcoded 1 s timeout
> fires because `reviews` is waiting for the delayed `ratings` service.

---

## Part 6 — Remove Fault Injection

### Exercise 6.1 — Restore normal traffic

**Task:** Remove all faults from the `ratings` VirtualService.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings
  namespace: default
spec:
  hosts:
    - ratings
  http:
    - route:
        - destination:
            host: ratings
            subset: v1
EOF
```

**Commands:**

```bash
# Confirm normal fast response
kubectl exec deploy/sleep -- \
  curl -s -w "\nTime: %{time_total}s, Code: %{http_code}\n" -o /dev/null \
  http://ratings:9080/ratings/1
```

**Expected Output:** `Code: 200`, time under 1 second.

---

## Challenge Exercise

**Scenario:** A teammate wants to test a service's error handling. They plan to make 20%
of requests to `ratings` fail with `HTTP 503`, and expect retries to hide most of those
failures from the client. Check whether their plan works.

**Requirements:**

- In a single VirtualService for `ratings`, inject an `abort` fault (`503`, 20%) and
  configure a 5-second `timeout` and 2 `retries` on `5xx`.
- Send 40 requests from `sleep` and count the visible `503` responses.
- Explain the result: do the retries reduce the failure rate?

**Hints:**

- If retries re-attempted each injected abort, the failure rate would be about
  `0.2^3 = 0.8%`. Compare that with what you measure.
- Think about where the fault filter sits in Envoy's HTTP filter chain relative to the
  router, which is the component that performs retries.

---

## Exam-Style Tasks

### Task 1: Inject a fixed delay on ratings (4 pts)

Inject a `fixedDelay` of `5s` on **100%** of requests to the `ratings` service in namespace `default`, routing to subset `v1`. Verify with a timed curl request that the response takes at least 5 seconds and returns 200.

**Time target:** 5 min

**Docs:** [Fault Injection](https://istio.io/v1.31/docs/tasks/traffic-management/fault-injection/) (search: "fault injection delay")

**Verify**

```bash
kubectl exec deploy/sleep -- \
  curl -s -w "\nTime: %{time_total}s, Code: %{http_code}\n" -o /dev/null \
  http://ratings:9080/ratings/1
# Expected: Time: 5.XXs, Code: 200
```

<details><summary>Solution</summary>

```bash
kubectl apply -f - <<'EOF'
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
          fixedDelay: 5s
          percentage:
            value: 100.0
      route:
        - destination:
            host: ratings
            subset: v1
EOF
```

The delay is applied by the **caller's sidecar** (here: `sleep`). The destination pod never sees a delayed request; the fault is entirely local to the calling proxy.

</details>

---

### Task 2: Inject a partial abort fault on ratings (4 pts)

Replace any existing fault on `ratings` with an HTTP `503` abort on **25%** of requests (routing to subset `v1`). Send 20 requests and confirm that approximately 5 return 503.

**Time target:** 5 min

**Docs:** [Fault Injection](https://istio.io/v1.31/docs/tasks/traffic-management/fault-injection/) (search: "fault injection abort")

**Verify**

```bash
kubectl exec deploy/sleep -- \
  sh -c 'for i in $(seq 1 20); do \
    curl -s -o /dev/null -w "%{http_code}\n" http://ratings:9080/ratings/1; \
  done | sort | uniq -c'
# Expected: roughly 5 × 503 and 15 × 200
```

<details><summary>Solution</summary>

```bash
kubectl apply -f - <<'EOF'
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
        abort:
          httpStatus: 503
          percentage:
            value: 25.0
      route:
        - destination:
            host: ratings
            subset: v1
EOF
```

</details>

---

### Task 3: Trigger a timeout via fault injection on a downstream service (5 pts)

Remove all faults from `ratings` (restore plain routing to subset `v1`). Then inject a `fixedDelay` of `7s` on 100% of requests to `details` (subset `v1`). Create a VirtualService for `productpage` routing to host `productpage` with a `timeout: 2s`. Verify that a request to `productpage:9080/productpage` returns 504 in approximately 2 seconds.

**Time target:** 7 min

**Docs:** [Fault Injection](https://istio.io/v1.31/docs/tasks/traffic-management/fault-injection/) (search: "fault injection timeout calling service")

**Verify**

```bash
kubectl exec deploy/sleep -- \
  curl -s -w "\nTime: %{time_total}s, Code: %{http_code}\n" -o /dev/null \
  http://productpage:9080/productpage
# Expected: Time: ~2.XXs, Code: 504
```

<details><summary>Solution</summary>

```bash
# Step 1: restore clean routing on ratings
kubectl apply -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings
  namespace: default
spec:
  hosts:
    - ratings
  http:
    - route:
        - destination:
            host: ratings
            subset: v1
EOF

# Step 2: inject 7-second delay on details
kubectl apply -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: details
  namespace: default
spec:
  hosts:
    - details
  http:
    - fault:
        delay:
          fixedDelay: 7s
          percentage:
            value: 100.0
      route:
        - destination:
            host: details
            subset: v1
EOF

# Step 3: add 2-second timeout on productpage
kubectl apply -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: productpage
  namespace: default
spec:
  hosts:
    - productpage
  http:
    - timeout: 2s
      route:
        - destination:
            host: productpage
EOF
```

The 504 is returned because `productpage` calls `details` (delayed 7 seconds) and the `productpage` VirtualService timeout fires after 2 seconds. This works because the timeout is on the **calling** service's VirtualService (`productpage`), not on the same route that holds the fault (`details`). Placing both the fault and the timeout in the same route would not trigger the 504 — the fault filter runs before the router, so the router's timeout measures only the upstream response time after the delay completes.

</details>

---

## Cleanup

```bash
kubectl delete virtualservice ratings reviews details -n default --ignore-not-found
kubectl delete destinationrule --all -n default --ignore-not-found
kubectl delete -f istio-1.31.6/samples/bookinfo/platform/kube/bookinfo.yaml --ignore-not-found
```

---

## Summary

In this lab you:

- Injected a fixed delay fault and measured the response time.
- Injected an HTTP abort fault and confirmed the near-zero response time from Envoy.
- Applied partial (50%) fault injection to simulate intermittent failures.
- Scoped fault injection to a specific user using header matching.
- Learned that a timeout only fires when it is set on the calling service's VirtualService, not on the route that injects the delay.
- Removed faults and restored normal service behaviour.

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
    - fault:
        abort:
          httpStatus: 503
          percentage:
            value: 20.0
      retries:
        attempts: 2
        perTryTimeout: 2s
        retryOn: "5xx"
      timeout: 5s
      route:
        - destination:
            host: ratings
            subset: v1
```

```bash
kubectl exec deploy/sleep -- \
  sh -c 'for i in $(seq 1 40); do \
    curl -s -o /dev/null -w "%{http_code}\n" http://ratings:9080/ratings/1; \
  done | sort | uniq -c'
```

Expected: roughly 20% visible `503`s, for example:

```text
     33 200
      7 503
```

**Explanation:** The retries do not help. Envoy's fault filter runs before the router in
the HTTP filter chain, so an injected abort is a local reply that never reaches the
router, and only the router performs retries (and enforces `timeout`). The same applies to
an injected `delay` with a shorter `timeout` in the same route: the request waits for the
full delay and then succeeds. To exercise retries or timeouts against a fault, put the
fault on the callee's VirtualService and the retries or timeout on the caller's, as in
Part 5.

</details>
