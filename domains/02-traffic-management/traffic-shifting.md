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

> **Exam tip:** The fastest way to shift traffic is to `kubectl apply` an updated
> VirtualService with the new weights. There is no `istioctl` command to shift traffic —
> edit the VirtualService YAML directly with `kubectl edit vs reviews` or `kubectl apply -f`.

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

## Minimal Example

Apply a DestinationRule with subsets and a VirtualService with a 90/10 split in one command:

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
          weight: 90
        - destination:
            host: reviews
            subset: v2
          weight: 10
EOF
```

For the full progressive rollout and rollback walkthrough, see
[Lab 09 — Traffic Shifting](../../labs/02-traffic-management/lab-09-traffic-shifting.md).

## Exam Focus

- **Curriculum:** Traffic Management — implement traffic shifting (weighted routing) for
  canary deployments and gradual rollouts using VirtualService and DestinationRule.
- **Typical task:** Shift 20% of traffic for the `reviews` service in namespace `default`
  to subset `v2`, leaving 80% on `v1`. The DestinationRule with subsets already exists.
- **Fastest approach:**
  1. `kubectl apply -f - <<EOF` with the updated VirtualService weights (e.g. 90/10 → 50/50 → 0/100).
  2. `kubectl get virtualservice reviews -n default -o yaml` to confirm the new weights.
  3. For rollback: re-apply the VirtualService with `weight: 100` on the stable subset.
- **Find it in the docs:** "Traffic Shifting" at
  [https://istio.io/v1.31/docs/tasks/traffic-management/traffic-shifting/](https://istio.io/v1.31/docs/tasks/traffic-management/traffic-shifting/)
  (search: "traffic shifting weight canary").
- **Common traps:**
  - Weights must sum to exactly 100; any other total is rejected by Istio.
  - A VirtualService weight split without a matching DestinationRule subset → 503 `NC`.
  - Scaling replicas does *not* change the traffic percentages — Istio enforces ratios at the proxy.
  - For rollback, update the VirtualService, not the replica counts.
  - Header-based match rules must appear *before* the catch-all weighted route in the `http` list.

## Key Points to Remember

- Weights in a `route` list must always sum to exactly 100.
- Both DestinationRule subsets and VirtualService weights must be in place before shifting.
- A single-destination route with `weight: 100` is valid and explicit — prefer it over
  omitting the weight field for clarity.
- The split is enforced by the sidecar proxy, not by replica counts.
- For rollback: change the VirtualService weight back to 100/0.

## Study Resources

- [Istio 1.31 — Traffic Shifting task](https://istio.io/v1.31/docs/tasks/traffic-management/traffic-shifting/)
- [Istio 1.31 — TCP Traffic Shifting task](https://istio.io/v1.31/docs/tasks/traffic-management/tcp-traffic-shifting/)
- [VirtualService API reference](https://istio.io/v1.31/docs/reference/config/networking/virtual-service/)

## Hands-On Practice

- [Lab 09 — Traffic Shifting](../../labs/02-traffic-management/lab-09-traffic-shifting.md)
