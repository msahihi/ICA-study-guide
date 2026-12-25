# Lab 19 — Troubleshooting the Data Plane

## Objectives

By the end of this lab you will be able to:

1. Use `istioctl proxy-config listener/route/cluster/endpoint` to trace a request through the Envoy pipeline.
2. Enable and read Envoy access logs to find response flags.
3. Interpret Envoy response flags (UF, UH, NR, URX, DC) and map them to root causes.
4. Change Envoy log levels with `istioctl proxy-config log` and read the debug output.
5. Use `istioctl x describe` to identify the first sign of a data-plane problem.

## Prerequisites

- Istio **1.31.x** installed in sidecar mode on a Kubernetes **1.36** cluster (see [Environment Setup](../README.md)).
- `istioctl` 1.31.6 on your PATH.
- Bookinfo deployed with sidecar injection enabled in a namespace named `bookinfo`.
- Access logs enabled on the bookinfo namespace (see Exercise 1.1).

## Estimated Time

50 minutes.

---

## Part 1 — Enable and Read Access Logs

### Exercise 1.1 — Enable Access Logging via Telemetry API

**Task:** Enable Envoy access logs for the bookinfo namespace using the Telemetry API.

**Commands:**

```bash
cat <<'EOF' | kubectl apply -n bookinfo -f -
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: access-log-bookinfo
spec:
  accessLogging:
    - providers:
        - name: envoy
EOF
```

Alternatively, enable logging globally at install time:

```bash
istioctl install --set meshConfig.accessLogFile=/dev/stdout
```

### Exercise 1.2 — Generate Traffic and Read Access Logs

**Task:** Deploy the sleep sample as a curl client, send traffic to reviews, and read the access log from the sidecar.

> **Note:** The productpage container does not include `curl`. Use the sleep sample as a traffic source instead.

**Commands:**

```bash
# Deploy the sleep sample as a curl client
kubectl apply -f istio-1.31.6/samples/sleep/sleep.yaml -n bookinfo
kubectl wait --for=condition=Ready pod -n bookinfo -l app=sleep --timeout=120s

PPOD=$(kubectl get pod -n bookinfo -l app=productpage \
  -o jsonpath='{.items[0].metadata.name}')

SPOD=$(kubectl get pod -n bookinfo -l app=sleep \
  -o jsonpath='{.items[0].metadata.name}')

# Send a request from inside the mesh
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://reviews:9080/reviews/1 -o /dev/null -w "%{http_code}\n"

# Read the access log from the reviews sidecar
RPOD=$(kubectl get pod -n bookinfo -l app=reviews,version=v1 \
  -o jsonpath='{.items[0].metadata.name}')

kubectl logs "$RPOD" -n bookinfo -c istio-proxy | tail -5
```

**Expected Output (access log line):**

```text
[...] "GET /reviews/1 HTTP/1.1" 200 - via_upstream - "-" 0 379 4 3 "-" "curl/8.x.x" "..." "reviews:9080" "10.x.x.x:9080" inbound|9080|| ...
```

**Questions:**

- What is the response code?
- What do the response flags field (second column after the status code) show?
- What does the `inbound|9080||` upstream cluster name indicate?

---

## Part 2 — Trace the Request Pipeline with proxy-config

### Exercise 2.1 — View Outbound Listeners on productpage

**Task:** List all outbound listeners on the productpage sidecar.

**Commands:**

```bash
istioctl proxy-config listener "$PPOD".bookinfo
```

Look for a listener on `0.0.0.0:9080` that matches requests to the reviews service.

### Exercise 2.2 — Inspect the Route for Port 9080

**Task:** Get the route configuration for the outbound 9080 listener.

**Commands:**

```bash
istioctl proxy-config route "$PPOD".bookinfo --name 9080
```

**Expected Output:**

```text
NAME     DOMAINS                               MATCH  VIRTUAL SERVICE
9080     reviews, reviews.bookinfo + 1 more    /*     reviews.bookinfo
```

**Questions:**

- Which VirtualService controls the routing for this listener?

### Exercise 2.3 — Inspect the Cluster

**Task:** View the cluster entry for the reviews service.

**Commands:**

```bash
istioctl proxy-config cluster "$PPOD".bookinfo \
  --fqdn reviews.bookinfo.svc.cluster.local
```

Look for the `SUBSET` column. If a DestinationRule defines subsets, each has a separate cluster entry.

### Exercise 2.4 — Inspect the Endpoints

**Task:** View the endpoints backing the reviews cluster.

**Commands:**

```bash
istioctl proxy-config endpoint "$PPOD".bookinfo \
  --cluster "outbound|9080||reviews.bookinfo.svc.cluster.local"
```

**Expected Output:**

```text
ENDPOINT         STATUS      OUTLIER CHECK  CLUSTER
10.244.x.x:9080  HEALTHY     OK             outbound|9080||reviews.bookinfo.svc.cluster.local
```

**Questions:**

- What would an UNHEALTHY status mean?
- What response flag would you see in the access log if all endpoints were unhealthy?

---

## Part 3 — Diagnose Response Flags

### Exercise 3.1 — Trigger an NC (No Cluster) Response

**Task:** Apply a VirtualService that routes reviews traffic to a subset that has no matching DestinationRule, then observe the `NC` response flag.

> **Note:** Deleting a VirtualService when a DestinationRule is present does not trigger an error — Istio falls back to the default passthrough cluster and traffic continues to succeed. The `NC` (No Cluster Found) flag appears when a VirtualService routes to a named subset that does not exist in any DestinationRule.

**Commands:**

```bash
# Save the original for later restoration
kubectl get virtualservice reviews -n bookinfo -o yaml > /tmp/reviews-vs.yaml

# Apply a VS that routes to a non-existent subset
cat <<'EOF' | kubectl apply -n bookinfo -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
    - reviews
  http:
    - route:
        - destination:
            host: reviews
            subset: nonexistent
            port:
              number: 9080
EOF

# Generate a request
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://reviews:9080/reviews/1 -o /dev/null -w "%{http_code}\n"

# Check the access log on the sleep sidecar (outbound side)
kubectl logs "$SPOD" -n bookinfo -c istio-proxy | tail -3
```

**Expected Output:**

```text
503
[...] "GET /reviews/1 HTTP/1.1" 503 NC cluster_not_found - ...
```

**Questions:**

- What does the `NC` flag mean?
- How is this different from `UH`?

### Exercise 3.2 — Restore the VirtualService

**Commands:**

```bash
kubectl apply -f /tmp/reviews-vs.yaml
```

### Exercise 3.3 — Trigger a UC (Upstream Connection Termination) with mTLS Mismatch

**Task:** Apply a STRICT PeerAuthentication to reviews, then apply a DestinationRule that disables mTLS on the client side. Observe `UC` in the access log.

> **Note:** When the server enforces STRICT mTLS and the client sends plaintext, the server resets the connection during the TLS handshake. This produces the `UC` (Upstream Connection termination) flag and a `upstream_reset_before_response_started{connection_termination}` detail in the access log.

**Commands:**

```bash
cat <<'EOF' | kubectl apply -n bookinfo -f -
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: reviews-strict
spec:
  selector:
    matchLabels:
      app: reviews
  mtls:
    mode: STRICT
EOF

cat <<'EOF' | kubectl apply -n bookinfo -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews-disable-tls
spec:
  host: reviews
  trafficPolicy:
    tls:
      mode: DISABLE
EOF

# Send a request and check the access log
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://reviews:9080/reviews/1 -o /dev/null -w "%{http_code}\n"

kubectl logs "$SPOD" -n bookinfo -c istio-proxy | tail -3
```

**Expected Output:**

```text
503
[...] "GET /reviews/1 HTTP/1.1" 503 UC upstream_reset_before_response_started{connection_termination} ...
```

**Questions:**

- What does `UC` mean?
- How would you fix this without changing the PeerAuthentication?

### Exercise 3.4 — Fix the mTLS Mismatch

**Task:** Update the DestinationRule to use `ISTIO_MUTUAL` to match the STRICT PeerAuthentication.

**Commands:**

```bash
kubectl patch destinationrule reviews-disable-tls -n bookinfo \
  --type merge \
  -p '{"spec":{"trafficPolicy":{"tls":{"mode":"ISTIO_MUTUAL"}}}}'

kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://reviews:9080/reviews/1 -o /dev/null -w "%{http_code}\n"
```

**Expected Output:**

```text
200
```

---

## Part 4 — Change Log Levels and Debug a 403

### Exercise 4.1 — Apply a Deny AuthorizationPolicy

**Task:** Apply a deny-all AuthorizationPolicy to the ratings service and observe the 403.

**Commands:**

```bash
cat <<'EOF' | kubectl apply -n bookinfo -f -
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: ratings-deny
spec:
  selector:
    matchLabels:
      app: ratings
  action: DENY
  rules:
    - {}
EOF

# Try to reach ratings from inside the mesh
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://ratings:9080/ratings/1 -o /dev/null -w "%{http_code}\n"
```

**Expected Output:**

```text
403
```

### Exercise 4.2 — Enable RBAC Debug Logging

**Task:** Raise the RBAC log level on the ratings pod and re-read the logs.

**Commands:**

```bash
RATPOD=$(kubectl get pod -n bookinfo -l app=ratings \
  -o jsonpath='{.items[0].metadata.name}')

istioctl proxy-config log "$RATPOD".bookinfo --level rbac:debug

kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://ratings:9080/ratings/1 -o /dev/null -w "%{http_code}\n"

kubectl logs "$RATPOD" -n bookinfo -c istio-proxy | grep -i rbac
```

**Expected Output:**

```text
...debug  envoy rbac ...  enforced denied, matched policy ns[bookinfo]-policy[ratings-deny]-rule[0]...
```

### Exercise 4.3 — Reset Log Level

**Commands:**

```bash
istioctl proxy-config log "$RATPOD".bookinfo -r
```

---

## Part 5 — Use istioctl x describe

### Exercise 5.1 — Describe the ratings Pod

**Task:** Use `istioctl x describe` to see a summary of all Istio config applying to ratings.

**Commands:**

```bash
istioctl x describe pod "$RATPOD".bookinfo
```

Review the output for:

- The service(s) that select this pod.
- PeerAuthentication mode.
- AuthorizationPolicy summary.

---

## Exam-Style Tasks

### Task 1: Fix 503 NC — VirtualService routes to undefined subset (5 pts)

**Setup (not part of the task):**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: details
  namespace: bookinfo
spec:
  hosts:
    - details
  http:
    - route:
        - destination:
            host: details
            subset: stable
            port:
              number: 9080
EOF
```

Customers report `503 NC cluster_not_found` when accessing `details` in `bookinfo`. Find the cause and fix it.

**Time target:** 5 min

**Docs:** [Traffic Management Problems](https://istio.io/v1.31/docs/ops/common-problems/network-issues/) (search: "NC cluster not found 503")

**Verify:**

```bash
SPOD=$(kubectl get pod -n bookinfo -l app=sleep -o jsonpath='{.items[0].metadata.name}')
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://details:9080/details/1 -o /dev/null -w "%{http_code}\n"
# 200
istioctl analyze --namespace bookinfo
# ✔ No validation issues found when analyzing namespace: bookinfo.
```

<details><summary>Solution</summary>

The VirtualService routes `details` traffic to subset `stable`, but no DestinationRule defines that subset → `NC` (no cluster found) on the client proxy.

Option A — delete the VirtualService (fastest):

```bash
kubectl delete virtualservice details -n bookinfo
```

Option B — add the missing DestinationRule:

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: details
  namespace: bookinfo
spec:
  host: details
  subsets:
    - name: stable
      labels:
        version: v1
EOF
```

Confirm with `istioctl analyze --namespace bookinfo` and re-run the curl to verify 200.

</details>

---

### Task 2: Fix 503 UC — mTLS mismatch on productpage (5 pts)

**Setup (not part of the task):**

```bash
kubectl apply -f - <<EOF
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: productpage-strict
  namespace: bookinfo
spec:
  selector:
    matchLabels:
      app: productpage
  mtls:
    mode: STRICT
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: productpage-notls
  namespace: bookinfo
spec:
  host: productpage
  trafficPolicy:
    tls:
      mode: DISABLE
EOF
```

Customers report `503 UC` when accessing `productpage` from within `bookinfo`. Find the cause and fix it without changing the PeerAuthentication.

**Time target:** 6 min

**Docs:** [Mutual TLS Migration](https://istio.io/v1.31/docs/tasks/security/authentication/mtls-migration/) (search: "STRICT mTLS UC 503")

**Verify:**

```bash
SPOD=$(kubectl get pod -n bookinfo -l app=sleep -o jsonpath='{.items[0].metadata.name}')
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://productpage:9080/productpage -o /dev/null -w "%{http_code}\n"
# 200
kubectl logs "$SPOD" -n bookinfo -c istio-proxy | tail -3
# 200 response code, no UC flag
```

<details><summary>Solution</summary>

`productpage-strict` enforces STRICT mTLS on `productpage`, but `productpage-notls` sends `tls.mode: DISABLE` from the client. The server resets the plaintext connection — Envoy records `UC`.

Fix by changing the DestinationRule to `ISTIO_MUTUAL`:

```bash
kubectl patch destinationrule productpage-notls -n bookinfo \
  --type merge \
  -p '{"spec":{"trafficPolicy":{"tls":{"mode":"ISTIO_MUTUAL"}}}}'
```

After verifying the 200 response, clean up the task resources to avoid affecting subsequent tasks:

```bash
kubectl delete peerauthentication productpage-strict -n bookinfo
kubectl delete destinationrule productpage-notls -n bookinfo
```

</details>

---

### Task 3: Fix 403 RBAC — AuthorizationPolicy denies reviews traffic (5 pts)

**Setup (not part of the task):**

```bash
kubectl apply -f - <<EOF
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: reviews-deny-all
  namespace: bookinfo
spec:
  selector:
    matchLabels:
      app: reviews
  action: DENY
  rules:
    - {}
EOF
```

Customers report `403 RBAC: access denied` on `reviews` in `bookinfo`. Identify the policy causing the denial and remove it.

**Time target:** 5 min

**Docs:** [Authorization Policy](https://istio.io/v1.31/docs/reference/config/security/authorization-policy/) (search: "AuthorizationPolicy DENY")

**Verify:**

```bash
SPOD=$(kubectl get pod -n bookinfo -l app=sleep -o jsonpath='{.items[0].metadata.name}')
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://reviews:9080/reviews/1 -o /dev/null -w "%{http_code}\n"
# 200
```

<details><summary>Solution</summary>

```bash
# Step 1 — identify the policy with RBAC debug logs
RPOD=$(kubectl get pod -n bookinfo -l app=reviews,version=v1 \
  -o jsonpath='{.items[0].metadata.name}')
istioctl proxy-config log "$RPOD".bookinfo --level rbac:debug

SPOD=$(kubectl get pod -n bookinfo -l app=sleep -o jsonpath='{.items[0].metadata.name}')
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://reviews:9080/reviews/1 -o /dev/null
kubectl logs "$RPOD" -n bookinfo -c istio-proxy | grep -i "denied\|rbac"
# enforced denied, matched policy ... reviews-deny-all ...

# Step 2 — reset log level
istioctl proxy-config log "$RPOD".bookinfo -r

# Step 3 — remove the deny policy
kubectl delete authorizationpolicy reviews-deny-all -n bookinfo
```

</details>

---

### Task 4: Fix 503 UH — subset label matches no pods (5 pts)

**Setup (not part of the task):**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: ratings-subsets
  namespace: bookinfo
spec:
  host: ratings
  subsets:
    - name: v2
      labels:
        version: v2
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings-v2
  namespace: bookinfo
spec:
  hosts:
    - ratings
  http:
    - route:
        - destination:
            host: ratings
            subset: v2
            port:
              number: 9080
EOF
```

Customers report `503 UH` on `ratings` in `bookinfo`. Use `istioctl proxy-config endpoint` to trace the pipeline. Find the cause and fix it.

**Time target:** 6 min

**Docs:** [Debugging Envoy and Istiod](https://istio.io/v1.31/docs/ops/diagnostic-tools/proxy-cmd/) (search: "proxy-config endpoint UH healthy")

**Verify:**

```bash
SPOD=$(kubectl get pod -n bookinfo -l app=sleep -o jsonpath='{.items[0].metadata.name}')
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://ratings:9080/ratings/1 -o /dev/null -w "%{http_code}\n"
# 200
```

<details><summary>Solution</summary>

Trace the pipeline from the sleep pod:

```bash
SPOD=$(kubectl get pod -n bookinfo -l app=sleep -o jsonpath='{.items[0].metadata.name}')

# Step 1 — confirm no healthy endpoints for the v2 subset
istioctl proxy-config endpoint "$SPOD".bookinfo \
  --cluster "outbound|9080|v2|ratings.bookinfo.svc.cluster.local"
# No entries — no pod has label version=v2

# Step 2 — check actual pod labels
kubectl get pods -n bookinfo -l app=ratings --show-labels
# version=v1 only
```

No pod carries label `version=v2`. Fix by correcting the DestinationRule subset label to match running pods, then removing the VirtualService override:

```bash
kubectl delete virtualservice ratings-v2 -n bookinfo
kubectl delete destinationrule ratings-subsets -n bookinfo
```

</details>

---

## Cleanup

```bash
kubectl delete peerauthentication reviews-strict -n bookinfo
kubectl delete destinationrule reviews-disable-tls -n bookinfo
kubectl delete authorizationpolicy ratings-deny -n bookinfo
kubectl delete telemetry access-log-bookinfo -n bookinfo
kubectl delete -f istio-1.31.6/samples/sleep/sleep.yaml -n bookinfo
rm -f /tmp/reviews-vs.yaml
```

---

## Summary

In this lab you:

- Enabled access logs and interpreted response flags (`NC`, `UC`, `-`).
- Traced a request through the proxy pipeline with `istioctl proxy-config listener/route/cluster/endpoint`.
- Triggered and diagnosed a 503 UC from an mTLS mismatch, then fixed it.
- Used `istioctl proxy-config log` to raise the RBAC log level and confirmed a 403 denial.
- Used `istioctl x describe` to get a configuration summary for a pod.

---

## Solutions

<details>

<summary>Exercise 2.4 — What response flag appears when all endpoints are unhealthy?</summary>

The `UH` (no healthy Upstream Hosts) flag appears in the access log. This happens when all pods backing a service fail their health checks or when the DestinationRule defines a subset that matches no running pods. The HTTP status code is typically 503.

</details>

<details>

<summary>Exercise 3.3 — How to fix UC without changing the PeerAuthentication?</summary>

Change the DestinationRule `trafficPolicy.tls.mode` from `DISABLE` to `ISTIO_MUTUAL`. This tells the client-side Envoy to initiate mTLS, which the server's STRICT PeerAuthentication requires. Never disable mTLS on the DestinationRule while the server enforces STRICT mode.

</details>

---

**Next Lab:** [Lab 20 — Broken Mesh Challenge](lab-20-broken-mesh-challenge.md)

**Domain Reference:** [Troubleshooting the Data Plane](../../domains/04-troubleshooting/troubleshooting-data-plane.md)
