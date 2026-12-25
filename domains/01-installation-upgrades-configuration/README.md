# Domain 1: Installation, Upgrades & Configuration (20%)

## Overview

Domain 1 covers the full lifecycle of an Istio control plane: installing it on a Kubernetes cluster,
choosing between the sidecar and ambient data plane models, customizing the installation to suit
your environment, and keeping it up to date with minimal disruption. These tasks make up 20% of the
ICA exam and are tested hands-on, so you must be comfortable running `istioctl` commands against a live
cluster. Helm is covered for understanding, but it is not on the list of tools pre-installed on the
exam hosts (`kubectl`, `istioctl`, `yq`, `curl`, `wget`).

Istio 1.31.x (specifically **1.31.6** in these materials) supports two installation paths — `istioctl`
and Helm — and two data plane modes — sidecar and ambient. The exam heavily emphasizes `istioctl`
and sidecar mode because they are the most widely used, but you should understand the ambient model
well enough to enable it and explain the differences.

Upgrade knowledge is split between *canary* and *in-place* strategies. The canary approach is
recommended for production because it lets you migrate workloads incrementally with an easy rollback
path. In-place is simpler but riskier, and the exam expects you to know when each is appropriate.

## Topics in This Domain

- [Installing Istio with istioctl](installing-with-istioctl.md) — profiles, `istioctl install`,
  IstioOperator, verification
- [Installing Istio with Helm](installing-with-helm.md) — chart repository, install order,
  `base`/`istiod`/`gateway` charts (lab setup only; Helm is not on the exam hosts)
- [Sidecar and Ambient Modes](sidecar-and-ambient-modes.md) — architecture comparison, when to use
  each mode, enabling ambient
- [Customizing Your Installation](customizing-installation.md) — IstioOperator API, `--set`,
  meshConfig, component tuning
- [Upgrading Istio](upgrading-istio.md) — canary upgrades with revisions and tags, in-place upgrade,
  precheck

## Related Labs

- [Lab 01 — Install with istioctl](../../labs/01-installation-upgrades-configuration/lab-01-install-with-istioctl.md)
- [Lab 02 — Install with Helm](../../labs/01-installation-upgrades-configuration/lab-02-install-with-helm.md)
- [Lab 03 — Ambient Mode](../../labs/01-installation-upgrades-configuration/lab-03-ambient-mode.md)
- [Lab 04 — Customize Installation](../../labs/01-installation-upgrades-configuration/lab-04-customize-installation.md)
- [Lab 05 — Canary Upgrade](../../labs/01-installation-upgrades-configuration/lab-05-canary-upgrade.md)

## Study Resources

- [Istio 1.31 — Install with istioctl](https://istio.io/v1.31/docs/setup/install/istioctl/)
- [Istio 1.31 — Install with Helm](https://istio.io/v1.31/docs/setup/install/helm/)
- [Istio 1.31 — Configuration Profiles](https://istio.io/v1.31/docs/setup/additional-setup/config-profiles/)
- [Istio 1.31 — Customize Installation](https://istio.io/v1.31/docs/setup/additional-setup/customize-installation/)
- [Istio 1.31 — Canary Upgrades](https://istio.io/v1.31/docs/setup/upgrade/canary/)
- [Istio 1.31 — In-Place Upgrades](https://istio.io/v1.31/docs/setup/upgrade/in-place/)
- [Istio 1.31 — Ambient Getting Started](https://istio.io/v1.31/docs/ambient/getting-started/)
- [ICA Cheatsheet](../../ICA_CHEATSHEET.md)
