# Lab 07 — Request Routing

## Objectives

By the end of this lab you will be able to:

1. Create DestinationRule subsets for multi-version services.
2. Route requests to a specific version based on an HTTP header.
3. Apply URI-based routing with path rewrites.
4. Mirror live traffic to a shadow service without affecting clients.
5. Chain routing rules using VirtualService delegation.

## Prerequisites

- Istio 1.31.x installed on the `ica` cluster (Kubernetes 1.36).
- Bookinfo sample deployed with sidecar injection enabled (complete
  [Lab 06](lab-06-ingress-gateway.md) first, or redeploy bookinfo).
- `kubectl`, `istioctl`, and `curl` available.

## Estimated Time

40 minutes

---

## Part 1 — Define Subsets

### Exercise 1.1 — Create DestinationRules for bookinfo services

**Task:** Create subsets for the `reviews`, `details`, and `ratings` services.

**Commands:**

```bash
kubectl apply -f istio-1.31.6/samples/bookinfo/networking/destination-rule-all.yaml
```

**Commands:**

```bash
# Verify the DestinationRules exist
kubectl get destinationrule -n default

# Inspect the reviews subsets
kubectl get destinationrule reviews -n default -o yaml
```

**Expected Output:**

```text
NAME          HOST          AGE
details       details       ...
productpage   productpage   ...
ratings       ratings       ...
reviews       reviews       ...
```

---

## Part 2 — Header-Based Routing

### Exercise 2.1 — Route user "jason" to reviews v2

**Task:** Create a VirtualService that sends traffic to `reviews:v2` when the header
`end-user: jason` is present, and to `reviews:v1` for all other requests.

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

### Exercise 2.2 — Verify header routing

**Commands:**

```bash
# Without the header — should route to v1 (no stars)
kubectl exec deploy/sleep -- \
  curl -s http://reviews:9080/reviews/1 | python3 -m json.tool

# With the header — should route to v2 (black stars)
kubectl exec deploy/sleep -- \
  curl -s -H "end-user: jason" http://reviews:9080/reviews/1 | python3 -m json.tool
```

**Expected Output (v1 — no ratings key in response):**

```text
{
    "id": "1",
    "podname": "reviews-v1-...",
    "clustername": "null",
    "reviews": [
        {
            "reviewer": "Reviewer1",
            "text": "An extremely entertaining play by Shakespeare..."
        },
        {
            "reviewer": "Reviewer2",
            "text": "Absolutely fun and entertaining..."
        }
    ]
}
```

**Expected Output (v2 — with ratings):**

```text
{
    "id": "1",
    "podname": "reviews-v2-...",
    "clustername": "null",
    "reviews": [
        {
            "reviewer": "Reviewer1",
            "text": "An extremely entertaining play by Shakespeare...",
            "rating": {"stars": 5, "color": "black"}
        },
        {
            "reviewer": "Reviewer2",
            "text": "Absolutely fun and entertaining...",
            "rating": {"stars": 4, "color": "black"}
        }
    ]
}
```

**Questions:**

- What would happen if you placed the catch-all route *before* the header-match rule?
- How would you route based on a query parameter instead of a header?

---

## Part 3 — URI-Based Routing with Rewrite

### Exercise 3.1 — Route and rewrite a path prefix

**Task:** Route requests with the prefix `/v1/` to the `details` service, stripping the
`/v1` prefix before forwarding.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: details-rewrite
  namespace: default
spec:
  hosts:
    - details
  http:
    - match:
        - uri:
            prefix: /v1/
      rewrite:
        uri: /
      route:
        - destination:
            host: details
            subset: v1
    - route:
        - destination:
            host: details
            subset: v1
EOF
```

**Commands:**

```bash
# /v1/details/0 → details receives /details/0
kubectl exec deploy/sleep -- \
  curl -s -o /dev/null -w "%{http_code}" http://details:9080/v1/details/0

# /details/0 → unchanged
kubectl exec deploy/sleep -- \
  curl -s -o /dev/null -w "%{http_code}" http://details:9080/details/0
```

**Expected Output:** Both should return `200`.

### Exercise 3.2 — Inspect the route configuration

**Commands:**

```bash
# View routes for the details service from the sleep sidecar
istioctl proxy-config routes deploy/sleep \
  --name "9080" -o json | grep -A5 "details"
```

**Questions:**

- What field in `proxy-config routes` output shows the URI rewrite rule?

---

## Part 4 — Traffic Mirroring

### Exercise 4.1 — Mirror reviews traffic to v3

**Task:** Route 100% of `reviews` traffic to `v1` and mirror a copy to `v3` for testing.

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
            subset: v1
          weight: 100
      mirror:
        host: reviews
        subset: v3
      mirrorPercentage:
        value: 100.0
EOF
```

**Commands:**

```bash
# Generate a few requests
for i in $(seq 1 5); do
  kubectl exec deploy/sleep -- curl -s -o /dev/null http://reviews:9080/reviews/1
done

# Verify mirroring: check that v3 received requests via outbound cluster stats
kubectl exec deploy/sleep -c istio-proxy -- curl -s localhost:15000/clusters \
  | grep "v3.*rq_total"
```

**Expected Output:** A non-zero `rq_total` for the v3 cluster confirms mirrored requests
were delivered:

```text
outbound|9080|v3|reviews.default.svc.cluster.local::10.244.x.x:9080::rq_total::<N>
```

**Questions:**

- Does the client see any delay or error when the mirror destination is unavailable?
- How would you mirror only 10% of traffic?

---

## Part 5 — VirtualService Delegation

### Exercise 5.1 — Create a root and child VirtualService

**Task:** Create a root VirtualService that delegates `/reviews/` traffic to a child VS.

> **Note:** Delete the previous `reviews` VirtualService first so that it does not
> conflict with `root-vs` (two VirtualServices targeting the same host cause undefined
> merge behavior).

**Commands:**

```bash
kubectl delete virtualservice reviews -n default --ignore-not-found
```

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: root-vs
  namespace: default
spec:
  hosts:
    - reviews
  http:
    - match:
        - uri:
            prefix: /reviews
      delegate:
        name: reviews-child-vs
        namespace: default
    - route:
        - destination:
            host: reviews
            subset: v1
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews-child-vs
  namespace: default
spec:
  http:
    - route:
        - destination:
            host: reviews
            subset: v2
EOF
```

**Commands:**

```bash
# Requests to /reviews/1 should now hit v2 (via delegation)
kubectl exec deploy/sleep -- \
  curl -s -H "accept: application/json" http://reviews:9080/reviews/1 | python3 -m json.tool
```

**Questions:**

- Can a child VirtualService specify `gateways` or `hosts`? What happens if it does?

---

## Challenge Exercise

**Scenario:** You are deploying a new version of the `ratings` service (v2) alongside the
existing v1. You want to:

1. Continue sending all traffic to v1.
2. Mirror 25% of traffic to v2 for observation.
3. Add a request header `x-shadow-test: true` to all mirrored requests (using header
   manipulation in the route).

**Requirements:**

- Apply the existing `ratings` DestinationRule (it already has v1 and v2 subsets after
  you apply `destination-rule-all.yaml`).
- Write a VirtualService with `weight: 100` on v1, `mirror` pointing at v2, and
  `mirrorPercentage.value: 25.0`.
- Add `headers.request.set` with `x-shadow-test: "true"`.

**Hints:**

- Header manipulation in a route applies to the forwarded (non-mirrored) traffic. For
  the shadow request, check the Istio docs — mirrored requests cannot have independent
  header manipulation.

---

## Exam-Style Tasks

### Task 1: Pin a service to a single version (5 pts)

The DestinationRule for `ratings` in namespace `default` defines subsets `v1` and `v2`
(applied in Exercise 1.1). No VirtualService currently exists for `ratings`. Create a
VirtualService named `ratings-v1-pin` in `default` that routes 100% of traffic to the
`ratings` service to subset `v1`.

**Time target:** 5 min

**Docs:** [Request Routing](https://istio.io/v1.31/docs/tasks/traffic-management/request-routing/) (search: "request routing destination subset")

**Verify:**

```bash
kubectl get virtualservice ratings-v1-pin -n default \
  -o jsonpath='{.spec.http[0].route[0].destination.subset}'
# v1

istioctl analyze -n default
# Note: destination-rule-all.yaml includes ratings subsets v2-mysql and v2-mysql-vm
# which have no matching pods. Expect IST0173 errors for those subsets; they are
# pre-existing and unrelated to this task. The VirtualService itself is valid.
```

<details>
<summary>Solution</summary>

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings-v1-pin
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

</details>

### Task 2: Configure a weighted traffic split (5 pts)

The DestinationRule for `ratings` in `default` defines subsets `v1` and `v2`. No
VirtualService exists for `ratings` on a clean lab-end cluster (if `ratings-v1-pin`
from Task 1 is present, delete it first: `kubectl delete vs ratings-v1-pin -n default`).
Create a VirtualService named `ratings-weighted` in `default` sending 80% of requests
to `ratings:v1` and 20% to `ratings:v2`.

**Time target:** 5 min

**Docs:** [Traffic Shifting](https://istio.io/v1.31/docs/tasks/traffic-management/traffic-shifting/) (search: "weighted traffic split virtualservice")

**Verify:**

```bash
kubectl get virtualservice ratings-weighted -n default \
  -o jsonpath='{.spec.http[0].route[*].weight}'
# 80 20
```

<details>
<summary>Solution</summary>

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings-weighted
  namespace: default
spec:
  hosts:
    - ratings
  http:
    - route:
        - destination:
            host: ratings
            subset: v1
          weight: 80
        - destination:
            host: ratings
            subset: v2
          weight: 20
EOF
```

</details>

### Task 3: Mirror traffic to a shadow version (5 pts)

The DestinationRule for `ratings` in `default` defines subsets `v1` and `v2`. No
VirtualService exists for `ratings` on a clean lab-end cluster (if `ratings-v1-pin` or
`ratings-weighted` from earlier tasks is present, delete it first). Create a VirtualService
named `ratings-mirror` in `default` that routes 100% of primary traffic to `ratings:v1`
and mirrors 50% of requests to `ratings:v2`. The mirror is fire-and-forget; the client
response must come from `v1`.

**Time target:** 6 min

**Docs:** [Mirroring](https://istio.io/v1.31/docs/tasks/traffic-management/mirroring/) (search: "traffic mirroring virtualservice")

**Verify:**

```bash
kubectl get virtualservice ratings-mirror -n default \
  -o jsonpath='{.spec.http[0].mirrorPercentage.value}'
# 50

kubectl get virtualservice ratings-mirror -n default \
  -o jsonpath='{.spec.http[0].mirror.subset}'
# v2
```

<details>
<summary>Solution</summary>

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings-mirror
  namespace: default
spec:
  hosts:
    - ratings
  http:
    - route:
        - destination:
            host: ratings
            subset: v1
          weight: 100
      mirror:
        host: ratings
        subset: v2
      mirrorPercentage:
        value: 50.0
EOF
```

</details>

---

## Cleanup

```bash
kubectl delete virtualservice reviews details-rewrite root-vs reviews-child-vs \
  -n default --ignore-not-found
kubectl delete destinationrule --all -n default --ignore-not-found
```

---

## Summary

In this lab you:

- Defined multi-version DestinationRule subsets.
- Used header-based routing to send specific users to a different version.
- Rewrote URI prefixes with `rewrite.uri`.
- Mirrored live traffic to a shadow service.
- Delegated routing decisions to a child VirtualService.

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
    - route:
        - destination:
            host: ratings
            subset: v1
          weight: 100
        headers:
          request:
            set:
              x-shadow-test: "true"
      mirror:
        host: ratings
        subset: v2
      mirrorPercentage:
        value: 25.0
```

Note: `headers.request.set` applies to the primary traffic, not the mirror. The mirror
request is a copy of the original request with no independent header overrides supported
at the VirtualService level.

</details>
