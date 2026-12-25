# Lab 14 — JWT Authentication

> **Exam environment note:** Downloading application manifests, JWKS, and tokens from `raw.githubusercontent.com` is lab setup only; GitHub is not available on exam hosts. On the exam, use the inline `jwks` field in `RequestAuthentication` policies and read the demo token from `/tmp/demo.jwt` (pre-staged in the exam setup).

## Objectives

By the end of this lab you will be able to:

1. Apply a `RequestAuthentication` policy that validates JWTs from the Istio sample issuer.
2. Confirm that requests with no token still succeed (the key gotcha).
3. Apply an `AuthorizationPolicy` that requires a valid JWT principal.
4. Confirm that requests without a token are denied (403) and invalid tokens are rejected (401).
5. Use JWT claim conditions in an `AuthorizationPolicy` to restrict access by group.

## Prerequisites

- Istio 1.31.6 installed in sidecar mode.
- Kubernetes 1.36 on a kind cluster named `ica`.
- `kubectl` and `istioctl` on your PATH.
- `httpbin` and `curl` deployed in namespace `foo` with sidecar injection enabled.

## Estimated Time

45 minutes

---

## Part 1 — Deploy the Test Environment

### Exercise 1.1 — Namespace and Application Setup

**Task:** Create namespace `foo` with sidecar injection and deploy `httpbin` and `curl`.

**Commands:**

```bash
kubectl create namespace foo
kubectl label namespace foo istio-injection=enabled

kubectl apply -n foo -f \
  https://raw.githubusercontent.com/istio/istio/release-1.31/samples/httpbin/httpbin.yaml

kubectl apply -n foo -f \
  https://raw.githubusercontent.com/istio/istio/release-1.31/samples/curl/curl.yaml

kubectl wait --for=condition=available -n foo deployment/httpbin --timeout=90s
kubectl wait --for=condition=available -n foo deployment/curl --timeout=90s

# Lab setup only: pre-stage the demo JWT at /tmp/demo.jwt
# (On exam hosts the token is pre-staged; raw.githubusercontent.com is not reachable)
curl -sL \
  https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/demo.jwt \
  > /tmp/demo.jwt
```

**Expected Output:**

```text
namespace/foo created
namespace/foo labeled
deployment.apps/httpbin created
...
deployment.apps/httpbin condition met
deployment.apps/curl condition met
```

---

## Part 2 — Apply RequestAuthentication

### Exercise 2.1 — Create a RequestAuthentication Policy

**Task:** Apply a `RequestAuthentication` policy for `httpbin` in `foo` using the Istio sample
issuer and JWKS.

**Commands:**

```bash
kubectl apply -n foo -f - <<'EOF'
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
EOF
```

> **Note:** istiod fetches the JWKS from `jwksUri` and pushes the keys to the sidecars. If valid
> tokens are rejected with `401` and `kubectl logs -n istio-system deploy/istiod | grep -i jwks`
> shows `context deadline exceeded`, istiod cannot reach the URL in time (common on slow or
> restricted networks). In that case replace the `jwksUri` line with the same keys inline:
>
> ```yaml
>     jwks: '{"keys":[{"e":"AQAB","kid":"DHFbpoIUqrY8t2zpA2qXfCmr5VO5ZEr4RzHU_-envvQ","kty":"RSA","n":"xAE7eB6qugXyCAG3yhh7pkDkT65pHymX-P7KfIupjf59vsdo91bSP9C8H07pSAGQO1MV_xFj9VswgsCg4R6otmg5PV2He95lZdHtOcU5DXIg_pbhLdKXbi66GlVeK6ABZOUW3WYtnNHD-91gVuoeJT_DwtGGcp4ignkgXfkiEm4sw-4sfb4qdt5oLbyVpmW6x9cfa7vs2WTfURiCrBoUqgBo_-4WTiULmmHSGZHOjzwa8WtrtOQGsAFjIbno85jp6MnGGGZPYZbDAa_b3y5u-YpW7ypZrvD8BgtKVjgtQgZhLAGezMt0ua3DRrWnKqTZ0BJ_EyxOGuHJrLsn00fnMQ"}]}'
> ```
>
> The inline value is identical to the published `jwks.json`. Real identity providers use `jwksUri`.

### Exercise 2.2 — Test Behaviour Before Requiring a JWT

**Task:** Send three requests: no token, a valid token, and an invalid token.

**Commands:**

```bash
# Download the sample token (run on your workstation, not inside a pod)
TOKEN=$(curl -sL \
  https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/demo.jwt)

CURL_POD=$(kubectl get pod -n foo -l app=curl -o jsonpath='{.items[0].metadata.name}')

# Request 1: No token
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null -w "%{http_code}\n"

# Request 2: Valid token
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null \
  -H "Authorization: Bearer $TOKEN" -w "%{http_code}\n"

# Request 3: Invalid token
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null \
  -H "Authorization: Bearer invalidtoken" -w "%{http_code}\n"
```

**Expected Output:**

```text
200
200
401
```

**Questions:**

- Why does the request with no token return 200? This is the key gotcha!
- What HTTP status code indicates an invalid token?
- What would you need to add to block requests with no token?

---

## Part 3 — Require a JWT with AuthorizationPolicy

### Exercise 3.1 — Apply an ALLOW Policy Requiring requestPrincipals

**Task:** Add an `AuthorizationPolicy` that only allows requests from principals issued by
`testing@secure.istio.io`.

**Commands:**

```bash
kubectl apply -n foo -f - <<'EOF'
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
EOF
```

### Exercise 3.2 — Verify Token Requirements

**Commands:**

```bash
# Request 1: No token — expect 403 (no ALLOW policy matches)
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null -w "%{http_code}\n"

# Request 2: Valid token — expect 200
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null \
  -H "Authorization: Bearer $TOKEN" -w "%{http_code}\n"

# Request 3: Invalid token — expect 401 (rejected before AuthorizationPolicy)
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null \
  -H "Authorization: Bearer invalidtoken" -w "%{http_code}\n"
```

**Expected Output:**

```text
403
200
401
```

**Questions:**

- Why is the no-token response now 403 instead of 200?
- Why is the invalid-token response 401 (not 403)?
- What is the request principal value for the sample token?

> **Exam Speed Tip:** The request principal is `<iss>/<sub>`. For the sample token both `iss` and
> `sub` are `testing@secure.istio.io`, so the principal is
> `testing@secure.istio.io/testing@secure.istio.io`. Use `requestPrincipals: ["*"]` to accept any
> authenticated principal without hardcoding a specific value.

---

## Part 4 — Claim-Based Authorization

### Exercise 4.1 — Restrict by Group Claim

**Task:** Update the `require-jwt` policy to also require that the JWT contains the claim
`groups: group1`.

**Commands:**

```bash
kubectl apply -n foo -f - <<'EOF'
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
        - "*"
    when:
    - key: request.auth.claims[groups]
      values:
      - "group1"
EOF
```

The sample `demo.jwt` does not include a `groups` claim. Download a groups-enabled token:

```bash
# Download the groups-enabled token (run on your workstation)
GROUPS_TOKEN=$(curl -sL \
  https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/groups-scope.jwt)

# Valid token with groups claim — expect 200
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null \
  -H "Authorization: Bearer $GROUPS_TOKEN" -w "%{http_code}\n"

# Valid token without groups claim — expect 403
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null \
  -H "Authorization: Bearer $TOKEN" -w "%{http_code}\n"
```

**Expected Output:**

```text
200
403
```

---

## Challenge Exercise

**Scenario:** A new service `payments` must only be accessible to callers that present a valid JWT
from issuer `testing@secure.istio.io` *and* belong to the `finance` group. All other callers must
receive 403.

**Requirements:**

1. Deploy `httpbin` as the `payments` service in a new namespace `secure`.
2. Apply a `RequestAuthentication` policy for the sample issuer.
3. Apply an `AuthorizationPolicy` that requires a JWT principal AND the `groups: finance` claim.
4. Test that callers without the claim receive 403.

**Hints:**

- Use `requestPrincipals: ["*"]` in the ALLOW source to accept any authenticated principal.
- Add a `when` condition for `request.auth.claims[groups]`.
- There is no sample `finance` group token. You can verify that all requests without a valid JWT
  are blocked (403) and requests with an unknown group are also blocked.

---

## Exam-Style Tasks

### Task 1: Apply RequestAuthentication with inline JWKS (5 pts)

In namespace `foo`, apply a `RequestAuthentication` named `jwt-exam` targeting `app: httpbin` with issuer `testing@secure.istio.io` and the **inline JWKS** provided in the solution (do not use `jwksUri`). Verify that the token from `/tmp/demo.jwt` is accepted (200) and an invalid token is rejected (401).

**Time target:** 5 min

**Docs:** [RequestAuthentication reference](https://istio.io/v1.31/docs/reference/config/security/request_authentication/) (search: "RequestAuthentication jwks inline")

**Verify**

```bash
CURL_POD=$(kubectl get pod -n foo -l app=curl -o jsonpath='{.items[0].metadata.name}')
TOKEN=$(cat /tmp/demo.jwt)

# Valid token — expect 200
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null \
  -H "Authorization: Bearer $TOKEN" -w "%{http_code}\n"
# Expected: 200

# Invalid token — expect 401
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null \
  -H "Authorization: Bearer invalid.token.here" -w "%{http_code}\n"
# Expected: 401
```

<details><summary>Solution</summary>

```bash
kubectl apply -n foo -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: jwt-exam
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  jwtRules:
  - issuer: "testing@secure.istio.io"
    jwks: '{"keys":[{"e":"AQAB","kid":"DHFbpoIUqrY8t2zpA2qXfCmr5VO5ZEr4RzHU_-envvQ","kty":"RSA","n":"xAE7eB6qugXyCAG3yhh7pkDkT65pHymX-P7KfIupjf59vsdo91bSP9C8H07pSAGQO1MV_xFj9VswgsCg4R6otmg5PV2He95lZdHtOcU5DXIg_pbhLdKXbi66GlVeK6ABZOUW3WYtnNHD-91gVuoeJT_DwtGGcp4ignkgXfkiEm4sw-4sfb4qdt5oLbyVpmW6x9cfa7vs2WTfURiCrBoUqgBo_-4WTiULmmHSGZHOjzwa8WtrtOQGsAFjIbno85jp6MnGGGZPYZbDAa_b3y5u-YpW7ypZrvD8BgtKVjgtQgZhLAGezMt0ua3DRrWnKqTZ0BJ_EyxOGuHJrLsn00fnMQ"}]}'
EOF
```

Using `jwks` (inline) rather than `jwksUri` ensures the policy works on exam hosts that cannot reach `raw.githubusercontent.com`. The inline JWKS value is identical to the published `jwks.json`.

</details>

---

### Task 2: Require a valid JWT using the DENY approach (4 pts)

In namespace `foo`, apply an `AuthorizationPolicy` named `require-jwt-exam` targeting `app: httpbin` using `action: DENY` to block requests that carry no JWT principal (`notRequestPrincipals: ["*"]`). Verify that a request with no token returns 403 and a request with the token from `/tmp/demo.jwt` returns 200.

**Time target:** 5 min

**Docs:** [Authorization with JWT](https://istio.io/v1.31/docs/tasks/security/authorization/authz-jwt/) (search: "AuthorizationPolicy requestPrincipals JWT")

**Verify**

```bash
CURL_POD=$(kubectl get pod -n foo -l app=curl -o jsonpath='{.items[0].metadata.name}')
TOKEN=$(cat /tmp/demo.jwt)

# No token — expect 403
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null -w "%{http_code}\n"
# Expected: 403

# Valid token — expect 200
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null \
  -H "Authorization: Bearer $TOKEN" -w "%{http_code}\n"
# Expected: 200
```

<details><summary>Solution</summary>

```bash
kubectl apply -n foo -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: require-jwt-exam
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
EOF
```

The DENY rule fires when no JWT principal is present. Invalid tokens are rejected earlier with 401 by `RequestAuthentication`. Missing tokens reach the authorization layer with no principal and are denied (403).

</details>

---

### Task 3: Restrict access by JWT claim (5 pts)

In namespace `foo`, apply an `AuthorizationPolicy` named `require-jwt-claim` targeting `app: httpbin` with `action: ALLOW`, requiring both `requestPrincipals: ["*"]` and `request.auth.claims[groups]: ["group1"]`. Verify that the demo token from `/tmp/demo.jwt` (which has no `groups` claim) returns 403.

**Time target:** 6 min

**Docs:** [Authorization with JWT](https://istio.io/v1.31/docs/tasks/security/authorization/authz-jwt/) (search: "AuthorizationPolicy request.auth.claims")

**Verify**

```bash
CURL_POD=$(kubectl get pod -n foo -l app=curl -o jsonpath='{.items[0].metadata.name}')
TOKEN=$(cat /tmp/demo.jwt)

# Token without groups claim — expect 403
kubectl exec -n foo "$CURL_POD" -c curl -- \
  curl http://httpbin.foo:8000/headers -s -o /dev/null \
  -H "Authorization: Bearer $TOKEN" -w "%{http_code}\n"
# Expected: 403
```

<details><summary>Solution</summary>

```bash
kubectl apply -n foo -f - <<'EOF'
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: require-jwt-claim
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
EOF
```

When an ALLOW policy exists, requests must match at least one ALLOW rule. The demo token has no `groups` claim, so the `when` condition fails, no ALLOW rule matches, and the request is denied (403). To get 200, use a token that includes `"groups": ["group1"]` (see the `groups-scope.jwt` sample in the Istio repo, used in Part 4).

</details>

---

## Cleanup

```bash
kubectl delete namespace foo
```

---

## Summary

In this lab you:

- Applied a `RequestAuthentication` policy and confirmed that requests without a token are **not**
  blocked by it.
- Added an `AuthorizationPolicy` with `requestPrincipals` to enforce that a valid JWT is required.
- Confirmed the response code differences: 401 for invalid tokens, 403 for missing tokens after
  the policy is added.
- Used `request.auth.claims` in authorization conditions to restrict access by JWT claim value.

## Solutions

<details>

<summary>Exercise 2.2 — Why does no-token return 200 (before AuthorizationPolicy)?</summary>

`RequestAuthentication` only validates tokens that are **present** in the request. When no
`Authorization` header is provided, the policy is not invoked at all. The request passes through
with no authenticated identity. To block unauthenticated requests you must add an
`AuthorizationPolicy` that checks `requestPrincipals`.

</details>

<details>

<summary>Exercise 3.2 — Why is the no-token response 403 (not 401)?</summary>

After the `AuthorizationPolicy` is applied, unauthenticated requests (no token) go through
`RequestAuthentication` without being processed (no token = nothing to validate). They arrive at
the ALLOW policy with no identity (`requestPrincipal` is empty). Since no ALLOW rule matches, the
default deny kicks in, returning **403 Forbidden**. Invalid tokens are rejected earlier by
`RequestAuthentication` itself, returning **401 Unauthorized** before authorization is evaluated.

</details>

---

## Related Topics

- [JWT Request Authentication](../../domains/03-securing-workloads/jwt-request-authentication.md)
- [Authorization Policies](../../domains/03-securing-workloads/authorization-policies.md)
- [Lab 15 — Authorization Policies](./lab-15-authorization-policies.md)
