# Securing Workloads (25%)

## Overview

Security in Istio is built on three pillars: *identity*, *authentication*, and *authorization*. Every
workload in the mesh receives a cryptographic identity based on its Kubernetes service account,
encoded in an X.509 certificate that Istiod provisions and rotates automatically. This certificate
is used by Envoy sidecars to perform mutual TLS (mTLS) on every service-to-service call, so traffic
is encrypted and both endpoints are verified without any changes to application code.

Authentication in Istio covers two layers. **Peer authentication** (via `PeerAuthentication`) governs
how services authenticate each other — using mTLS in PERMISSIVE, STRICT, or DISABLE mode. **Request
authentication** (via `RequestAuthentication`) governs how end-user identity is verified — using JSON
Web Tokens (JWTs). These two mechanisms are independent and complementary.

Authorization is controlled by `AuthorizationPolicy` resources. Istio evaluates CUSTOM, DENY, and
ALLOW policies in that order, giving operators fine-grained control over which services, users, and
network peers can communicate, down to the HTTP method and path level.

## Topics in This Domain

- [Mutual TLS and PeerAuthentication](./mutual-tls-peer-authentication.md) — STRICT/PERMISSIVE/DISABLE
  modes, mesh/namespace/workload/port-level scope, auto-mTLS, verification
- [JWT Request Authentication](./jwt-request-authentication.md) — `RequestAuthentication`, `jwtRules`,
  requiring tokens with `AuthorizationPolicy`, claim-based conditions
- [Authorization Policies](./authorization-policies.md) — ALLOW/DENY/AUDIT/CUSTOM actions, evaluation
  order, source/operation/condition fields, ambient mode
- [Securing Edge Traffic with TLS](./securing-edge-traffic-tls.md) — Gateway TLS modes, credentialName
  secrets, openssl commands, HTTPS redirect, SNI routing

## Related Labs

- [Lab 13 — Mutual TLS](../../labs/03-securing-workloads/lab-13-mutual-tls.md)
- [Lab 14 — JWT Authentication](../../labs/03-securing-workloads/lab-14-jwt-authentication.md)
- [Lab 15 — Authorization Policies](../../labs/03-securing-workloads/lab-15-authorization-policies.md)
- [Lab 16 — Edge TLS](../../labs/03-securing-workloads/lab-16-edge-tls.md)

## Study Resources

- [Istio 1.31 — Security Concepts](https://istio.io/v1.31/docs/concepts/security/)
- [Istio 1.31 — PeerAuthentication reference](https://istio.io/v1.31/docs/reference/config/security/peer_authentication/)
- [Istio 1.31 — RequestAuthentication reference](https://istio.io/v1.31/docs/reference/config/security/request_authentication/)
- [Istio 1.31 — AuthorizationPolicy reference](https://istio.io/v1.31/docs/reference/config/security/authorization-policy/)
- [Istio 1.31 — Authentication policy task](https://istio.io/v1.31/docs/tasks/security/authentication/authn-policy/)
- [Istio 1.31 — mTLS migration task](https://istio.io/v1.31/docs/tasks/security/authentication/mtls-migration/)
- [ICA Cheat Sheet](../../ICA_CHEATSHEET.md)
