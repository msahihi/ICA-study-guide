# Troubleshooting (20%)

## Overview

The Troubleshooting domain covers the skills needed to diagnose and resolve problems in a running Istio mesh. The exam allocates 20% of its points here, and because the exam is performance-based, you must be able to identify root causes quickly using `istioctl` commands and `kubectl` log inspection rather than relying on memory alone.

Troubleshooting in Istio spans three layers: the **configuration layer** (misapplied resources, wrong field values, namespace labels), the **control plane** (istiod health, certificate distribution, xDS sync), and the **data plane** (Envoy proxy configuration, access logs, response flags). A systematic approach — start with `istioctl analyze`, then `istioctl proxy-status`, then `istioctl proxy-config` — is faster than guessing.

Istio 1.31 includes both sidecar and ambient modes. The exam exercises sidecar mode and `istioctl` tooling most heavily, but you should know the ambient-specific commands (`istioctl ztunnel-config`, `istioctl waypoint`) for coverage. All commands in this domain reference Istio **1.31.6**.

## Topics in This Domain

- [Troubleshooting Configuration](troubleshooting-configuration.md) — `istioctl analyze`, `istioctl validate`, injection labels, common misconfigurations, TLS conflicts, 403/503 patterns
- [Troubleshooting the Control Plane](troubleshooting-control-plane.md) — istiod health, `istioctl proxy-status`, webhook failures, certificate problems, ControlZ, debug endpoints
- [Troubleshooting the Data Plane](troubleshooting-data-plane.md) — `istioctl proxy-config`, access logs, Envoy response flags, log levels, ambient ztunnel, 503/404/403 decision table

## Related Labs

- [Lab 17 — Troubleshooting Configuration](../../labs/04-troubleshooting/lab-17-troubleshooting-configuration.md)
- [Lab 18 — Troubleshooting the Control Plane](../../labs/04-troubleshooting/lab-18-troubleshooting-control-plane.md)
- [Lab 19 — Troubleshooting the Data Plane](../../labs/04-troubleshooting/lab-19-troubleshooting-data-plane.md)
- [Lab 20 — Broken Mesh Challenge](../../labs/04-troubleshooting/lab-20-broken-mesh-challenge.md)

## Study Resources

- [Istio 1.31 Diagnostic Tools](https://istio.io/v1.31/docs/ops/diagnostic-tools/)
- [ICA Cheatsheet](../../ICA_CHEATSHEET.md)
- [Istio 1.31 Common Problems](https://istio.io/v1.31/docs/ops/common-problems/)
- [istioctl Reference](https://istio.io/v1.31/docs/reference/commands/istioctl/)
- [Configuration Analysis Messages](https://istio.io/v1.31/docs/reference/config/analysis/)
