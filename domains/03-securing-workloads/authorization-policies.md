# Authorization Policies

## Overview

`AuthorizationPolicy` is Istio's access control resource. It governs which requests a workload
accepts based on the caller's identity, the request attributes, and custom conditions. Policies
are additive within a scope: multiple policies on one workload combine. The evaluation order is
**CUSTOM → DENY → ALLOW**, and a request is denied unless it passes all relevant checks.

Authorization policies work at L4 (TCP) and L7 (HTTP). HTTP-only fields such as `methods`, `paths`,
and `hosts` are silently ignored for TCP workloads.

## Key Topics

### Actions

| Action | Meaning |
| --- | --- |
| `ALLOW` | Permit matching requests; requests that match no ALLOW policy are denied |
| `DENY` | Deny matching requests unconditionally |
| `AUDIT` | Flag matching requests for audit logging (does not allow or deny) |
| `CUSTOM` | Delegate decision to an external authorization provider |

### Evaluation Order

Istio evaluates policies in this exact order for every request:

1. **CUSTOM**: if any CUSTOM policy matches and its provider denies, the request is denied.
2. **DENY**: if any DENY policy matches, the request is denied.
3. **No ALLOW policies**: if the workload has no ALLOW policies, the request is allowed.
4. **ALLOW match**: if any ALLOW policy matches, the request is allowed.
5. **Otherwise**: the request is denied.

This means a DENY always overrides an ALLOW, and a workload with no policies is open by default.

### Empty-Spec Behaviour

The `spec` determines whether a policy allows or denies everything:

| Resource | Meaning |
| --- | --- |
| `action: ALLOW`, `rules: []` (or `rules` omitted) | *Allow-nothing*: denies all requests |
| `action: DENY`, single empty rule `- {}` | *Deny-all*: denies all requests |
| `action: ALLOW`, single empty rule `- {}` | *Allow-all*: allows all requests |

A common pattern is to start with an `allow-nothing` ALLOW policy and then add specific rules:

```yaml
# allow-nothing — every ALLOW rule that follows is additive
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-nothing
  namespace: default
spec:
  action: ALLOW
  # no rules field — matches nothing, so all requests are denied
```

### Rule Structure

A rule has three optional sub-fields: `from`, `to`, and `when`. All specified sub-fields must
match (AND logic). If a rule is empty (`{}`), it always matches.

**`from` — Source**

| Field | Requires | Description |
| --- | --- | --- |
| `principals` | mTLS | Service account identities (`cluster.local/ns/<ns>/sa/<sa>`) |
| `notPrincipals` | mTLS | Negation of principals |
| `requestPrincipals` | JWT | JWT-derived principal (`<iss>/<sub>`) |
| `notRequestPrincipals` | JWT | Negation of requestPrincipals |
| `namespaces` | mTLS | Source namespace |
| `notNamespaces` | mTLS | Negation of namespaces |
| `serviceAccounts` | mTLS | `<namespace>/<service-account>` (no wildcards) |
| `ipBlocks` | — | Source IP or CIDR |
| `remoteIpBlocks` | — | Original client IP from X-Forwarded-For |
| `trustDomains` | mTLS | Trust domain from the peer certificate (new in 1.31) |
| `notTrustDomains` | mTLS | Negation of trustDomains (new in 1.31) |

**`to` — Operation** (HTTP only fields)

| Field | Description |
| --- | --- |
| `hosts` | HTTP Host header (case-insensitive) |
| `ports` | Destination port |
| `methods` | HTTP method (`GET`, `POST`, etc.) |
| `paths` | URL path; supports `{*}` and `{**}` Envoy templates |

**`when` — Conditions**

Custom attribute conditions using Istio attribute names:

```yaml
when:
- key: request.headers[x-role]
  values:
  - "admin"
- key: request.auth.claims[groups]
  values:
  - "group1"
```

### ALLOW Policy Examples

Allow GET requests from the `productpage` service account:

```yaml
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
```

Allow any authenticated request (any valid JWT):

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-authenticated
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  action: ALLOW
  rules:
  - from:
    - source:
        requestPrincipals:
        - "*"
```

### DENY Policy Example

Deny POST requests from outside the `internal` namespace:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-external-post
  namespace: internal
spec:
  selector:
    matchLabels:
      app: payments
  action: DENY
  rules:
  - from:
    - source:
        notNamespaces:
        - "internal"
    to:
    - operation:
        methods:
        - "POST"
```

### CUSTOM Action and External Authorization

The CUSTOM action delegates the decision to an external authorization provider configured in
`MeshConfig.extensionProviders`:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: ext-authz
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  action: CUSTOM
  provider:
    name: my-opa-provider
  rules:
  - to:
    - operation:
        paths:
        - "/admin/*"
```

CUSTOM is evaluated before DENY and ALLOW. Only one CUSTOM provider can be specified per workload.

### Source trustDomains (New in 1.31)

The `trustDomains` field (and its negation `notTrustDomains`) matches the trust domain component
of a peer certificate. This is useful in multi-cluster or multi-mesh scenarios:

```yaml
from:
- source:
    trustDomains:
    - "cluster1.example.com"
    - "cluster2.example.com"
```

### Mesh-Wide vs. Namespace-Wide Scope

A policy in `istio-system` with no `selector` applies to all workloads in the mesh. A policy in a
target namespace with no `selector` applies to all workloads in that namespace.

### Ambient Mode — L4 and L7 Policy Attachment

In ambient mode, authorization is split between ztunnel (L4) and waypoints (L7):

- **L4 policies** (no HTTP fields): attach to ztunnel via a policy with no `selector` or with
  a namespace-level `selector`.
- **L7 policies** (HTTP fields: methods, paths, headers): must be attached to a **waypoint** using
  `targetRefs`:

```yaml
spec:
  targetRefs:
  - group: gateway.networking.k8s.io
    kind: Gateway
    name: waypoint
```

`selector`-based policies are ignored by waypoints. `targetRefs`-based policies are ignored by
sidecar proxies.

## Minimal Example

Apply a deny-all baseline (empty ALLOW spec), then add a targeted ALLOW rule:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-nothing
  namespace: default
spec:
  action: ALLOW    # no rules = deny all
```

Add a workload-scoped ALLOW to open one specific path:

```yaml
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
```

See [Lab 15 — Authorization Policies](../../labs/03-securing-workloads/lab-15-authorization-policies.md)
for the full incremental walkthrough including DENY policies and namespace-level conditions.

## Exam Focus

- **Curriculum:** Securing Workloads — Apply and validate `AuthorizationPolicy` (ALLOW, DENY, AUDIT,
  CUSTOM) for L4 and L7 access control.
- **Typical task:** "In namespace `default`, block all traffic with an `allow-nothing` policy, then
  allow `GET` requests to workload `app: payments` from service account `monitoring/prometheus`."
- **Fastest approach:**
  1. Apply `allow-nothing` (ALLOW, no rules) to establish the deny-all baseline in the namespace.
  2. `kubectl apply -n <ns> -f <allow-policy>.yaml` — ALLOW with `selector`, `from.principals`, `to.methods`.
  3. `kubectl exec <test-pod> -- curl http://<svc>:<port>/path -s -o /dev/null -w "%{http_code}"` to verify.
  4. `istioctl x describe pod <name> -n <ns>` to confirm which policies are active.
- **Find it in the docs:** [Istio 1.31 — AuthorizationPolicy reference](https://istio.io/v1.31/docs/reference/config/security/authorization-policy/)
  (search: "authorization policy").
- **Common traps:**
  - `action: ALLOW` with **no rules** = deny-all, not allow-all; `action: ALLOW` with one **empty
    rule** (`- {}`) = allow-all.
  - `principals` and `namespaces` require **STRICT mTLS** (`PeerAuthentication` with `mode: STRICT`);
    without it the sidecar cannot read the peer identity and the fields are silently ignored.
  - **DENY always overrides ALLOW** — there is no ALLOW rule that overrides a DENY.
  - A **namespace-scoped** policy (no `selector`) applies to all workloads in the namespace.
  - For **ambient L7 policies**, `selector` is ignored — use `targetRefs` pointing at the waypoint
    `Gateway`.

## Key Points to Remember

- **Evaluation order: CUSTOM → DENY → ALLOW.** DENY always wins over ALLOW.
- **No ALLOW policies on a workload** means that workload allows all requests (open by default).
- **Empty ALLOW spec** (`rules` omitted or empty list) = allow-nothing = deny all.
- **Empty ALLOW rule** (`- {}`) = allow-all.
- **DENY with empty rule** (`- {}`) = deny-all.
- `principals` and `namespaces` require mTLS; `requestPrincipals` requires JWT.
- Use `principals: ["*"]` to restrict to any authenticated (mTLS) caller.
- Use `requestPrincipals: ["*"]` to restrict to any JWT-authenticated caller.
- **trustDomains / notTrustDomains** (1.31) let you filter by the trust domain in the peer cert.
- For **ambient mode L7 policies**, use `targetRefs` pointing at the waypoint Gateway.
- Use `istioctl x describe pod` to see which authorization policies apply to a workload.

## Study Resources

- [Istio 1.31 — AuthorizationPolicy reference](https://istio.io/v1.31/docs/reference/config/security/authorization-policy/)
- [Istio 1.31 — Authorization task (HTTP)](https://istio.io/v1.31/docs/tasks/security/authorization/authz-http/)
- [Istio 1.31 — Authorization with JWT](https://istio.io/v1.31/docs/tasks/security/authorization/authz-jwt/)
- [Istio 1.31 — Security concepts](https://istio.io/v1.31/docs/concepts/security/)

## Hands-On Practice

- [Lab 15 — Authorization Policies](../../labs/03-securing-workloads/lab-15-authorization-policies.md)
