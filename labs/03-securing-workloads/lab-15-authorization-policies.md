# Lab 15 — Authorization Policies

## Objectives

By the end of this lab you will be able to:

1. Apply a deny-all baseline using an empty ALLOW policy and verify all traffic is blocked.
2. Incrementally open access with workload-specific ALLOW policies using source principals and HTTP methods.
3. Apply a DENY policy that takes precedence over ALLOW.
4. Use namespace-level conditions to restrict access across namespace boundaries.
5. Verify effective policies with `istioctl x describe`.

## Prerequisites

- Istio 1.31.6 installed in sidecar mode.
- Kubernetes 1.36 on a kind cluster named `ica`.
- `kubectl` and `istioctl` on your PATH.
- Namespace-wide STRICT `PeerAuthentication` in `default` (or the target namespace) so that
  `principals` and `namespaces` conditions work correctly (mTLS required for identity propagation).

## Estimated Time

55 minutes

> **Exam environment note:** This lab deploys Bookinfo from `raw.githubusercontent.com` as lab
> setup. GitHub is not accessible on exam hosts; in an exam, Bookinfo would already be deployed
> or provided as a local manifest. The Exam-Style Tasks below do not require downloading from GitHub.

---

## Part 1 — Deploy the Bookinfo Application

### Exercise 1.1 — Set Up the Default Namespace

**Task:** Label the `default` namespace for sidecar injection, deploy Bookinfo, and apply STRICT mTLS.

**Commands:**

```bash
kubectl label namespace default istio-injection=enabled

kubectl apply -f \
  https://raw.githubusercontent.com/istio/istio/release-1.31/samples/bookinfo/platform/kube/bookinfo.yaml

kubectl wait --for=condition=available -n default deployment/productpage-v1 --timeout=120s

# Enable STRICT mTLS in the default namespace (required for principal-based policies)
kubectl apply -n default -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: default
spec:
  mtls:
    mode: STRICT
EOF
```

**Expected Output:**

```text
namespace/default labeled
...
deployment.apps/productpage-v1 condition met
peerauthentication.security.istio.io/default created
```

---

## Part 2 — Deny-All Baseline

### Exercise 2.1 — Apply an allow-nothing Policy

**Task:** Apply an ALLOW policy with no rules (empty spec) to block all traffic in the `default`
namespace.

**Commands:**

```bash
kubectl apply -n default -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-nothing
  namespace: default
spec:
  action: ALLOW
EOF
```

### Exercise 2.2 — Verify All Traffic Is Blocked

**Commands:**

```bash
# Try to reach productpage from curl — expect 403
kubectl run curl --image=curlimages/curl:8.6.0 -n default \
  --restart=Never -- sleep infinity

kubectl exec -n default curl -- \
  curl http://productpage:9080/productpage -s -o /dev/null -w "%{http_code}\n"
```

**Expected Output:**

```text
403
```

**Questions:**

- Why is the response 403 and not 404?
- What would happen to workloads that have no `AuthorizationPolicy` at all?

---

## Part 3 — Incremental ALLOW Policies

### Exercise 3.1 — Allow Public Access to Productpage

**Task:** Allow GET requests to `productpage` from any source.

**Commands:**

```bash
kubectl apply -n default -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: productpage-viewer
  namespace: default
spec:
  selector:
    matchLabels:
      app: productpage
  action: ALLOW
  rules:
  - to:
    - operation:
        methods:
        - "GET"
EOF
```

Verify access:

```bash
kubectl exec -n default curl -- \
  curl http://productpage:9080/productpage -s -o /dev/null -w "%{http_code}\n"
```

**Expected Output:**

```text
200
```

### Exercise 3.2 — Allow productpage to Call details and reviews

**Task:** Allow the `bookinfo-productpage` service account to send GET requests to `details` and
`reviews`.

**Commands:**

```bash
kubectl apply -n default -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: details-viewer
  namespace: default
spec:
  selector:
    matchLabels:
      app: details
  action: ALLOW
  rules:
  - from:
    - source:
        principals:
        - "cluster.local/ns/default/sa/bookinfo-productpage"
    to:
    - operation:
        methods:
        - "GET"
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: reviews-viewer
  namespace: default
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
  - from:
    - source:
        principals:
        - "cluster.local/ns/default/sa/bookinfo-productpage"
    to:
    - operation:
        methods:
        - "GET"
EOF
```

### Exercise 3.3 — Allow reviews to Call ratings

**Commands:**

```bash
kubectl apply -n default -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: ratings-viewer
  namespace: default
spec:
  selector:
    matchLabels:
      app: ratings
  action: ALLOW
  rules:
  - from:
    - source:
        principals:
        - "cluster.local/ns/default/sa/bookinfo-reviews"
    to:
    - operation:
        methods:
        - "GET"
EOF
```

Verify that the Bookinfo product page loads correctly:

```bash
kubectl exec -n default curl -- \
  curl http://productpage:9080/productpage -s | grep -c "reviews\|details"
```

**Expected Output:** A number greater than 0 (content returned).

---

## Part 4 — DENY Policy

### Exercise 4.1 — Deny POST Requests to All Workloads

**Task:** Apply a DENY policy that blocks any POST request in the `default` namespace.

**Commands:**

```bash
kubectl apply -n default -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-post
  namespace: default
spec:
  action: DENY
  rules:
  - to:
    - operation:
        methods:
        - "POST"
EOF
```

**Commands:**

```bash
# GET should still work (200)
kubectl exec -n default curl -- \
  curl http://productpage:9080/productpage -s -o /dev/null -w "%{http_code}\n"

# POST should be blocked (403)
kubectl exec -n default curl -- \
  curl -X POST http://productpage:9080/productpage -s -o /dev/null -w "%{http_code}\n"
```

**Expected Output:**

```text
200
403
```

**Questions:**

- If you also had an ALLOW policy that explicitly allowed POST, which would win?
- Remove the deny-post policy before continuing: `kubectl delete authorizationpolicy deny-post -n default`

---

## Part 5 — Inspect Policies with istioctl

### Exercise 5.1 — Describe a Workload's Effective Policies

**Task:** Use `istioctl x describe` to view which authorization policies apply to `productpage`.

**Commands:**

```bash
kubectl exec -n default curl -- \
  curl http://productpage:9080/productpage -s -o /dev/null -w "%{http_code}\n"

istioctl x describe pod \
  "$(kubectl get pod -n default -l app=productpage -o jsonpath='{.items[0].metadata.name}')" \
  -n default
```

Look for the authorization policy section in the output. It should list `allow-nothing` and
`productpage-viewer`.

> **Exam Speed Tip:** `istioctl x describe pod <name>` is the fastest way to check which policies
> are active on a workload. It also shows conflicting DestinationRules and VirtualService weights.

---

## Challenge Exercise

**Scenario:** A service in the `monitoring` namespace needs to scrape metrics from a `metrics` port
(9090) on all services in `default`, but should not be able to access any other port. All other
external traffic should remain blocked.

**Requirements:**

1. Create a namespace `monitoring` with a curl pod (sidecar injected).
2. Apply an ALLOW policy on `default` that permits the `monitoring` namespace to access port 9090.
3. Verify that requests from `monitoring` to port 9080 are still blocked.
4. Verify that requests from `monitoring` to port 9090 succeed.

**Hints:**

- Use `namespaces: ["monitoring"]` in the source field (mTLS required).
- Use `ports: ["9090"]` in the operation field.

---

## Exam-Style Tasks

> **Cluster state expected:** Bookinfo deployed in namespace `default`, STRICT PeerAuthentication
> active, policies `allow-nothing`, `productpage-viewer`, `details-viewer`, `reviews-viewer`, and
> `ratings-viewer` present, and a pod named `curl` running in `default` (end of Part 5, before
> Cleanup). Tasks are independent of each other; each can be attempted in isolation.

### Task 1: Block a specific HTTP method (5 pts)

In namespace `default`, create an AuthorizationPolicy named `deny-delete-all` with no workload
selector and `action: DENY` that blocks all HTTP `DELETE` requests in the namespace.

**Time target:** 4 min

**Docs:** [Istio 1.31 — Authorization Policy reference](https://istio.io/v1.31/docs/reference/config/security/authorization-policy/) (search: "authorization policy deny")

**Verify**

```bash
# DELETE request must be blocked (DENY fires before any ALLOW)
kubectl exec -n default curl -- \
  curl -X DELETE http://productpage:9080/productpage \
  -s -o /dev/null -w "%{http_code}\n"
# Expected: 403

# GET request must still succeed (DENY rule does not match GET)
kubectl exec -n default curl -- \
  curl http://productpage:9080/productpage \
  -s -o /dev/null -w "%{http_code}\n"
# Expected: 200
```

<details>
<summary>Solution</summary>

```bash
kubectl apply -n default -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-delete-all
  namespace: default
spec:
  action: DENY
  rules:
  - to:
    - operation:
        methods:
        - "DELETE"
EOF
```

DENY is evaluated before ALLOW (order: CUSTOM → DENY → ALLOW), so this policy blocks DELETE
regardless of any ALLOW policies. GET requests are unaffected because the DENY rule only matches
DELETE.

</details>

### Task 2: Grant cross-namespace read access (5 pts)

Create namespace `exam-monitor` with label `istio-injection=enabled`. In namespace `default`,
create an AuthorizationPolicy `allow-exam-monitor-productpage` targeting workload
`app: productpage` that permits `GET` requests from namespace `exam-monitor`. Deploy a pod named
`probe` (image `curlimages/curl:8.6.0`, command `sleep infinity`) in namespace `exam-monitor` and
verify it can reach `productpage` in namespace `default`.

**Time target:** 6 min

**Docs:** [Istio 1.31 — Authorization with HTTP](https://istio.io/v1.31/docs/tasks/security/authorization/authz-http/) (search: "namespace source authorization")

**Verify**

```bash
kubectl exec -n exam-monitor probe -- \
  curl http://productpage.default.svc.cluster.local:9080/productpage \
  -s -o /dev/null -w "%{http_code}\n"
# Expected: 200
```

<details>
<summary>Solution</summary>

```bash
# Create the monitoring namespace with injection enabled
kubectl create namespace exam-monitor
kubectl label namespace exam-monitor istio-injection=enabled

# Deploy the probe pod
kubectl run probe --image=curlimages/curl:8.6.0 \
  -n exam-monitor --restart=Never -- sleep infinity
kubectl wait --for=condition=ready pod/probe -n exam-monitor --timeout=60s

# Create the ALLOW policy targeting productpage
kubectl apply -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-exam-monitor-productpage
  namespace: default
spec:
  selector:
    matchLabels:
      app: productpage
  action: ALLOW
  rules:
  - from:
    - source:
        namespaces:
        - "exam-monitor"
    to:
    - operation:
        methods:
        - "GET"
EOF
```

The `allow-nothing` baseline denies all traffic unless an ALLOW policy matches. The new policy
explicitly allows GET from `exam-monitor` to `productpage`. The `namespaces` field requires STRICT
mTLS (active from the lab) so the sidecar can read the peer namespace.

</details>

### Task 3: Deny a specific service account (5 pts)

In namespace `default`, create an AuthorizationPolicy `deny-curl-ratings` targeting workload
`app: ratings` with `action: DENY` that blocks all requests from service account
`cluster.local/ns/default/sa/default` (the service account used by the `curl` test pod). The
existing `ratings-viewer` policy that allows `bookinfo-reviews` must remain in place.

**Time target:** 4 min

**Docs:** [Istio 1.31 — Authorization Policy reference](https://istio.io/v1.31/docs/reference/config/security/authorization-policy/) (search: "authorization policy principals deny")

**Verify**

```bash
# curl pod uses SA default/default — DENY matches — 403
kubectl exec -n default curl -- \
  curl http://ratings:9080/ratings/0 \
  -s -o /dev/null -w "%{http_code}\n"
# Expected: 403
```

<details>
<summary>Solution</summary>

```bash
kubectl apply -n default -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-curl-ratings
  namespace: default
spec:
  selector:
    matchLabels:
      app: ratings
  action: DENY
  rules:
  - from:
    - source:
        principals:
        - "cluster.local/ns/default/sa/default"
EOF
```

The `curl` pod was created with `kubectl run` without a `serviceAccountName`, so it uses the
namespace `default` service account (`default/default`). The DENY policy explicitly blocks that
principal. `principals` requires STRICT mTLS to propagate the peer identity.

</details>

### Task 4: Allow access via request header condition (5 pts)

In namespace `default`, create an AuthorizationPolicy `ratings-when-header` targeting workload
`app: ratings` with `action: ALLOW` that allows `GET` requests from any source when the HTTP
header `x-ratings-override` has value `allow`. Do not modify or delete `ratings-viewer`.

> **Note:** This task is independent of Task 3. If applying after Task 3, delete the
> `deny-curl-ratings` DENY policy first so it does not shadow the ALLOW rule:
> `kubectl delete authorizationpolicy deny-curl-ratings -n default --ignore-not-found`

**Time target:** 5 min

**Docs:** [Istio 1.31 — Authorization Policy reference](https://istio.io/v1.31/docs/reference/config/security/authorization-policy/) (search: "when condition request headers")

**Verify**

```bash
# curl pod (SA default/default) — no header — no ALLOW matches — 403
kubectl exec -n default curl -- \
  curl http://ratings:9080/ratings/0 \
  -s -o /dev/null -w "%{http_code}\n"
# Expected: 403

# With header — ratings-when-header ALLOW matches — 200
kubectl exec -n default curl -- \
  curl -H "x-ratings-override: allow" http://ratings:9080/ratings/0 \
  -s -o /dev/null -w "%{http_code}\n"
# Expected: 200
```

<details>
<summary>Solution</summary>

```bash
kubectl apply -n default -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: ratings-when-header
  namespace: default
spec:
  selector:
    matchLabels:
      app: ratings
  action: ALLOW
  rules:
  - to:
    - operation:
        methods:
        - "GET"
    when:
    - key: request.headers[x-ratings-override]
      values:
      - "allow"
EOF
```

The `when` field restricts the rule to requests where the header matches. Without the header,
no ALLOW policy matches for the `curl` pod (SA `default/default`), so the `allow-nothing`
baseline denies the request. With the header, `ratings-when-header` matches and permits it.

</details>

## Cleanup

```bash
kubectl delete namespace monitoring exam-monitor --ignore-not-found
kubectl delete authorizationpolicy allow-nothing details-viewer reviews-viewer \
  ratings-viewer productpage-viewer deny-post deny-delete-all \
  allow-exam-monitor-productpage deny-curl-ratings ratings-when-header \
  -n default --ignore-not-found
kubectl delete peerauthentication default -n default --ignore-not-found
kubectl delete -f \
  https://raw.githubusercontent.com/istio/istio/release-1.31/samples/bookinfo/platform/kube/bookinfo.yaml \
  --ignore-not-found
kubectl delete pod curl -n default --ignore-not-found
```

---

## Summary

In this lab you:

- Applied an empty ALLOW policy as a deny-all baseline.
- Incrementally opened access using workload-specific ALLOW policies with principal and method conditions.
- Confirmed that DENY policies override ALLOW policies.
- Used `istioctl x describe` to inspect the effective authorization policies on a workload.

## Solutions

<details>

<summary>Exercise 2.2 — Why 403 and not 404?</summary>

The Envoy sidecar intercepts the request before it reaches the application. When an
`AuthorizationPolicy` with `action: ALLOW` has no rules, no rule matches the request, so
authorization denies it. The `403 Forbidden` response comes from the Envoy proxy, not the
application. The application never sees the request.

</details>

<details>

<summary>Exercise 4.1 — DENY overrides ALLOW</summary>

A DENY policy always wins over an ALLOW policy. Even if you add a rule to an ALLOW policy that
explicitly permits POST, the DENY policy is evaluated first (CUSTOM → DENY → ALLOW), so POST
requests are still blocked.

</details>

---

## Related Topics

- [Authorization Policies](../../domains/03-securing-workloads/authorization-policies.md)
- [Mutual TLS and PeerAuthentication](../../domains/03-securing-workloads/mutual-tls-peer-authentication.md)
- [Lab 14 — JWT Authentication](./lab-14-jwt-authentication.md)
