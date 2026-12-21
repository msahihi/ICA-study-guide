# Labs: Domain 1 — Installation, Upgrades & Configuration

This directory contains hands-on labs for Domain 1 of the ICA exam. Complete them in order;
each lab builds on the environment from the previous one.

For cluster setup, see [../README.md](../README.md).

## Labs in This Domain

| Lab | Title | Estimated Time |
| --- | ----- | -------------- |
| [Lab 01](lab-01-install-with-istioctl.md) | Install Istio with istioctl | 20 min |
| [Lab 02](lab-02-install-with-helm.md) | Install Istio with Helm | 25 min |
| [Lab 03](lab-03-ambient-mode.md) | Explore Ambient Mode | 25 min |
| [Lab 04](lab-04-customize-installation.md) | Customize an Istio Installation | 20 min |
| [Lab 05](lab-05-canary-upgrade.md) | Canary Upgrade from 1.30.x to 1.31.6 | 30 min |

**Total estimated time:** approximately 2 hours.

## Prerequisites

Before starting these labs:

1. Complete the cluster setup in [../README.md](../README.md) (kind cluster named `ica`).
2. Download `istioctl` 1.31.6:

   ```bash
   curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.31.6 sh -
   cd istio-1.31.6
   export PATH=$PWD/bin:$PATH
   istioctl version
   ```

3. Confirm your cluster context:

   ```bash
   kubectl config current-context   # should be kind-ica
   kubectl get nodes
   ```

## Domain 1 Topic Files

- [Installing with istioctl](../../domains/01-installation-upgrades-configuration/installing-with-istioctl.md)
- [Installing with Helm](../../domains/01-installation-upgrades-configuration/installing-with-helm.md)
- [Sidecar and Ambient Modes](../../domains/01-installation-upgrades-configuration/sidecar-and-ambient-modes.md)
- [Customizing Installation](../../domains/01-installation-upgrades-configuration/customizing-installation.md)
- [Upgrading Istio](../../domains/01-installation-upgrades-configuration/upgrading-istio.md)
