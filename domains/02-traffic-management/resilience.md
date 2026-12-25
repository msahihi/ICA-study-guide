# Resilience

Resilience features protect your application from cascading failures caused by slow or
unavailable upstream services. Istio implements resilience at the proxy level — your
application code gets retry and timeout behaviour automatically without code changes.

This topic covers:

- **Timeouts** — abort requests that take too long.
- **Retries** — automatically re-send failed requests.
- **Circuit breaking** — stop sending requests to unhealthy endpoints.
- **Locality-aware load balancing / failover** — prefer nearby endpoints; redirect traffic
  when they fail.

Timeouts and retries are configured in a **VirtualService**. Circuit breaking uses
**DestinationRule** `connectionPool` and `outlierDetection`.

## Key Topics

### Timeouts

A **timeout** sets the maximum time the proxy waits for a response from the upstream. If
the upstream does not respond in time, the proxy returns `504 Gateway Timeout` to the
caller.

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
    - timeout: 5s          # wait at most 5 seconds for a response
      route:
        - destination:
            host: ratings
            subset: v1
```

The timeout value is a duration string such as `"5s"`, `"500ms"`, or `"1m"`.

> **Exam tip:** When an upstream service is intentionally slow (e.g., due to fault
> injection), adding a VirtualService timeout is the fastest way to make the caller
> return quickly. Set the timeout value lower than the delay, on the **calling**
> service's VirtualService, to trigger a 504. A `timeout` in the same route as the
> `fault.delay` does not fire, because the fault filter delays the request before the
> router starts the timeout; for the same reason, `retries` in that route do not
> re-attempt injected aborts.

### Retries

A **retry** policy re-sends failed requests automatically. Configure it with the `retries`
field in an `HTTPRoute`:

```yaml
http:
  - retries:
      attempts: 3              # maximum total attempts (including the first)
      perTryTimeout: 2s        # timeout per individual attempt
      retryOn: "gateway-error,connect-failure,retriable-4xx"
    route:
      - destination:
          host: ratings
```

**`HTTPRetry` fields:**

- `attempts` — total number of attempts (required)
- `perTryTimeout` — timeout for each individual attempt
- `retryOn` — comma-separated list of Envoy retry conditions:
  - `5xx` — retry on any 5xx response
  - `gateway-error` — retry on 502, 503, 504
  - `connect-failure` — retry on upstream connection failure
  - `retriable-4xx` — retry on 409 (Conflict)
  - `reset` — retry on upstream reset (stream was reset before sending a response)
- `retryIgnorePreviousHosts` — do not retry on a host that was already tried (requires
  multiple healthy endpoints)

> **Important:** Retries interact with timeouts. If the top-level `timeout` is 5 s and
> `perTryTimeout` is 2 s, the proxy retries until the top-level timeout is exhausted.
> Setting `perTryTimeout` without a top-level `timeout` can result in many slow attempts.

### Circuit Breaking

Istio's circuit breaker is implemented via two DestinationRule policies:

1. **Connection pool limits** (`connectionPool`) — limit concurrent requests/connections.
   When exceeded, the proxy immediately returns `503 UO` (upstream overflow) without
   connecting to the upstream.
2. **Outlier detection** (`outlierDetection`) — monitor upstream responses and eject
   endpoints that return too many errors.

Together these patterns prevent a failing service from consuming all available resources.

**Connection pool example (circuit breaker thresholds):**

```yaml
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
```

This aggressive configuration is used in load-testing (fortio) demos to reliably trigger
the circuit breaker with just a few concurrent requests.

### Testing Circuit Breaking with fortio

[fortio](https://fortio.org/) is a load-testing tool shipped in the Istio samples. Use it
to send concurrent requests and observe overflow:

```bash
# Deploy fortio in the default namespace
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.31/samples/httpbin/sample-client/fortio-deploy.yaml

# Run a load test: 20 concurrent connections, 200 total requests
FORTIO_POD=$(kubectl get pod -l app=fortio -o jsonpath='{.items[0].metadata.name}')
kubectl exec "$FORTIO_POD" -c fortio -- \
  /usr/bin/fortio load -c 20 -qps 0 -n 200 -loglevel warning \
  http://httpbin:8000/get
```

Examine the output for the `Code 503` count — a high percentage of 503s confirms the
circuit breaker is tripping:

```text
Code 200 : 45 (22.5%)
Code 503 : 155 (77.5%)
```

Check the `upstream_rq_pending_overflow` metric on the sidecar:

```bash
kubectl exec "$FORTIO_POD" -c istio-proxy -- \
  pilot-agent request GET stats | grep overflow
```

### Outlier Detection

Outlier detection is Istio's passive health checker. It watches upstream responses and
removes ("ejects") endpoints that are returning too many errors.

```yaml
trafficPolicy:
  outlierDetection:
    consecutive5xxErrors: 5     # eject after 5 consecutive 5xx errors
    consecutiveGatewayErrors: 5 # eject after 5 consecutive 502/503/504
    interval: 10s               # analysis window
    baseEjectionTime: 30s       # minimum ejection duration
    maxEjectionPercent: 100     # allow all endpoints to be ejected
    minHealthPercent: 0         # keep ejecting even when few healthy
```

Ejected endpoints are marked `EJECTED` and not sent traffic until `baseEjectionTime`
(multiplied by the number of times that endpoint has been ejected) has elapsed.

Verify ejected endpoints:

```bash
istioctl proxy-config endpoint deploy/sleep \
  --cluster "outbound|8000||httpbin.default.svc.cluster.local"
```

Look for `EJECTED` in the `STATUS` column.

### Locality Failover

Locality-aware load balancing routes traffic to the closest endpoints and fails over
to other regions when local endpoints are unhealthy. It requires outlier detection to
be configured — failover only triggers when the local region's endpoints are ejected.

```yaml
trafficPolicy:
  loadBalancer:
    localityLbSetting:
      enabled: true
      failover:
        - from: us-east1          # when us-east1 is unhealthy
          to: us-west1            # send traffic to us-west1
  outlierDetection:
    consecutive5xxErrors: 1
    interval: 1s
    baseEjectionTime: 1m
```

> **Note for exam:** Locality failover is a DestinationRule + OutlierDetection concern.
> The ICA exam covers the concept; hands-on tasks are more likely to involve basic
> timeouts, retries, and circuit breaking.

## Minimal Example

Add a 3-second timeout and 2 retries on `connect-failure` or `gateway-error` to the
`details` service:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: details
  namespace: default
spec:
  hosts:
    - details
  http:
    - timeout: 3s
      retries:
        attempts: 2
        perTryTimeout: 1s
        retryOn: "connect-failure,gateway-error"
      route:
        - destination:
            host: details
            subset: v1
```

See [Lab 11 — Resilience](../../labs/02-traffic-management/lab-11-resilience.md) for
circuit-breaking and outlier-detection walkthroughs.

## Key Points to Remember

- Timeouts and retries live in **VirtualService** (`http[].timeout`, `http[].retries`).
- Circuit breaking lives in **DestinationRule** (`trafficPolicy.connectionPool`,
  `trafficPolicy.outlierDetection`).
- `perTryTimeout` applies per attempt; the top-level `timeout` is a hard wall.
- `maxEjectionPercent: 100` allows all endpoints to be ejected — needed for single-instance
  services in lab scenarios.
- Locality failover requires `outlierDetection` — without it, failover never triggers.
- Use `istioctl proxy-config endpoint` to check whether endpoints are ejected.

## Exam Focus

- **Curriculum:** Traffic Management — configure request timeouts; configure retries; set up circuit breaking with `connectionPool` and `outlierDetection`.
- **Typical task:** The `ratings` service in namespace `default` is slow. Apply a 3-second timeout and 2 retries on `gateway-error` (1-second per-try timeout) to the `ratings` VirtualService so that callers fail fast.
- **Fastest approach:**
  1. `kubectl apply` a VirtualService: `timeout: 3s`, `retries.attempts: 2`, `retries.perTryTimeout: 1s`, `retries.retryOn: "gateway-error"`.
  2. For circuit breaking: `kubectl apply` a DestinationRule with `trafficPolicy.connectionPool` limits and `trafficPolicy.outlierDetection`.
  3. Verify timeout: `kubectl exec deploy/sleep -- curl -s -w "\n%{http_code}" -o /dev/null http://ratings:9080/delay/5` → 504.
  4. Verify circuit breaker overflow stat: `kubectl exec <fortio-pod> -c istio-proxy -- pilot-agent request GET stats | grep pending_overflow`.
- **Find it in the docs:** [Request Timeouts](https://istio.io/v1.31/docs/tasks/traffic-management/request-timeouts/) (search: "VirtualService timeout"). For circuit breaking: [Circuit Breaking](https://istio.io/v1.31/docs/tasks/traffic-management/circuit-breaking/) (search: "connectionPool").
- **Common traps:**
  - Fault injection in the same route as `timeout`/`retries` — the fault filter fires before the router; timeout and retries do not apply to injected faults.
  - `perTryTimeout` × `attempts` can exceed the top-level `timeout`; the top-level timeout wins and cuts off the last attempt mid-flight.
  - Circuit-breaker overflow returns 503 with response flag `UO` (not from the application); check `upstream_rq_pending_overflow` to distinguish it from application-level 503s.
  - `maxEjectionPercent` defaults to 10% — with a single-instance service set it to 100, otherwise the endpoint is never ejected.
  - Per-cluster stats (such as `upstream_rq_pending_overflow` broken out by cluster) require `proxyStatsMatcher` in the mesh config; without it the stat exists but is aggregated only.

## Study Resources

- [Istio 1.31 — Request Timeouts task](https://istio.io/v1.31/docs/tasks/traffic-management/request-timeouts/)
- [Istio 1.31 — Circuit Breaking task](https://istio.io/v1.31/docs/tasks/traffic-management/circuit-breaking/)
- [Istio 1.31 — Locality Load Balancing failover](https://istio.io/v1.31/docs/tasks/traffic-management/locality-load-balancing/failover/)
- [DestinationRule API reference](https://istio.io/v1.31/docs/reference/config/networking/destination-rule/)
- [VirtualService API reference](https://istio.io/v1.31/docs/reference/config/networking/virtual-service/)

## Hands-On Practice

- [Lab 11 — Resilience](../../labs/02-traffic-management/lab-11-resilience.md)
