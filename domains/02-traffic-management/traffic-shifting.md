# Traffic Shifting

Traffic shifting (also called weighted routing) allows you to split traffic between two or
more versions of a service by assigning weights to each destination. The weights are
percentages that must sum to 100. This is the core mechanism for safe canary deployments
and gradual rollouts.

The pattern requires two resources working together:

1. A **DestinationRule** that defines named subsets (one per version).
2. A **VirtualService** that distributes traffic across those subsets by weight.

## Key Topics

### Weighted Routing in a VirtualService

The `weight` field in an `HTTPRouteDestination` controls the proportion of requests sent
to each subset. All weights in a single `route` list must sum to 100.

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
    - route:
        - destination:
            host: reviews
            subset: v1
          weight: 80
        - destination:
            host: reviews
            subset: v2
          weight: 20
```

This sends 80% of traffic to `v1` and 20% to `v2`. Istio enforces these ratios at the
proxy level, so the split is accurate across many requests regardless of the number of
replicas for each version.

### Canary Deployment Pattern

A **canary deployment** introduces a new version to a small percentage of real traffic.
Once confidence is established, the weight shifts gradually until 100% goes to the new
version.

**Step 1 — Define subsets:**

```yaml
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
```

**Step 2 — Start with 100% on v1:**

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
    - route:
        - destination:
            host: reviews
            subset: v1
          weight: 100
```

**Step 3 — Shift 10% to v2:**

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
            subset: v1
          weight: 90
        - destination:
            host: reviews
            subset: v2
          weight: 10
EOF
```

**Step 4 — Complete the rollout (100% to v2):**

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
          weight: 100
EOF
```

> **Exam tip:** The fastest way to shift traffic in the exam is to `kubectl apply` an
> updated VirtualService with the new weights. There is no `istioctl` command to shift
> traffic — you edit the VirtualService YAML directly. Use `kubectl edit vs reviews` or
> prepare a file and `kubectl apply -f`.

### Combining Header-Based and Weighted Routing

You can apply header-based routing before weighted shifting. This is a typical pattern
for A/B testing specific users while canary-testing on the rest:

```yaml
http:
  - match:
      - headers:
          x-canary:
            exact: "true"
    route:
      - destination:
          host: reviews
          subset: v2
        weight: 100
  - route:                   # catch-all: 90/10 split
      - destination:
          host: reviews
          subset: v1
        weight: 90
      - destination:
          host: reviews
          subset: v2
        weight: 10
```

### Verifying Traffic Distribution

Use a loop to generate traffic and observe the split:

```bash
# From a pod inside the mesh (e.g., the sleep pod)
kubectl exec deploy/sleep -- \
  sh -c 'for i in $(seq 1 100); do curl -s http://reviews:9080/reviews/1 | grep "fullStars"; done'
```

The `reviews` service returns different star ratings by version — v1 has no stars, v2 has
black stars, v3 has red stars. With an 80/20 split you should see approximately 80 v1
responses and 20 v2 responses.

```bash
# Check which endpoints are currently receiving traffic
istioctl proxy-config endpoints deploy/productpage \
  --cluster "outbound|9080|v1|reviews.default.svc.cluster.local"
```

### TCP Traffic Shifting

The same weighted-routing model applies to TCP services using `TCPRoute`:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: tcp-echo
  namespace: default
spec:
  hosts:
    - tcp-echo
  tcp:
    - route:
        - destination:
            host: tcp-echo
            port:
              number: 9000
            subset: v1
          weight: 80
        - destination:
            host: tcp-echo
            port:
              number: 9000
            subset: v2
          weight: 20
```

TCP routes do not support match conditions other than `port` — all TCP traffic to that
host is affected by the weighted split.

## Practice Example

**Scenario:** Gradually migrate from `httpbin` v1 to v2 starting at a 90/10 split and
verify the distribution.

```yaml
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
    - name: v2
      labels:
        version: v2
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
    - route:
        - destination:
            host: httpbin
            subset: v1
          weight: 90
        - destination:
            host: httpbin
            subset: v2
          weight: 10
```

Verify:

```bash
kubectl exec deploy/sleep -- \
  sh -c 'for i in $(seq 1 50); do curl -s -o /dev/null -w "%{http_code}\n" http://httpbin:8000/headers; done | sort | uniq -c'
```

**Explanation:** The DestinationRule defines two subsets. The VirtualService splits requests
9:1. After confirming v2 is healthy, update the VirtualService to 0/100.

## Key Points to Remember

- Weights in a `route` list must always sum to exactly 100.
- Both DestinationRule subsets and VirtualService weights must be in place before shifting.
- A single-destination route with `weight: 100` is valid and explicit — prefer it over
  omitting the weight field for clarity.
- The split is enforced by the sidecar proxy, not by replica counts.
- For rollback: change the VirtualService weight back to 100/0.

## Study Resources

- [Istio 1.31 — Traffic Shifting task](https://archive.istio.io/v1.31/docs/tasks/traffic-management/traffic-shifting/)
- [Istio 1.31 — TCP Traffic Shifting task](https://archive.istio.io/v1.31/docs/tasks/traffic-management/tcp-traffic-shifting/)
- [VirtualService API reference](https://archive.istio.io/v1.31/docs/reference/config/networking/virtual-service/)

## Hands-On Practice

- [Lab 09 — Traffic Shifting](../../labs/02-traffic-management/lab-09-traffic-shifting.md)
