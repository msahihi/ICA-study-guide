# Lab 20 — Broken Mesh Challenge

## Overview

This is an **unsupported, timed challenge**. You are given a script that applies five distinct faults to a bookinfo deployment. Your task is to find each fault using only `istioctl` and `kubectl`, explain the root cause, and fix it. No guided steps are provided — only hints in the collapsible sections below.

The exam is performance-based and time-limited. Practice working through these scenarios in under 45 minutes.

## Objectives

By the end of this lab you will be able to:

1. Identify an unresolvable VirtualService host reference.
2. Find and fix a missing DestinationRule subset.
3. Diagnose and resolve a STRICT mTLS / plaintext client conflict.
4. Remove an AuthorizationPolicy that is denying all traffic.
5. Fix a namespace that is missing its injection label.

## Prerequisites

- Istio **1.31.x** installed in sidecar mode on a Kubernetes **1.36** cluster (see [Environment Setup](../README.md)).
- `istioctl` 1.31.6 on your PATH.
- **Clean cluster** — bookinfo not yet deployed. The challenge script deploys it.

## Estimated Time

45 minutes.

---

## Challenge Setup

Apply the following manifest to inject all five faults at once. Read through it after you have attempted to find the faults yourself.

```bash
kubectl apply -f - <<'EOF'
# ── Namespace: bookinfo (injection label intentionally omitted) ──────────────
apiVersion: v1
kind: Namespace
metadata:
  name: bookinfo
---
# ── Bookinfo deployments and services ────────────────────────────────────────
# (use the upstream bookinfo manifests; apply separately before this script)
# kubectl apply -f istio-1.31.6/samples/bookinfo/platform/kube/bookinfo.yaml -n bookinfo
---
# FAULT 1: VirtualService references a host that does not exist
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: productpage
  namespace: bookinfo
spec:
  hosts:
    - productpage-v1          # wrong: should be "productpage"
  http:
    - route:
        - destination:
            host: productpage-v1   # wrong: should be "productpage"
            port:
              number: 9080
---
# FAULT 2: VirtualService routes to a subset that no DestinationRule defines
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: bookinfo
spec:
  hosts:
    - reviews
  http:
    - route:
        - destination:
            host: reviews
            subset: stable      # wrong: subset "stable" does not exist
            port:
              number: 9080
---
# FAULT 3: DestinationRule disables mTLS on ratings, while a STRICT
#           PeerAuthentication requires it
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: ratings
  namespace: bookinfo
spec:
  host: ratings
  trafficPolicy:
    tls:
      mode: DISABLE             # wrong: server is STRICT; client must use ISTIO_MUTUAL
---
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: ratings-strict
  namespace: bookinfo
spec:
  selector:
    matchLabels:
      app: ratings
  mtls:
    mode: STRICT
---
# FAULT 4: Deny-all AuthorizationPolicy on the details service
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: details-deny-all
  namespace: bookinfo
spec:
  selector:
    matchLabels:
      app: details
  action: DENY
  rules:
    - {}
---
# (Fault 5 is in the Namespace resource above: istio-injection label is absent)
EOF
```

> After applying the namespace manifest, apply the bookinfo application YAML:

```bash
kubectl apply -f istio-1.31.6/samples/bookinfo/platform/kube/bookinfo.yaml -n bookinfo
```

---

## Your Task

Identify and fix all five faults. For each fault:

1. State which resource is broken and why.
2. Apply the corrective change.
3. Verify the fix with `istioctl analyze`, `istioctl proxy-status`, or a live request.

**Suggested investigation order:**

```bash
# Start with the broadest signal
istioctl analyze --namespace bookinfo

# Check injection state
kubectl get pod -n bookinfo

# Check xDS sync
istioctl proxy-status

# Deploy sleep as a curl client (productpage container does not include curl)
kubectl apply -f istio-1.31.6/samples/sleep/sleep.yaml -n bookinfo
kubectl wait --for=condition=Ready pod -n bookinfo -l app=sleep --timeout=120s

# Test traffic from inside the mesh
SPOD=$(kubectl get pod -n bookinfo -l app=sleep \
  -o jsonpath='{.items[0].metadata.name}')
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://details:9080/details/1 -w "\nHTTP %{http_code}\n" -o /dev/null
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://ratings:9080/ratings/1 -w "\nHTTP %{http_code}\n" -o /dev/null
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://reviews:9080/reviews/1 -w "\nHTTP %{http_code}\n" -o /dev/null
```

---

## Hints (read only if stuck)

<details>

<summary>Hint — Fault 1</summary>

Run `istioctl analyze --namespace bookinfo` and look for IST0101 on the productpage VirtualService. The `hosts` field references a service that does not exist. Use `kubectl get svc -n bookinfo` to find the correct service name.

</details>

<details>

<summary>Hint — Fault 2</summary>

Run `istioctl analyze --namespace bookinfo` and look for IST0101 on the reviews VirtualService. The subset named `stable` is not defined in any DestinationRule. Either create a DestinationRule that defines this subset, or change the VirtualService to route to an existing subset (or remove the subset field entirely).

</details>

<details>

<summary>Hint — Fault 3</summary>

Send a request to `ratings` and check the access log on the client pod for a `UC` response flag. Run `istioctl x describe pod <ratings-pod>.bookinfo` to see the mTLS conflict warning. The PeerAuthentication requires STRICT mTLS but the DestinationRule sends plaintext.

</details>

<details>

<summary>Hint — Fault 4</summary>

Send a request to `details` and observe a 403. Run `kubectl logs <details-pod> -c istio-proxy | grep rbac`. The AuthorizationPolicy `details-deny-all` has an empty `rules: [{}]` block which matches all traffic and denies it.

</details>

<details>

<summary>Hint — Fault 5</summary>

Run `kubectl get pod -n bookinfo` and check the READY column. If pods show `1/1` instead of `2/2`, the sidecar was not injected. Run `kubectl get namespace bookinfo --show-labels` and confirm whether `istio-injection=enabled` is present.

</details>

---

## Solutions

<details>

<summary>Solution — Fault 1: Wrong VirtualService host</summary>

The VirtualService `productpage` references host `productpage-v1`, which is not a Kubernetes service. The productpage service is named `productpage`.

```bash
kubectl patch virtualservice productpage -n bookinfo \
  --type json -p '[
    {"op":"replace","path":"/spec/hosts/0","value":"productpage"},
    {"op":"replace","path":"/spec/http/0/route/0/destination/host","value":"productpage"}
  ]'
```

Verify:

```bash
istioctl analyze --namespace bookinfo
```

</details>

<details>

<summary>Solution — Fault 2: Missing DestinationRule subset</summary>

The reviews VirtualService routes to subset `stable`, but no DestinationRule defines this subset. Apply a DestinationRule that defines it, or change the VirtualService to remove the subset reference.

Option A — add the subset to a new DestinationRule:

```bash
cat <<'EOF' | kubectl apply -n bookinfo -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
    - name: stable
      labels:
        app: reviews
EOF
```

Option B — remove the subset from the VirtualService:

```bash
kubectl patch virtualservice reviews -n bookinfo \
  --type json -p '[
    {"op":"remove","path":"/spec/http/0/route/0/destination/subset"}
  ]'
```

</details>

<details>

<summary>Solution — Fault 3: mTLS mode mismatch on ratings</summary>

The ratings PeerAuthentication requires STRICT mTLS, but the DestinationRule `ratings` sends plaintext (`mode: DISABLE`). Fix the DestinationRule:

```bash
kubectl patch destinationrule ratings -n bookinfo \
  --type merge \
  -p '{"spec":{"trafficPolicy":{"tls":{"mode":"ISTIO_MUTUAL"}}}}'
```

Verify by sending a request and checking for a 200 with no `UC` flag in the access log.

</details>

<details>

<summary>Solution — Fault 4: Deny-all AuthorizationPolicy on details</summary>

The AuthorizationPolicy `details-deny-all` has `action: DENY` with an empty rules block, which matches all requests and denies them. Delete the policy:

```bash
kubectl delete authorizationpolicy details-deny-all -n bookinfo
```

Verify:

```bash
kubectl -n bookinfo exec "$SPOD" -- \
  curl -s http://details:9080/details/1 -w "\nHTTP %{http_code}\n" -o /dev/null
# Expected: HTTP 200
```

</details>

<details>

<summary>Solution — Fault 5: Missing injection label on the bookinfo namespace</summary>

The bookinfo namespace was created without the `istio-injection=enabled` label. Existing pods are not re-injected automatically.

```bash
# Add the label
kubectl label namespace bookinfo istio-injection=enabled

# Restart all deployments to trigger re-injection
kubectl -n bookinfo rollout restart deployment

# Confirm 2/2 containers per pod
kubectl get pod -n bookinfo
```

</details>

---

## Cleanup

```bash
kubectl delete namespace bookinfo
```

---

## Summary

In this challenge you found and fixed:

1. A VirtualService `hosts` field referencing a non-existent service (IST0101).
2. A VirtualService subset reference with no backing DestinationRule definition (IST0101).
3. A DestinationRule `tls.mode: DISABLE` conflicting with a STRICT PeerAuthentication (503 `UC`).
4. A deny-all AuthorizationPolicy blocking all traffic to the details service (403).
5. A namespace missing the `istio-injection=enabled` label, leaving pods without sidecars.

These five fault types cover the most common patterns on the ICA exam.

---

**Domain Reference:** [Troubleshooting](../../domains/04-troubleshooting/README.md)

**Back to Labs:** [04-troubleshooting Labs](README.md)
