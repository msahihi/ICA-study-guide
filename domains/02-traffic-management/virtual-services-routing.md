# Virtual Services and Routing

A **VirtualService** is Istio's primary routing resource. It defines a set of traffic routing
rules applied when a host is addressed. Without a VirtualService, Istio forwards traffic
using Kubernetes Service rules — round-robin to all pods behind the Service. With a
VirtualService, you gain per-request control: route by URI, header, source label, or query
parameter; rewrite paths; redirect clients; manipulate headers; mirror traffic; and delegate
routing to other VirtualServices.

VirtualService resources use API version `networking.istio.io/v1` in Istio 1.31.

## Key Topics

### VirtualService Structure

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: example
  namespace: default
spec:
  hosts:          # which Service (or external host) this VS applies to
    - reviews
  gateways:       # omit for mesh-only; list gateway names for ingress
    - mesh        # special value: applies to all sidecar-to-sidecar traffic
  http:           # ordered list of HTTPRoute rules (first match wins)
    - match:      # optional; if omitted, the rule matches all requests
        - ...
      route:
        - destination:
            host: reviews
            subset: v1
  tls:            # TLS/HTTPS route rules
    - ...
  tcp:            # TCP route rules
    - ...
```

**Important:** Rules are evaluated in order. The first matching rule wins. Always put the
most specific rules first and use a catch-all route at the end.

### HTTP Match Conditions

`match` is a list of `HTTPMatchRequest` objects. Within a single object, all fields must
match (AND logic). Between list items, any item matching is sufficient (OR logic).

```yaml
http:
  - match:
      - uri:
          exact: /api/v1/health        # exact string match
      - uri:
          prefix: /api/v1/             # prefix match
      - uri:
          regex: "/reviews/[0-9]+"     # RE2 regular expression
    route:
      - destination:
          host: reviews
```

**All `HTTPMatchRequest` fields:**

- `uri` — `StringMatch` (exact/prefix/regex)
- `method` — HTTP method (exact/prefix/regex)
- `authority` — Host header
- `headers` — map of header name to `StringMatch`
- `withoutHeaders` — routes when header is absent or does not match
- `queryParams` — map of query parameter name to `StringMatch`
- `port` — incoming port number
- `sourceLabels` — only match requests from pods with these labels
- `sourceNamespace` — only match requests from this namespace
- `gateways` — restrict this match to specific gateways
- `ignoreUriCase` — case-insensitive URI match

**Example — route by header (canary header):**

```yaml
http:
  - match:
      - headers:
          end-user:
            exact: jason
    route:
      - destination:
          host: reviews
          subset: v2
  - route:                # default route (no match required)
      - destination:
          host: reviews
          subset: v1
```

### URI Rewrite

Rewrite the URI path or authority (Host header) before forwarding to the upstream:

```yaml
http:
  - match:
      - uri:
          prefix: /v1
    rewrite:
      uri: /                # strip the /v1 prefix
    route:
      - destination:
          host: httpbin
          port:
            number: 8000
```

`HTTPRewrite` fields:

- `uri` — replace the URI path with this value
- `authority` — replace the authority (Host) header
- `uriRegexRewrite` — `pattern` (RE2) + `substitution`; replaces the matched portion of
  the URI

### Redirect

Send the client an HTTP redirect instead of forwarding the request:

```yaml
http:
  - match:
      - uri:
          exact: /old-path
    redirect:
      uri: /new-path
      redirectCode: 301   # default is 301
```

`HTTPRedirect` fields: `uri`, `authority`, `port`, `derivePort`, `scheme`, `redirectCode`,
`prefixRewrite`.

### Header Manipulation

Add, overwrite, or remove request and response headers:

```yaml
http:
  - route:
      - destination:
          host: reviews
          subset: v1
    headers:
      request:
        set:
          x-custom-header: "value"
        add:
          x-added: "extra"
        remove:
          - x-remove-me
      response:
        set:
          cache-control: "no-store"
```

You can also set headers per `HTTPRouteDestination` using the same `headers` block nested
inside a `route` list item.

### Traffic Mirroring (Shadow Traffic)

Mirror a copy of live traffic to a secondary service without affecting the response the
client receives. The mirrored request is fire-and-forget — its response is discarded.

```yaml
http:
  - route:
      - destination:
          host: httpbin
          subset: v1
        weight: 100
    mirror:
      host: httpbin
      subset: v2
    mirrorPercentage:
      value: 100.0        # mirror 100% of requests (default if omitted is also 100)
```

Use mirroring to test a new version with real traffic before shifting.

### VirtualService Delegation

Delegation allows a root VirtualService to forward routing decisions to child
VirtualServices. This is useful when different teams own different route prefixes.

**Root VirtualService (gateway-facing):**

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: root-vs
  namespace: istio-system
spec:
  hosts:
    - "example.com"
  gateways:
    - istio-system/main-gateway
  http:
    - match:
        - uri:
            prefix: /api
      delegate:
        name: api-vs
        namespace: default
    - match:
        - uri:
            prefix: /
      delegate:
        name: frontend-vs
        namespace: default
```

**Child VirtualService (application namespace, no `gateways` or `hosts` needed):**

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: api-vs
  namespace: default
spec:
  http:
    - route:
        - destination:
            host: api-service
            port:
              number: 8080
```

> **Note:** Child VirtualServices must not specify `hosts` or `gateways`. The root VS
> controls which host and gateway the routing tree is attached to.

### Timeout and Retry in VirtualService

You can set per-route timeouts and retry policies in a VirtualService. These are covered
in detail in [Resilience](resilience.md).

```yaml
http:
  - route:
      - destination:
          host: ratings
    timeout: 5s
    retries:
      attempts: 3
      perTryTimeout: 2s
      retryOn: "gateway-error,connect-failure,retriable-4xx"
```

## Minimal Example

Route `reviews` traffic by header: requests with `x-track: beta` go to subset `v2`;
all others go to subset `v1`.

```yaml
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
            x-track:
              exact: beta
      route:
        - destination:
            host: reviews
            subset: v2
    - route:
        - destination:
            host: reviews
            subset: v1
```

The `v1` and `v2` subsets must be defined in a [DestinationRule](destination-rules-traffic-policies.md)
for the `reviews` service. See [Lab 07 — Request Routing](../../labs/02-traffic-management/lab-07-request-routing.md)
for a full guided walkthrough including URI rewrite, mirroring, and delegation.

## Key Points to Remember

- Rules are **first-match wins** — always order specific before general.
- `match` within a single `HTTPMatchRequest` is AND; multiple list items are OR.
- `gateways: [mesh]` applies a rule to sidecar traffic; listing a Gateway name restricts it
  to ingress traffic from that gateway.
- `mirror` is fire-and-forget; the client never sees the mirrored response.
- Delegation requires the child VirtualService to omit `hosts` and `gateways`.
- Always define a catch-all (no-match) route at the bottom to avoid dropped traffic.
- Verify with `istioctl proxy-config routes <pod> --name <virtual-host>`.

## Exam Focus

- **Curriculum:** Traffic Management — configure traffic routing using VirtualService; apply header-based routing, weighted traffic splitting, and URI rewriting.
- **Typical task:** Route requests to service `reviews` in namespace `default` to subset `v2` when header `end-user: jason` is present and to subset `v1` for all other traffic. DestinationRules already exist.
- **Fastest approach:**
  1. `kubectl apply -f - <<EOF` — single VirtualService with header-match rule first, catch-all last
  2. `kubectl get virtualservice reviews -n default`
  3. `istioctl proxy-config routes deploy/productpage -n default --name "9080"` — verify the route table shows the match condition
- **Find it in the docs:** [Request Routing](https://istio.io/v1.31/docs/tasks/traffic-management/request-routing/) (search: "request routing header match")
- **Common traps:**
  - Rules are **first-match wins** — a catch-all route placed before specific rules silently swallows all traffic.
  - A `subset` in `destination` requires a matching DestinationRule subset; a missing or misspelled subset causes `503 NC` (no cluster found).
  - Within a single `HTTPMatchRequest` object, all fields are AND; multiple objects in the `match` list are OR.
  - Two VirtualServices targeting the same host in the same namespace produce undefined merge behavior — use one VirtualService per host.
  - `gateways: [mesh]` restricts a rule to in-mesh sidecar traffic; for gateway-ingress traffic include the gateway name in the list.

## Study Resources

- [Istio 1.31 — Request Routing task](https://istio.io/v1.31/docs/tasks/traffic-management/request-routing/)
- [Istio 1.31 — Mirroring task](https://istio.io/v1.31/docs/tasks/traffic-management/mirroring/)
- [VirtualService API reference](https://istio.io/v1.31/docs/reference/config/networking/virtual-service/)

## Hands-On Practice

- [Lab 07 — Request Routing](../../labs/02-traffic-management/lab-07-request-routing.md)
