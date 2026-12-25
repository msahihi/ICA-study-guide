# JWT Request Authentication

## Overview

Request authentication in Istio validates JSON Web Tokens (JWTs) carried in HTTP requests. The
`RequestAuthentication` resource tells Istio which token issuers are trusted and how to fetch their
public keys. When a request arrives with a JWT, Istio validates the signature and expiry; if
validation fails the request is rejected with 401.

A critical gotcha: **`RequestAuthentication` alone does not reject requests that carry no token.**
Requests without a JWT pass through, but they carry no authenticated identity. To enforce that a
JWT is required, you must add an `AuthorizationPolicy` that checks `requestPrincipals`.

## Key Topics

### RequestAuthentication Resource

**API version:** `security.istio.io/v1`

```yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: jwt-example
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  jwtRules:
  - issuer: "testing@secure.istio.io"
    jwksUri: "https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/jwks.json"
```

### jwtRules Fields

| Field | Required | Description |
| --- | --- | --- |
| `issuer` | Yes | Must match the `iss` claim in the token |
| `audiences` | No | Accepted audience values; if empty the service name is accepted |
| `jwksUri` | Conditional | URL of the public key set (use this OR `jwks`) |
| `jwks` | Conditional | Inline JWKS JSON (use this OR `jwksUri`) |
| `fromHeaders` | No | Custom header name and optional prefix to extract the token from |
| `forwardOriginalToken` | No | When `true`, keeps the original token in the upstream request (default: `false`) |

### fromHeaders — Custom Token Location

By default Istio looks for the token in the `Authorization: Bearer <token>` header. Use
`fromHeaders` to specify a different header:

```yaml
jwtRules:
- issuer: "testing@secure.istio.io"
  jwksUri: "https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/jwks.json"
  fromHeaders:
  - name: "x-custom-jwt"
    prefix: "JWT "
```

If the header is present but the prefix does not match, the token is treated as invalid (401).

### Scope: selector vs. targetRefs

A `RequestAuthentication` policy applies to workloads matched by `selector` in its namespace. A
policy in `istio-system` with no `selector` applies to all workloads in the mesh.

For waypoints (ambient mode) or Gateways, use `targetRefs` instead:

```yaml
spec:
  targetRefs:
  - group: gateway.networking.k8s.io
    kind: Gateway
    name: httpbin-gateway
```

You cannot set both `selector` and `targetRefs` in the same policy.

### Why RequestAuthentication Alone Is Not Enough

```text
RequestAuthentication only validates tokens that ARE present.
Requests with no token: accepted, no identity.
Requests with invalid token: rejected with 401.
Requests with valid token: accepted, identity set.
```

To block requests that carry no token, add an `AuthorizationPolicy` with `action: DENY` and
`notRequestPrincipals: ["*"]`, or use `action: ALLOW` with `requestPrincipals: ["*"]`:

```yaml
# DENY approach: deny requests with no JWT principal
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: require-jwt
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  action: DENY
  rules:
  - from:
    - source:
        notRequestPrincipals:
        - "*"
```

Alternatively, use an ALLOW policy with `requestPrincipals`:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: require-jwt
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
        - "testing@secure.istio.io/testing@secure.istio.io"
```

### Request Principal Format

Istio builds the request principal by joining the token's `iss` and `sub` claims with `/`:

```text
requestPrincipal = <iss> + "/" + <sub>
```

For the sample token (both `iss` and `sub` are `testing@secure.istio.io`):

```text
testing@secure.istio.io/testing@secure.istio.io
```

Use `requestPrincipals: ["*"]` to allow any authenticated principal regardless of issuer/subject.

### Claim-Based Authorization Conditions

After validating a JWT, Istio exposes claims via `request.auth.claims`. Use these in
`AuthorizationPolicy` conditions:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: require-group1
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
    when:
    - key: request.auth.claims[groups]
      values:
      - "group1"
```

The `scope` and `permission` claims are always split on whitespace. For other claims use
`spaceDelimitedClaims` in the `JWTRule` to enable whitespace splitting.

### Istio Sample JWT Issuer

The official Istio documentation uses these sample values for testing:

| Item | Value |
| --- | --- |
| Issuer | `testing@secure.istio.io` |
| JWKS URI | `https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/jwks.json` |
| Demo token | `https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/demo.jwt` |

Download and test:

```bash
TOKEN=$(curl -sL https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/demo.jwt)

# Request with valid JWT — expect 200
kubectl exec -n foo curl -- \
  curl http://httpbin.foo:8000/headers -s \
  -H "Authorization: Bearer $TOKEN" -o /dev/null -w "%{http_code}\n"

# Request with no JWT (after adding require-jwt AuthorizationPolicy) — expect 403
kubectl exec -n foo curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null -w "%{http_code}\n"
```

### forwardOriginalToken

When `forwardOriginalToken: true` is set, the raw JWT is forwarded to the upstream service. This
is useful when the backend needs to perform its own token validation or extract claims.

```yaml
jwtRules:
- issuer: "testing@secure.istio.io"
  jwksUri: "https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/jwks.json"
  forwardOriginalToken: true
```

## Minimal Example

Apply a `RequestAuthentication` policy and confirm the gotcha (no token → still 200):

```yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: jwt-example
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  jwtRules:
  - issuer: "testing@secure.istio.io"
    jwksUri: "https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/jwks.json"
```

```bash
# No token — still 200 (key gotcha: RequestAuthentication alone does NOT block this)
kubectl exec -n foo curl -- \
  curl http://httpbin.foo:8000/ip -s -o /dev/null -w "%{http_code}\n"
# Invalid token — 401
kubectl exec -n foo curl -- \
  curl http://httpbin.foo:8000/ip -s -o /dev/null \
  -H "Authorization: Bearer invalid.token.here" -w "%{http_code}\n"
```

For a full walkthrough see [Lab 14 — JWT Authentication](../../labs/03-securing-workloads/lab-14-jwt-authentication.md).

## Key Points to Remember

- **`RequestAuthentication` only validates tokens that are present** — it does not enforce their
  presence.
- **To require a JWT**, add an `AuthorizationPolicy` checking `requestPrincipals` or using
  `notRequestPrincipals: ["*"]`.
- **Invalid token** → 401. **Missing token** (without an AuthorizationPolicy) → 200 with no identity.
- **Missing token** (with a require-jwt AuthorizationPolicy) → 403.
- The **request principal** format is `<iss>/<sub>`.
- Use `request.auth.claims[<claim-name>]` in `when` conditions to authorize based on JWT claims.
- `scope` and `permission` claims are always whitespace-split. Other claims need `spaceDelimitedClaims`.
- Use `fromHeaders` to accept tokens from non-standard headers.
- `forwardOriginalToken: true` passes the original token to the upstream service.

## Exam Focus

- **Curriculum:** Securing workloads — configure request authentication with JWT.
- **Typical task:** Apply a `RequestAuthentication` to `httpbin` in namespace `foo` using issuer `testing@secure.istio.io` with inline `jwks`. Then add an `AuthorizationPolicy` requiring `requestPrincipals: ["*"]` and confirm that requests with no token return 403.
- **Fastest approach:**
  1. Apply `RequestAuthentication` with `issuer` and `jwks` (inline, for exam env).
  2. Apply `AuthorizationPolicy` with `action: ALLOW` and `requestPrincipals: ["*"]` (or the DENY equivalent with `notRequestPrincipals: ["*"]`).
  3. Test: no token → 403; `Authorization: Bearer <token>` → 200; invalid token → 401.
- **Find it in the docs:** [Authorization with JWT](https://istio.io/v1.31/docs/tasks/security/authorization/authz-jwt/) (search: "RequestAuthentication JWT")
- **Common traps:**
  - `RequestAuthentication` alone does **not** block requests with no token (they return 200).
  - To require a JWT, pair it with an `AuthorizationPolicy` checking `requestPrincipals` or `notRequestPrincipals`.
  - Invalid token → **401**; missing token (after adding an AuthorizationPolicy) → **403**.
  - Request principal format is `<iss>/<sub>`, not just `<iss>`.
  - On exam hosts `raw.githubusercontent.com` is not reachable; use the inline `jwks` field instead of `jwksUri`.

## Study Resources

- [Istio 1.31 — RequestAuthentication reference](https://istio.io/v1.31/docs/reference/config/security/request_authentication/)
- [Istio 1.31 — Authentication policy task](https://istio.io/v1.31/docs/tasks/security/authentication/authn-policy/)
- [Istio 1.31 — Authorization with JWT task](https://istio.io/v1.31/docs/tasks/security/authorization/authz-jwt/)

## Hands-On Practice

- [Lab 14 — JWT Authentication](../../labs/03-securing-workloads/lab-14-jwt-authentication.md)
