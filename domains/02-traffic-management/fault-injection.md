# Fault Injection

Fault injection is a testing technique that deliberately introduces errors into a service's
traffic path to verify that the calling service handles failures gracefully. Istio injects
faults at the proxy level — no application code changes are required. This makes it easy to
test resilience features (retries, timeouts, fallback logic) against real traffic.

Istio supports two types of faults in a **VirtualService** `HTTPFaultInjection`:

- **Delay** — artificially slow down responses (simulates network latency or slow service).
- **Abort** — immediately return an HTTP error code (simulates service failure).

Both types support a `percentage` field so you can inject faults on a fraction of requests.

## Key Topics

### Delay Faults

A delay fault pauses the response for a fixed duration before forwarding it to the caller.
Use it to test timeout handling and retry behaviour.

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
        delay:
          fixedDelay: 7s          # inject a 7-second delay
          percentage:
            value: 100.0          # inject on 100% of requests
      route:
        - destination:
            host: ratings
            subset: v1
```

**`HTTPFaultInjection.Delay` fields:**

- `fixedDelay` — the duration to delay (e.g., `"7s"`, `"500ms"`)
- `percentage` — a `Percent` object with field `value` (float, 0–100); if omitted, faults
  are injected on 100% of requests

> **Exam tip:** The deprecated `percent` field (integer) has been replaced by
> `percentage.value` (float). Use `percentage.value` in Istio 1.31.

### Abort Faults

An abort fault returns an HTTP error status code immediately, without forwarding the
request to the upstream.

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
          httpStatus: 500         # return HTTP 500 to the caller
          percentage:
            value: 100.0
      route:
        - destination:
            host: ratings
            subset: v1
```

**`HTTPFaultInjection.Abort` fields:**

- `httpStatus` — the HTTP status code to return (e.g., `500`, `503`, `404`)
- `grpcStatus` — gRPC status string (alternative to `httpStatus` for gRPC services)
- `percentage` — fraction of requests to abort

### Combining Delay and Abort

You can specify both `delay` and `abort` in a single `fault` block. The delay is applied
first, then the abort is returned:

```yaml
http:
  - fault:
      delay:
        fixedDelay: 2s
        percentage:
          value: 50.0       # delay 50% of requests by 2 seconds
      abort:
        httpStatus: 503
        percentage:
          value: 10.0       # abort 10% of requests with 503
    route:
      - destination:
          host: ratings
          subset: v1
```

### Targeting Specific Users

Combine a `match` condition with a fault to inject errors only for a specific user or
header value. This lets you test one user's experience without affecting everyone:

```yaml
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
  - route:                         # all other users: no fault
      - destination:
          host: ratings
          subset: v1
```

This is the canonical bookinfo fault injection example from the Istio tasks.

### Verifying Fault Injection

**Delay verification** — observe whether the application timeout triggers:

```bash
# In the bookinfo app, log in as "jason" and load the product page
# The ratings section should take ~7 s and then show an error

# Or use curl with a timer:
kubectl exec deploy/sleep -- \
  curl -s -w "\nTotal: %{time_total}s\n" \
  -H "end-user: jason" http://ratings:9080/ratings/1
```

Expected output with a 7-second delay:

```text
{"id":1,"ratings":{"Reviewer1":5,"Reviewer2":4}}
Total: 7.021s
```

**Abort verification:**

```bash
kubectl exec deploy/sleep -- curl -s -o /dev/null -w "%{http_code}" http://ratings:9080/ratings/1
```

Expected output: `500`

**Check access logs** to confirm the fault is applied by the proxy (not the application):

```bash
kubectl logs deploy/ratings -c istio-proxy | tail -10
```

Look for `fault_filter_abort` or `fault_filter_delay` in the access log fields (requires
access log format with `%RESPONSE_FLAGS%`).

### Removing Fault Injection

Fault injection rules exist in the VirtualService. To remove a fault, delete the `fault`
block and re-apply:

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

Or delete the VirtualService entirely if no routing rules are needed:

```bash
kubectl delete virtualservice ratings
```

## Minimal Example

Inject a 7-second delay on 100% of requests to `ratings` and confirm it is applied by
the caller's sidecar:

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
        delay:
          fixedDelay: 7s
          percentage:
            value: 100.0
      route:
        - destination:
            host: ratings
            subset: v1
```

```bash
kubectl exec deploy/sleep -- \
  curl -s -w "\nTime: %{time_total}s\n" http://ratings:9080/ratings/1
# Output: ...  Time: 7.0XXs
```

The fault is applied by the **caller's sidecar** (here: `sleep`). For a full walkthrough
see [Lab 12 — Fault Injection](../../labs/02-traffic-management/lab-12-fault-injection.md).

## Key Points to Remember

- Faults are applied by the **calling** proxy: the client's sidecar for in-mesh traffic, or
  the ingress gateway for external traffic. The VirtualService is evaluated on the caller
  side, so the destination pod's sidecar never sees a request that was aborted.
- Both `delay` and `abort` are configured under `http[].fault` in a VirtualService.
- Use `percentage.value` (not the deprecated `percent`) in Istio 1.31.
- A `fault` block and a `route` block must both be present — the `route` says where to
  send non-aborted requests.
- Faults can be scoped to specific users with `match.headers`.
- Remove faults by deleting the `fault` block from the VirtualService, not by setting the
  percentage to 0.

## Exam Focus

- **Curriculum:** Traffic management — fault injection with delay and abort.
- **Typical task:** Inject a 7-second delay on all requests to `ratings` in namespace `default`, then confirm that the `reviews` VirtualService with a 2.5-second timeout returns 504.
- **Fastest approach:**
  1. Apply a VirtualService for `ratings` with `fault.delay.fixedDelay: 7s` and `percentage.value: 100.0`.
  2. Measure: `kubectl exec deploy/sleep -- curl -s -w "\nTime: %{time_total}s, Code: %{http_code}\n" -o /dev/null http://ratings:9080/ratings/1`.
  3. To trigger a timeout: set `timeout` on the **calling** service's VirtualService, not on the VirtualService that holds the fault.
- **Find it in the docs:** [Fault Injection](https://istio.io/v1.31/docs/tasks/traffic-management/fault-injection/) (search: "fault injection delay abort")
- **Common traps:**
  - The fault is applied by the **caller's sidecar**, not the destination sidecar.
  - Retries and timeout in the **same** VirtualService route as the fault do **not** fire on injected faults — the fault filter runs before the router.
  - To trigger a 504 with fault injection, put the timeout on the **calling** service's VirtualService, not on the VirtualService that holds the fault.
  - Use `percentage.value` (float, e.g. `100.0`), not the deprecated `percent` (integer).
  - Both a `fault` block and a `route` block are required in the same HTTP rule.

## Study Resources

- [Istio 1.31 — Fault Injection task](https://istio.io/v1.31/docs/tasks/traffic-management/fault-injection/)
- [VirtualService API reference — HTTPFaultInjection](https://istio.io/v1.31/docs/reference/config/networking/virtual-service/#HTTPFaultInjection)

## Hands-On Practice

- [Lab 12 — Fault Injection](../../labs/02-traffic-management/lab-12-fault-injection.md)
