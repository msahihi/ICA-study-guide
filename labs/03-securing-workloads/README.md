# Domain 3 — Securing Workloads: Labs

This directory contains four hands-on labs for Domain 3 of the ICA exam.

For cluster setup instructions see [../README.md](../README.md).

## Labs in This Domain

| Lab | Title | Description | Estimated Time |
| --- | --- | --- | --- |
| [Lab 13](./lab-13-mutual-tls.md) | Mutual TLS | Configure PeerAuthentication at mesh, namespace, and workload scopes; verify with istioctl and curl | 30 min |
| [Lab 14](./lab-14-jwt-authentication.md) | JWT Authentication | Apply RequestAuthentication and require JWT tokens with AuthorizationPolicy | 30 min |
| [Lab 15](./lab-15-authorization-policies.md) | Authorization Policies | Build a deny-all baseline and incrementally open access with ALLOW and DENY policies | 35 min |
| [Lab 16](./lab-16-edge-tls.md) | Edge TLS | Create TLS secrets, configure SIMPLE and MUTUAL TLS gateways, test with curl | 40 min |

## Prerequisites

- Istio 1.31.6 installed in sidecar mode (see [../README.md](../README.md))
- `kubectl` and `istioctl` on your PATH
- Kubernetes 1.36 on a kind cluster named `ica`
- The `httpbin` and `curl` sample apps from the Istio samples directory

## Study Resources

- [Domain 3 — Securing Workloads](../../domains/03-securing-workloads/README.md)
- [ICA Cheat Sheet](../../ICA_CHEATSHEET.md)
