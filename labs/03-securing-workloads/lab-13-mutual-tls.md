# Lab 13 — Mutual TLS

> **Exam environment note:** Downloading application manifests from `raw.githubusercontent.com` is lab setup only; GitHub is not available on exam hosts. On the exam, workloads are pre-deployed.

## Objectives

By the end of this lab you will be able to:

1. Apply a mesh-wide PERMISSIVE `PeerAuthentication` policy and verify that both mTLS and plaintext connections work.
2. Apply a namespace-wide STRICT `PeerAuthentication` and confirm that non-mesh clients are rejected.
3. Add a workload-specific policy that overrides the namespace policy for one service.
4. Configure port-level mTLS to disable encryption on a specific container port.
5. Use `istioctl x describe` to inspect the effective mTLS mode for a workload.

## Prerequisites

- Istio 1.31.6 installed in sidecar mode.
- Kubernetes 1.36 on a kind cluster named `ica`.
- `kubectl` and `istioctl` on your PATH.
- `httpbin` deployed in namespace `foo` with sidecar injection enabled.
- `curl` pod deployed in namespace `foo` (sidecar-injected) and namespace `legacy` (no sidecar).

## Estimated Time

45 minutes

---

## Part 1 — Deploy the Test Environment

### Exercise 1.1 — Create Namespaces and Deploy Applications

**Task:** Create namespaces `foo` and `legacy`, deploy `httpbin` in `foo` with sidecar injection,
and deploy a plain `curl` pod in `legacy` without a sidecar.

**Commands:**

```bash
# Create namespaces
kubectl create namespace foo
kubectl label namespace foo istio-injection=enabled

kubectl create namespace legacy
# No istio-injection label on legacy

# Deploy httpbin in foo
kubectl apply -n foo -f \
  https://raw.githubusercontent.com/istio/istio/release-1.31/samples/httpbin/httpbin.yaml

# Deploy curl in foo (sidecar-injected)
kubectl apply -n foo -f \
  https://raw.githubusercontent.com/istio/istio/release-1.31/samples/curl/curl.yaml

# Deploy curl in legacy (no sidecar)
kubectl apply -n legacy -f \
  https://raw.githubusercontent.com/istio/istio/release-1.31/samples/curl/curl.yaml
```

**Expected Output:**

```text
namespace/foo created
namespace/foo labeled
namespace/legacy created
deployment.apps/httpbin created
...
```

**Questions:**

- How many containers does `kubectl get pod -n foo -l app=httpbin` show for the httpbin pod? (Answer: 2 — app + `istio-proxy`)
- How many containers does the curl pod in `legacy` have? (Answer: 1 — no sidecar)

---

## Part 2 — PERMISSIVE Mode (Default)

### Exercise 2.1 — Verify Default PERMISSIVE Behaviour

**Task:** With no `PeerAuthentication` policy, confirm that both the sidecar-injected and non-mesh
clients can reach `httpbin`.

**Commands:**

```bash
# From the sidecar-injected curl in foo
kubectl exec -n foo \
  "$(kubectl get pod -n foo -l app=curl -o jsonpath='{.items[0].metadata.name}')" \
  -c curl -- curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"

# From the non-mesh curl in legacy
kubectl exec -n legacy \
  "$(kubectl get pod -n legacy -l app=curl -o jsonpath='{.items[0].metadata.name}')" \
  -c curl -- curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"
```

**Expected Output:**

```text
200
200
```

**Questions:**

- Why can the `legacy` curl (no sidecar) reach `httpbin.foo`?
- Run `istioctl x describe pod <httpbin-pod> -n foo` and find the mTLS line. What does it say?

---

## Part 3 — Namespace-Wide STRICT Mode

### Exercise 3.1 — Apply STRICT PeerAuthentication to Namespace `foo`

**Task:** Create a `PeerAuthentication` policy that enforces STRICT mTLS for all workloads in `foo`.

**Commands:**

```bash
kubectl apply -n foo -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: foo
spec:
  mtls:
    mode: STRICT
EOF
```

**Expected Output:**

```text
peerauthentication.security.istio.io/default created
```

### Exercise 3.2 — Verify Non-Mesh Client Is Rejected

**Commands:**

```bash
# From legacy (no sidecar) — expect failure
kubectl exec -n legacy \
  "$(kubectl get pod -n legacy -l app=curl -o jsonpath='{.items[0].metadata.name}')" \
  -c curl -- curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"

# From foo (sidecar-injected) — expect 200
kubectl exec -n foo \
  "$(kubectl get pod -n foo -l app=curl -o jsonpath='{.items[0].metadata.name}')" \
  -c curl -- curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"
```

**Expected Output:**

```text
000
200
```

**Questions:**

- What does the `000` response code mean?
- Why does the `curl` pod in `foo` still succeed?

---

## Part 4 — Workload-Specific Override

### Exercise 4.1 — Re-enable PERMISSIVE for One Workload

**Task:** Add a workload-specific `PeerAuthentication` for `httpbin` that sets PERMISSIVE mode,
overriding the namespace-wide STRICT policy.

**Commands:**

```bash
kubectl apply -n foo -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: httpbin-permissive
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  mtls:
    mode: PERMISSIVE
EOF
```

Verify that the `legacy` client can reach `httpbin` again:

```bash
kubectl exec -n legacy \
  "$(kubectl get pod -n legacy -l app=curl -o jsonpath='{.items[0].metadata.name}')" \
  -c curl -- curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"
```

**Expected Output:**

```text
200
```

---

## Part 5 — Port-Level mTLS

### Exercise 5.1 — Disable mTLS on Port 8080

**Task:** Remove the workload override and instead configure the STRICT namespace policy with a
port-level exception that disables mTLS on port 8080.

```bash
kubectl delete peerauthentication httpbin-permissive -n foo

kubectl apply -n foo -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: httpbin-portlevel
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  mtls:
    mode: STRICT
  portLevelMtls:
    "8080":
      mode: DISABLE
EOF
```

**Questions:**

- What happens to requests on port 8000 from `legacy`? (The service port 8000 maps to container
  port 8080. Because `portLevelMtls` applies to the container port, disabling mTLS on 8080 means
  plaintext connections are allowed even via service port 8000 — the legacy client gets 200.)
- What would happen to a container port that is NOT listed in `portLevelMtls`? (STRICT applies
  to all unlisted container ports.)

---

## Challenge Exercise

**Scenario:** You are migrating the `payments` namespace to strict mTLS. The `billing` service in
the `payments` namespace still communicates with an external system that cannot do mTLS.

**Requirements:**

1. Apply STRICT mTLS mesh-wide.
2. Create a workload-specific PERMISSIVE policy for the `billing` service only.
3. Verify that other workloads in `payments` reject plaintext connections.
4. Verify that `billing` accepts plaintext connections.

**Hints:**

- Create a namespace `payments`, label it for sidecar injection, deploy two services.
- Mesh-wide STRICT goes in `istio-system` with no selector.
- The workload override uses `spec.selector.matchLabels: {app: billing}`.

---

## Exam-Style Tasks

### Task 1: Enforce STRICT mTLS mesh-wide (5 pts)

A namespace-wide STRICT `PeerAuthentication` named `default` already exists in `foo`. In addition, apply a **mesh-wide** `PeerAuthentication` named `mesh-strict` in namespace `istio-system` (no `selector`) with `mode: STRICT`. Use `istioctl x describe pod` on the `httpbin` pod in `foo` to confirm the effective mTLS mode is STRICT.

**Time target:** 5 min

**Docs:** [Mutual TLS Migration](https://istio.io/v1.31/docs/tasks/security/authentication/mtls-migration/) (search: "PeerAuthentication STRICT mesh-wide")

**Verify**

```bash
HTTPBIN_POD=$(kubectl get pod -n foo -l app=httpbin -o jsonpath='{.items[0].metadata.name}')
istioctl x describe pod "$HTTPBIN_POD" -n foo | grep -i mtls
# Expected output includes: Workload mTLS mode: STRICT
```

<details><summary>Solution</summary>

```bash
kubectl apply -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: mesh-strict
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
EOF

HTTPBIN_POD=$(kubectl get pod -n foo -l app=httpbin -o jsonpath='{.items[0].metadata.name}')
istioctl x describe pod "$HTTPBIN_POD" -n foo | grep -i mtls
```

The namespace-wide policy in `foo` takes precedence over the mesh-wide policy for workloads in `foo`. Both enforce STRICT here, so the effective mode is STRICT.

</details>

---

### Task 2: Delete workload policy and verify namespace STRICT takes effect (4 pts)

The `PeerAuthentication` named `httpbin-portlevel` in namespace `foo` currently allows plaintext connections to the `httpbin` container on port 8080 (via `portLevelMtls`). Delete it. Verify that the non-mesh `curl` in namespace `legacy` is now rejected by `httpbin.foo:8000` with HTTP `000`.

**Time target:** 4 min

**Docs:** [Authentication Policy](https://istio.io/v1.31/docs/tasks/security/authentication/authn-policy/) (search: "PeerAuthentication workload selector")

**Verify**

```bash
kubectl exec -n legacy \
  "$(kubectl get pod -n legacy -l app=curl -o jsonpath='{.items[0].metadata.name}')" \
  -c curl -- curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"
# Expected: 000
```

<details><summary>Solution</summary>

```bash
kubectl delete peerauthentication httpbin-portlevel -n foo

kubectl exec -n legacy \
  "$(kubectl get pod -n legacy -l app=curl -o jsonpath='{.items[0].metadata.name}')" \
  -c curl -- curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"
# Output: 000
```

After deleting the workload policy, the namespace-wide `default` STRICT policy is the most specific matching policy. It requires mTLS on all ports, so the plaintext connection from the sidecar-less `legacy` curl is rejected.

</details>

---

### Task 3: Re-enable plaintext on a specific port via port-level mTLS (5 pts)

Starting from a state where `httpbin-portlevel` does not exist in namespace `foo` (delete it first if it does): apply a `PeerAuthentication` named `httpbin-port-exam` in namespace `foo`, targeting `app: httpbin`, with `mode: STRICT` and a `portLevelMtls` exception that sets `mode: DISABLE` on container port `8080`. Verify that the non-mesh `curl` in `legacy` can now reach `httpbin.foo:8000` with HTTP 200.

**Time target:** 6 min

**Docs:** [Authentication Policy](https://istio.io/v1.31/docs/tasks/security/authentication/authn-policy/) (search: "portLevelMtls")

**Verify**

```bash
kubectl exec -n legacy \
  "$(kubectl get pod -n legacy -l app=curl -o jsonpath='{.items[0].metadata.name}')" \
  -c curl -- curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"
# Expected: 200
```

<details><summary>Solution</summary>

```bash
# Remove any conflicting workload policy first
kubectl delete peerauthentication httpbin-portlevel -n foo --ignore-not-found

kubectl apply -n foo -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: httpbin-port-exam
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  mtls:
    mode: STRICT
  portLevelMtls:
    "8080":
      mode: DISABLE
EOF
```

`portLevelMtls` overrides the workload-level mode for the specified **container port** (not the Kubernetes Service port). The httpbin Service port 8000 maps to container port 8080. Setting that port to `DISABLE` allows plaintext connections from non-mesh clients.

</details>

---

## Cleanup

```bash
kubectl delete namespace foo legacy
kubectl delete peerauthentication default mesh-strict -n istio-system --ignore-not-found
```

---

## Summary

In this lab you:

- Confirmed the default PERMISSIVE behaviour allows both sidecar and non-mesh clients.
- Applied STRICT mTLS at namespace scope and observed non-mesh clients being rejected.
- Used a workload-specific policy to override the namespace policy.
- Configured port-level mTLS exceptions.
- Used `istioctl x describe` to inspect the effective mTLS mode.

## Solutions

<details>

<summary>Exercise 3.2 — Why does the legacy client get 000?</summary>

The `legacy` curl pod has no Istio sidecar. When it sends a plaintext TCP connection to
`httpbin.foo`, the httpbin sidecar is configured in STRICT mode and expects a valid TLS ClientHello
with a client certificate. The sidecar rejects the plaintext connection immediately, resulting in a
connection reset, which curl reports as HTTP code `000`.

</details>

<details>

<summary>Challenge — Mesh-wide STRICT with workload override</summary>

```bash
# Step 1: Apply mesh-wide STRICT
kubectl apply -n istio-system -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
EOF

# Step 2: Apply workload PERMISSIVE for billing
kubectl apply -n payments -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: billing-permissive
  namespace: payments
spec:
  selector:
    matchLabels:
      app: billing
  mtls:
    mode: PERMISSIVE
EOF
```

</details>

---

## Related Topics

- [Mutual TLS and PeerAuthentication](../../domains/03-securing-workloads/mutual-tls-peer-authentication.md)
- [Lab 15 — Authorization Policies](./lab-15-authorization-policies.md)
