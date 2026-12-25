# Mutual TLS and PeerAuthentication

## Overview

Mutual TLS (mTLS) is Istio's primary mechanism for securing service-to-service communication. Each
workload sidecar holds an X.509 SPIFFE certificate that encodes a service account identity
(`spiffe://<trust-domain>/ns/<namespace>/sa/<service-account>`). When two sidecars communicate,
they perform a mutual handshake: both sides present and verify certificates. The result is an
encrypted channel with verified identities on both ends.

The `PeerAuthentication` resource controls what mode a **server-side** workload enforces for
incoming connections. The client-side behaviour is handled automatically by Istio's auto-mTLS
feature (or explicitly via `DestinationRule`).

## Key Topics

### PeerAuthentication Modes

**`UNSET`** — Inherits the parent scope's mode. For a workload policy this means the namespace
policy; for a namespace policy it means the mesh-wide policy. If no ancestor sets a mode,
`PERMISSIVE` is used.

**`PERMISSIVE`** — Accepts both plaintext and mTLS connections. This is the default mesh-wide
behaviour and is useful during migration when not all clients have sidecars.

**`STRICT`** — Accepts only mTLS connections. The client must present a valid certificate.
Plaintext connections are rejected. Recommended for production namespaces once all workloads
are enrolled in the mesh.

**`DISABLE`** — Disables mTLS entirely; connections are plaintext. Not supported in ambient
mode.

### Scope and Precedence

PeerAuthentication policies are evaluated from narrowest to widest. A **workload-specific** policy
overrides a **namespace-wide** policy, which overrides the **mesh-wide** policy.

| Scope | How to target |
| --- | --- |
| Mesh-wide | `metadata.namespace: istio-system`, no `selector` |
| Namespace-wide | target namespace, no `selector` |
| Workload-specific | target namespace + `spec.selector.matchLabels` |
| Port-level | workload policy + `spec.portLevelMtls` |

Uniqueness rules: only one mesh-wide and one namespace-wide policy is active per scope; duplicates
are ignored. For workload-specific policies, the oldest matching policy wins.

### Port-Level mTLS

`portLevelMtls` overrides the workload-level mode for individual ports. The port number refers to
the **container port**, not the Kubernetes Service port. It requires a workload selector to be set.

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: httpbin-port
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
```

### Auto-mTLS and DestinationRule Interaction

Istio enables **auto-mTLS** by default: client sidecars automatically use mTLS when calling
workloads that have sidecars, and fall back to plaintext when calling non-mesh workloads. You do
not need a `DestinationRule` for this to work.

If you want to explicitly control the client-side TLS mode, set `trafficPolicy.tls.mode` in a
`DestinationRule`:

| `DestinationRule tls.mode` | Meaning |
| --- | --- |
| `ISTIO_MUTUAL` | Use Istio-provisioned certificates (identical to auto-mTLS) |
| `SIMPLE` | Standard one-way TLS with an explicit CA cert |
| `MUTUAL` | Mutual TLS with custom certificates |
| `DISABLE` | Plaintext, bypass auto-mTLS |

`ISTIO_MUTUAL` is the explicit equivalent of auto-mTLS. When you apply it, `istioctl x describe`
reports `Traffic Policy TLS Mode: ISTIO_MUTUAL`.

### Mesh-Wide STRICT Mode

Apply a mesh-wide STRICT policy to enforce mTLS everywhere:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
```

### Namespace-Wide STRICT Mode

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT
```

### Workload-Specific Policy

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: httpbin-strict
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  mtls:
    mode: STRICT
```

## Verifying mTLS

### istioctl x describe

The `istioctl experimental describe pod` (alias `istioctl x describe pod`) command shows the
effective policy for a pod, including whether the server enforces mTLS and what TLS mode clients
use:

```bash
istioctl x describe pod httpbin-7d4c7ccc9c-abcde -n foo
```

Look for the mTLS lines. In Istio 1.31.6 the output includes:

```text
Workload mTLS mode: STRICT
```

and, for the DestinationRule that applies, a line such as `Traffic Policy TLS Mode: ISTIO_MUTUAL`.

If there is a conflict (server enforces mTLS but client sends plaintext), the output shows:

```text
Pilot predicts TLS Conflict on pod...
Check DestinationRule and AuthenticationPolicy
```

### curl from a Non-Mesh Namespace

Create a namespace without sidecar injection and deploy a curl pod there:

```bash
kubectl create namespace legacy
kubectl run curl --image=curlimages/curl:8.6.0 -n legacy \
  --restart=Never -- sleep infinity
```

Send a request to a PERMISSIVE workload (should succeed):

```bash
kubectl exec -n legacy curl -- \
  curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"
```

After applying STRICT mode, the same request fails (exit code 56 / connection reset):

```bash
# Returns 000 — the connection is refused by the STRICT sidecar
kubectl exec -n legacy curl -- \
  curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"
```

### Using istioctl check-inject and proxy-status

```bash
# Check whether a pod has injection enabled
istioctl x check-inject -n foo

# See if proxies are in sync with istiod
istioctl proxy-status
```

## Minimal Example

Apply a namespace-wide STRICT policy and verify it rejects a non-mesh client:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: foo
spec:
  mtls:
    mode: STRICT
```

```bash
kubectl apply -f strict-pa.yaml
# From a sidecar-less pod in legacy — expect 000 (connection reset)
kubectl exec -n legacy curl -- \
  curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"
```

For a full walkthrough see [Lab 13 — Mutual TLS](../../labs/03-securing-workloads/lab-13-mutual-tls.md).

## Key Points to Remember

- **PeerAuthentication** controls the **server side** only. Client-side behaviour is auto-mTLS.
- **Narrowest scope wins**: workload > namespace > mesh-wide.
- **PERMISSIVE** is the default; use **STRICT** to enforce mTLS.
- **Port-level mTLS** requires a workload selector and uses the container port number.
- **DISABLE** is not supported in ambient mode.
- Use `istioctl x describe pod` to check effective mTLS mode and detect TLS conflicts.
- `DestinationRule tls.mode: ISTIO_MUTUAL` is the explicit form of auto-mTLS.
- A non-mesh (no sidecar) client to a STRICT workload returns HTTP `000` (connection reset).

## Exam Focus

- **Curriculum:** Securing workloads — configure mutual TLS peer authentication.
- **Typical task:** Apply a STRICT `PeerAuthentication` to namespace `prod`; verify that a sidecar-less pod in namespace `legacy` is rejected with HTTP `000`.
- **Fastest approach:**
  1. `kubectl apply -n prod -f - <<'EOF'` with a namespace-wide STRICT PeerAuthentication.
  2. `kubectl exec -n legacy <curl-pod> -c curl -- curl http://<service>.prod:<port>/... -s -o /dev/null -w "%{http_code}\n"` → `000`.
  3. Confirm: `istioctl x describe pod <pod> -n prod` shows mTLS STRICT.
- **Find it in the docs:** [Mutual TLS Migration](https://istio.io/v1.31/docs/tasks/security/authentication/mtls-migration/) (search: "PeerAuthentication STRICT")
- **Common traps:**
  - `portLevelMtls` uses the **container port**, not the Kubernetes Service port.
  - Narrowest scope wins: workload policy overrides namespace policy, which overrides mesh-wide.
  - `DestinationRule tls.mode: DISABLE` against a STRICT server returns 503 `UC` (upstream connection failure).
  - `DISABLE` mode is not supported in ambient mesh.
  - Duplicate namespace-wide or mesh-wide policies: only the oldest active policy is evaluated; additional ones are silently ignored.

## Study Resources

- [Istio 1.31 — PeerAuthentication reference](https://istio.io/v1.31/docs/reference/config/security/peer_authentication/)
- [Istio 1.31 — mTLS migration task](https://istio.io/v1.31/docs/tasks/security/authentication/mtls-migration/)
- [Istio 1.31 — Authentication policy task](https://istio.io/v1.31/docs/tasks/security/authentication/authn-policy/)
- [Istio 1.31 — Security concepts](https://istio.io/v1.31/docs/concepts/security/)

## Hands-On Practice

- [Lab 13 — Mutual TLS](../../labs/03-securing-workloads/lab-13-mutual-tls.md)
