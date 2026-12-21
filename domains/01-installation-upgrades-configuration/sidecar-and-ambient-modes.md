# Sidecar and Ambient Modes

## Overview

Istio supports two **data plane modes**: *sidecar* and *ambient*. The mode you choose determines
how Istio injects its proxy into the data path, what features are available, and what the resource
and operational cost looks like. The ICA exam primarily tests sidecar mode, but you should
understand the ambient model well enough to enable it and explain the key differences.

---

## Key Topics

### Sidecar Mode

**Sidecar mode** is the original Istio data plane model, introduced in 2017. Each workload pod
runs an **Envoy proxy** container injected alongside the application container. All inbound and
outbound traffic for the pod is transparently redirected through that proxy by an `iptables` rule
set up by the `istio-init` init container (or the CNI plugin if used).

#### How sidecar injection works

1. A namespace is labeled `istio-injection=enabled`.
2. When a pod is created, the mutating admission webhook (`istio-sidecar-injector`) injects two
   containers: `istio-proxy` (Envoy) and `istio-init` (iptables setup).
3. `istio-init` redirects all TCP traffic through `istio-proxy` on port 15001 (outbound) and
   15006 (inbound).
4. `istio-proxy` intercepts traffic, enforces policy, and reports telemetry to the control plane.

Enable sidecar injection for a namespace:

```bash
kubectl label namespace default istio-injection=enabled
```

Disable injection for a specific pod with an annotation:

```yaml
metadata:
  annotations:
    sidecar.istio.io/inject: "false"
```

#### Sidecar capabilities

Sidecar mode provides the full Istio feature set:

- mTLS encryption and SPIFFE-based workload identity
- Layer 7 traffic management (routing, retries, timeouts, fault injection)
- Authorization policies at both L4 and L7
- Distributed tracing, access logging, and Prometheus metrics
- Multi-cluster and multi-network topologies
- VM workload onboarding
- `EnvoyFilter` for low-level Envoy customization

### Ambient Mode

**Ambient mode** was introduced in 2022 and reached general availability in Istio 1.24.
Instead of a sidecar in each pod, it uses two new components:

#### ztunnel (zero-trust tunnel)

**ztunnel** is a lightweight, per-node proxy written in Rust. It runs as a `DaemonSet` in the
`istio-system` namespace, with one pod on every node. ztunnel handles:

- Layer 4 mTLS encryption between workloads
- SPIFFE-based identity
- L4 authorization policies
- TCP connection-level telemetry

ztunnel does **not** process HTTP headers or Layer 7 traffic. For L7 features, you need a waypoint.

#### Waypoint proxies

A **waypoint** is a namespaced, Envoy-based proxy deployed on demand to handle Layer 7 traffic.
Unlike sidecars, waypoints scale independently and are shared by all workloads in a namespace (or
bound to specific services or workloads). You create a waypoint using the Kubernetes Gateway API:

```bash
istioctl waypoint apply --enroll-namespace --namespace default
```

This creates a `Gateway` resource with the `istio.io/waypoint` class. Traffic is routed through it
only for workloads that need L7 features.

#### Enabling ambient mode

Install Istio with the `ambient` profile:

```bash
istioctl install --set profile=ambient --skip-confirmation
```

The ambient profile installs: istiod, Istio CNI, and ztunnel.

Enroll a namespace into the mesh by adding the `istio.io/dataplane-mode=ambient` label:

```bash
kubectl label namespace default istio.io/dataplane-mode=ambient
```

Unlike sidecar mode, **no pod restart is required** to enroll a namespace.

Verify the enrollment:

```bash
istioctl ztunnel-config workload
```

### Comparison: Sidecar vs. Ambient

| Feature | Sidecar | Ambient |
| ------- | ------- | ------- |
| Proxy location | Per pod | Per node (ztunnel) + optional per-namespace waypoint |
| Adding workloads | Label namespace + restart pods | Label namespace only (no restart) |
| Layer 4 (mTLS, L4 authz) | Yes | Yes (ztunnel) |
| Layer 7 (routing, JWT, tracing) | Yes | Yes (requires waypoint) |
| Resource cost | Higher (one Envoy per pod) | Lower (shared ztunnel; waypoints scale independently) |
| Multi-cluster | Stable | Single-cluster only (as of 1.31) |
| `EnvoyFilter` API | Supported | Not supported |
| Kubernetes Jobs | Requires sidecar lifecycle management | Transparent |
| Exam coverage | Primary | Secondary (know the basics) |

### When to Choose Each Mode

Choose **sidecar mode** when:

- You need the full feature set today, including multi-cluster, multi-network, or VM support.
- Your team is already familiar with the sidecar model.
- You need `EnvoyFilter` for low-level Envoy customization.

Choose **ambient mode** when:

- You want zero-trust L4 security without the per-pod resource overhead.
- You have Kubernetes Jobs or batch workloads where sidecar lifetime is awkward.
- You want to add L7 features selectively to specific namespaces.

Both modes can coexist in the same cluster: different namespaces can use different modes.

### Switching Between Modes

To move a namespace from sidecar to ambient mode:

```bash
# Remove sidecar injection label
kubectl label namespace default istio-injection-

# Add ambient label
kubectl label namespace default istio.io/dataplane-mode=ambient
```

After labeling, restart pods to remove the sidecar. The ambient ztunnel takes over immediately.

---

## Practice Example

**Task:** Enable sidecar injection on the `default` namespace and verify a pod gets an Envoy
sidecar.

```bash
# 1. Label the namespace
kubectl label namespace default istio-injection=enabled

# 2. Deploy a test pod
kubectl run sleep --image=curlimages/curl --restart=Never -- sleep infinity

# 3. Confirm injection (2/2 READY = sidecar injected)
kubectl get pod sleep
```

**Explanation:** The READY column shows `2/2`, confirming that `istio-proxy` was injected.
Without the namespace label, only `1/1` would appear.

> **Note:** On Kubernetes 1.29+ Istio 1.31 deploys `istio-proxy` as a *native sidecar init
> container* (init container with `restartPolicy: Always`). The jsonpath command
> `{.spec.containers[*].name}` only returns the application name; use the `2/2` READY count
> to verify injection.

---

## Key Points to Remember

- **Sidecar** = one Envoy per pod; full feature set; requires pod restart after label change.
- **Ambient** = ztunnel per node (L4) + optional waypoint per namespace (L7); no pod restart needed.
- Ambient has been generally available since Istio 1.24, so it is fully supported in 1.31.
- The `ambient` profile installs istiod, CNI, and ztunnel.
- Namespace enrollment in ambient: `kubectl label namespace <ns> istio.io/dataplane-mode=ambient`.
- Sidecar injection is controlled by both the namespace label and the pod annotation.

---

## Study Resources

- [Istio 1.31 — Data Plane Modes](https://istio.io/v1.31/docs/overview/dataplane-modes/)
- [Istio 1.31 — Ambient Getting Started](https://istio.io/v1.31/docs/ambient/getting-started/)
- [Istio 1.31 — Sidecar Injection](https://istio.io/v1.31/docs/setup/additional-setup/sidecar-injection/)

## Hands-On Practice

- [Lab 01 — Install with istioctl](../../labs/01-installation-upgrades-configuration/lab-01-install-with-istioctl.md)
- [Lab 03 — Ambient Mode](../../labs/01-installation-upgrades-configuration/lab-03-ambient-mode.md)
