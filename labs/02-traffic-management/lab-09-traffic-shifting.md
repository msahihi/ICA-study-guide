# Lab 09 — Traffic Shifting

## Objectives

By the end of this lab you will be able to:

1. Create DestinationRule subsets for two versions of a service.
2. Send all traffic to v1 using a 100-weight VirtualService.
3. Gradually shift traffic from v1 to v2 by updating weights.
4. Combine header-based routing with weighted fallback for a canary test.
5. Roll back traffic to v1 by updating the VirtualService.

## Prerequisites

- Istio 1.31.x installed on the `ica` cluster (Kubernetes 1.36).
- Bookinfo sample deployed (`details`, `reviews`, `ratings`, `productpage` Deployments).
- `kubectl`, `istioctl`, and `curl` available.

## Estimated Time

30 minutes

---

## Part 1 — Baseline: All Traffic to v1

### Exercise 1.1 — Create DestinationRule and lock traffic to reviews v1

**Task:** Define subsets for `reviews` and send 100% of traffic to v1.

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
          weight: 100
EOF
```

**Commands:**

```bash
# Verify — all 10 responses should be from v1 (no "color" field in ratings)
kubectl exec deploy/sleep -- \
  sh -c 'for i in $(seq 1 10); do \
    curl -s http://reviews:9080/reviews/1 | grep -c '"'"'"color"'"'"' ; \
  done'
```

**Expected Output:**

```text
0
0
0
0
0
0
0
0
0
0
```

(v1 does not call the ratings service, so there is no `color` field.)

---

## Part 2 — Canary: 10% to v2

### Exercise 2.1 — Shift 10% of traffic to v2

**Task:** Update the VirtualService to send 10% of traffic to v2.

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
          weight: 90
        - destination:
            host: reviews
            subset: v2
          weight: 10
EOF
```

**Commands:**

```bash
# Generate 20 requests and count v2 responses (v2 returns "color":"black")
kubectl exec deploy/sleep -- \
  sh -c 'for i in $(seq 1 20); do \
    curl -s http://reviews:9080/reviews/1 | grep -c '"'"'"color"'"'"'; \
  done | awk "{s+=\$1} END {print s, \"v2 responses out of 20\"}"'
```

**Expected Output:** Approximately `2` v2 responses out of 20 (10%).

**Questions:**

- Why might you get slightly more or fewer than 2 out of 20?
- If you scale `reviews-v1` to 3 replicas and `reviews-v2` to 1 replica, does that affect
  the 90/10 split? Why or why not?

---

## Part 3 — 50/50 Split

### Exercise 3.1 — Equal split between v1 and v2

**Task:** Update to a 50/50 split.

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
          weight: 50
        - destination:
            host: reviews
            subset: v2
          weight: 50
EOF
```

**Commands:**

```bash
# 100 requests — expect ~50 from each version
kubectl exec deploy/sleep -- \
  sh -c 'for i in $(seq 1 100); do \
    curl -s http://reviews:9080/reviews/1 | grep -c '"'"'"color"'"'"'; \
  done | awk "{s+=\$1} END {print s, \"v2 responses out of 100\"}"'
```

**Expected Output:** Approximately `50` (within a reasonable statistical variance).

---

## Part 4 — Complete Migration to v2

### Exercise 4.1 — Shift 100% to v2

**Task:** Complete the migration by sending all traffic to v2.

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
          weight: 100
EOF
```

**Commands:**

```bash
# All responses should now be from v2
kubectl exec deploy/sleep -- curl -s http://reviews:9080/reviews/1 | grep '"color"'
```

**Expected Output:** The response includes `"color":"black"`.

---

## Part 5 — Combining Header Routing with Weighted Fallback

### Exercise 5.1 — Canary for internal testers; weighted for everyone else

**Task:** Route requests with `x-canary: "true"` header always to v3; route all other
traffic 80% to v1, 20% to v2.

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
            x-canary:
              exact: "true"
      route:
        - destination:
            host: reviews
            subset: v3
          weight: 100
    - route:
        - destination:
            host: reviews
            subset: v1
          weight: 80
        - destination:
            host: reviews
            subset: v2
          weight: 20
EOF
```

**Commands:**

```bash
# Canary users always get v3 (red stars)
kubectl exec deploy/sleep -- \
  curl -s -H "x-canary: true" http://reviews:9080/reviews/1 | grep '"color"'

# Regular users get v1/v2 mix
kubectl exec deploy/sleep -- \
  curl -s http://reviews:9080/reviews/1 | grep '"color"' || echo "v1 response (no color)"
```

**Questions:**

- In what order should rules appear in a VirtualService? Why?
- How would you roll back all traffic to v1 immediately in an emergency?

---

## Part 6 — Rollback

### Exercise 6.1 — Roll back to v1

**Task:** Immediately roll back all traffic to v1 in one command.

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
EOF
```

**Commands:**

```bash
# Confirm all responses are from v1
kubectl exec deploy/sleep -- curl -s http://reviews:9080/reviews/1 | grep '"color"' \
  || echo "Confirmed: v1 response (no color)"
```

> **Exam speed tip:** In the exam, the fastest rollback is a single `kubectl apply` with
> the updated VirtualService. Keep a template with 100/0 weights ready to paste.

---

## Challenge Exercise

**Scenario:** You are deploying `httpbin` v2 alongside v1. Configure a VirtualService and
DestinationRule so that:

1. Requests with `Content-Type: application/json` header go 100% to v2.
2. All other requests are split 70% v1 / 30% v2.
3. After confirming v2 is healthy, complete the migration to 100% v2.

**Requirements:**

- Create both DestinationRule and VirtualService.
- Verify each step with `kubectl exec deploy/sleep -- curl`.

**Hints:**

- Deploy `httpbin` from `istio-1.31.6/samples/httpbin/httpbin.yaml`.
- For testing, run a second Deployment (`httpbin-v2`) with `version: v2` label.

---

## Exam-Style Tasks

### Task 1: Initial canary deployment (5 pts)

In namespace `default`, create DestinationRule `httpbin` with subsets `v1` (label
`version: v1`) and `v2` (label `version: v2`), and VirtualService `httpbin` routing
90% of traffic to subset `v1` and 10% to subset `v2`.

**Time target:** 5 min

**Docs:** [Traffic Shifting](https://istio.io/v1.31/docs/tasks/traffic-management/traffic-shifting/) (search: "weighted routing canary")

**Verify:**

```bash
kubectl get virtualservice httpbin -n default \
  -o jsonpath='{.spec.http[0].route[*].weight}'
# Expected: 90 10
kubectl get destinationrule httpbin -n default \
  -o jsonpath='{.spec.subsets[*].name}'
# Expected: v1 v2
```

<details><summary>Solution</summary>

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
EOF
```

</details>

### Task 2: Header-based canary with weighted fallback (8 pts)

Create VirtualService `reviews` in namespace `default` so that requests with header
`x-stage: canary` go 100% to subset `v3`, while all other requests are split 80% to
`v1` and 20% to `v2`. The DestinationRule `reviews` with subsets `v1`, `v2`, and `v3`
already exists.

**Time target:** 6 min

**Docs:** [VirtualService reference](https://istio.io/v1.31/docs/reference/config/networking/virtual-service/) (search: "HTTPMatchRequest header weight")

**Verify:**

```bash
# Canary header always reaches v3
kubectl exec deploy/sleep -- \
  curl -s -H "x-stage: canary" http://reviews:9080/reviews/1 | grep '"color": "red"'
# Expected output contains "color": "red" (v3 uses red stars)

kubectl get virtualservice reviews -n default \
  -o jsonpath='{.spec.http[0].match[0].headers}'
# Expected output contains x-stage
```

<details><summary>Solution</summary>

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
            x-stage:
              exact: "canary"
      route:
        - destination:
            host: reviews
            subset: v3
          weight: 100
    - route:
        - destination:
            host: reviews
            subset: v1
          weight: 80
        - destination:
            host: reviews
            subset: v2
          weight: 20
EOF
```

</details>

### Task 3: Emergency rollback (3 pts)

VirtualService `reviews` in namespace `default` currently routes traffic to multiple
subsets. Redirect 100% of traffic to subset `v1` with a single `kubectl apply` command.

**Time target:** 3 min

**Docs:** [Traffic Shifting](https://istio.io/v1.31/docs/tasks/traffic-management/traffic-shifting/) (search: "rollback weight 100")

**Verify:**

```bash
kubectl exec deploy/sleep -- curl -s http://reviews:9080/reviews/1 | grep '"color"' \
  || echo "Confirmed: v1 response (no color)"
# Expected: v1 response (no color) printed
```

<details><summary>Solution</summary>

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
EOF
```

</details>

---

## Cleanup

```bash
kubectl delete virtualservice reviews httpbin -n default --ignore-not-found
kubectl delete destinationrule reviews httpbin -n default --ignore-not-found
```

---

## Summary

In this lab you:

- Locked all traffic to v1 using `weight: 100`.
- Progressively shifted 10% → 50% → 100% of traffic to v2.
- Combined header-based routing with weighted fallback.
- Rolled back to v1 with a single `kubectl apply`.

## Solutions

<details>
<summary>Challenge Solution</summary>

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
    - match:
        - headers:
            content-type:
              exact: "application/json"
      route:
        - destination:
            host: httpbin
            subset: v2
          weight: 100
    - route:
        - destination:
            host: httpbin
            subset: v1
          weight: 70
        - destination:
            host: httpbin
            subset: v2
          weight: 30
```

Complete migration:

```yaml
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
            subset: v2
          weight: 100
```

</details>
