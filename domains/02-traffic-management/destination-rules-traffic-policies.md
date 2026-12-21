# DestinationRules and Traffic Policies

A **DestinationRule** configures policies for traffic *after* a VirtualService has routed
it to a destination host. Where a VirtualService asks "where should this request go?", a
DestinationRule asks "how should it be sent?". Together, the two resources cover the full
request lifecycle.

DestinationRules define:

- **Subsets** — named groups of service pods selected by labels (used as routing targets in
  VirtualServices).
- **Load balancing policy** — ROUND_ROBIN, LEAST_REQUEST, RANDOM, PASSTHROUGH, or
  consistent-hash.
- **Connection pool settings** — limits on connections and pending requests (the basis of
  circuit breaking).
- **Outlier detection** — automatic ejection of unhealthy endpoints.
- **TLS settings** — how the sidecar establishes TLS toward the upstream.

DestinationRules use API version `networking.istio.io/v1` in Istio 1.31.

## Key Topics

### Subsets

A **subset** maps a name (used in VirtualService `destination.subset`) to a set of pod
labels. Without subsets you cannot split traffic by version.

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
  namespace: default
spec:
  host: reviews            # Kubernetes Service name or FQDN
  subsets:
    - name: v1
      labels:
        version: v1        # pod label selector
    - name: v2
      labels:
        version: v2
    - name: v3
      labels:
        version: v3
```

> **Exam tip:** If a VirtualService references a subset that does not exist in a
> DestinationRule, traffic is blackholed. Always create the DestinationRule before (or
> at the same time as) the VirtualService that uses it.

### Load Balancing

Set a simple load balancing algorithm with `trafficPolicy.loadBalancer.simple`:

```yaml
spec:
  host: reviews
  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST
```

**Simple LB algorithms** (`LoadBalancerSettings.SimpleLB`):

- `ROUND_ROBIN` — default
- `LEAST_REQUEST` — fewest active requests
- `RANDOM` — random selection
- `PASSTHROUGH` — no load balancing; use the caller's chosen endpoint

**Consistent-hash (session affinity)** — route a given caller to the same upstream:

```yaml
trafficPolicy:
  loadBalancer:
    consistentHash:
      httpHeaderName: "x-user-id"   # stick by header value
      # alternatives:
      # httpCookie:
      #   name: session
      #   ttl: 3600s
      # useSourceIp: true
```

### Locality-Aware Load Balancing

Locality load balancing routes requests to the geographically closest endpoints first.
Istio 1.31 supports two mechanisms (mutually exclusive):

**localityLbSetting** — classic weighted distribution and regional failover:

```yaml
trafficPolicy:
  loadBalancer:
    localityLbSetting:
      enabled: true
      failover:
        - from: us-east1
          to: us-west1
```

Requires `OutlierDetection` to be configured — Istio only fails over when local endpoints
are detected as unhealthy.

**zoneAwareLbSetting** (new in Istio 1.31) — simpler zone-aware balancing without
per-region weight tables:

```yaml
trafficPolicy:
  loadBalancer:
    zoneAwareLbSetting:
      enabled: true
      minClusterSize: 3    # minimum local endpoints before zone-aware kicks in
      failover:
        - from: us-east1
          to: us-west1
```

### Connection Pool Settings

Connection pool limits control how many connections and requests can be outstanding at
once. Exceeding these limits causes the proxy to return `503 UO` (upstream overflow) —
the basis of circuit breaking.

```yaml
trafficPolicy:
  connectionPool:
    tcp:
      maxConnections: 100          # max simultaneous TCP connections
      connectTimeout: 30ms
    http:
      http1MaxPendingRequests: 100  # max queued HTTP/1.1 requests
      http2MaxRequests: 1000        # max concurrent HTTP/2 requests
      maxRequestsPerConnection: 10  # 0 means unlimited
      maxRetries: 3
      idleTimeout: 90s
```

**Key `TCPSettings` fields:** `maxConnections`, `connectTimeout`, `tcpKeepalive`,
`maxConnectionDuration`, `idleTimeout`.

**Key `HTTPSettings` fields:** `http1MaxPendingRequests`, `http2MaxRequests`,
`maxRequestsPerConnection`, `maxRetries`, `idleTimeout`, `h2UpgradePolicy`.

### Outlier Detection

Outlier detection (passive health checking) monitors upstream response codes and
automatically ejects hosts that are returning errors above a threshold.

```yaml
trafficPolicy:
  outlierDetection:
    consecutive5xxErrors: 5           # eject after 5 consecutive 5xx errors
    consecutiveGatewayErrors: 5       # eject after 5 consecutive gateway (502/503/504) errors
    interval: 10s                     # analysis window
    baseEjectionTime: 30s             # minimum ejection duration
    maxEjectionPercent: 100           # up to 100% of endpoints can be ejected
    minHealthPercent: 0               # don't stop ejecting when only X% healthy
```

Outlier detection works at Layer 4–7 and is **required** for locality failover to trigger.

### TLS Settings (DestinationRule)

Configure how the sidecar opens a TLS connection to the upstream service. This is the
*client* side — contrasted with the Gateway's *server* side TLS settings.

```yaml
trafficPolicy:
  tls:
    mode: ISTIO_MUTUAL     # Istio manages certs automatically
```

**`ClientTLSSettings.mode` values:**

- `DISABLE` — plaintext; no TLS to the upstream
- `SIMPLE` — one-way TLS; validates the server certificate
- `MUTUAL` — mutual TLS using user-provided client certs
- `ISTIO_MUTUAL` — mutual TLS using Istio-managed certificates (most common in mesh)

> For in-mesh services with Istio's auto-mTLS enabled (default in sidecar mode), you
> usually do not need to set a TLS policy in the DestinationRule — Istio handles it
> automatically. Explicit `ISTIO_MUTUAL` is used when calling services outside the mesh or
> when auto-mTLS is not in effect.

### Port-Level Policies

Override the top-level `trafficPolicy` for a specific port:

```yaml
trafficPolicy:
  portLevelSettings:
    - port:
        number: 9080
      loadBalancer:
        simple: ROUND_ROBIN
    - port:
        number: 9443
      tls:
        mode: SIMPLE
        caCertificates: /etc/ssl/certs/ca-bundle.crt
```

## Practice Example

**Scenario:** Configure the `ratings` service with:

- Two subsets: `v1` (label `version: v1`) and `v2` (label `version: v2`)
- Global policy: LEAST_REQUEST load balancing, max 50 concurrent TCP connections
- Outlier detection: eject after 3 consecutive 5xx errors, 15 s interval, 60 s ejection time

```yaml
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
        maxConnections: 50
    outlierDetection:
      consecutive5xxErrors: 3
      interval: 15s
      baseEjectionTime: 60s
      maxEjectionPercent: 100
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
```

**Explanation:**

- The global `trafficPolicy` applies to all subsets unless overridden at the subset level.
- `consecutive5xxErrors: 3` means three consecutive 5xx responses from a single endpoint
  will cause it to be ejected for at least 60 seconds.
- `maxEjectionPercent: 100` allows all endpoints to be ejected, which is useful for
  aggressive circuit-breaking scenarios.

## Key Points to Remember

- A DestinationRule `host` must match the Kubernetes Service name (or FQDN).
- Subsets use pod label selectors — the labels must exist on the pods.
- Connection pool limits + outlier detection together implement circuit breaking.
- `ISTIO_MUTUAL` TLS mode requires that both source and destination are in the mesh.
- Port-level settings override (not merge with) the top-level `trafficPolicy` for that port.
- Use `istioctl proxy-config cluster <pod> --fqdn <host>` to verify DestinationRule is applied.

## Study Resources

- [Istio 1.31 — Circuit Breaking task](https://archive.istio.io/v1.31/docs/tasks/traffic-management/circuit-breaking/)
- [Istio 1.31 — Locality Load Balancing](https://archive.istio.io/v1.31/docs/tasks/traffic-management/locality-load-balancing/)
- [DestinationRule API reference](https://archive.istio.io/v1.31/docs/reference/config/networking/destination-rule/)

## Hands-On Practice

- [Lab 08 — DestinationRules](../../labs/02-traffic-management/lab-08-destination-rules.md)
- [Lab 11 — Resilience](../../labs/02-traffic-management/lab-11-resilience.md)
