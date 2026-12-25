# Istio Certified Associate (ICA) Study Guide

## Overview

The **Istio Certified Associate (ICA)** is a Linux Foundation / CNCF certification that validates your ability to install, configure, secure and troubleshoot Istio service meshes. The exam is **performance-based**: you complete 15-20 hands-on tasks on a live cluster within 2 hours, so speed and accuracy with `kubectl` and `istioctl` matter as much as theory.

**Who should take it:**

- Platform and DevOps engineers who operate Kubernetes clusters
- Site reliability engineers responsible for service-to-service reliability and security
- Developers who need to control traffic routing, resilience and mTLS for their services
- Engineers moving from basic Kubernetes networking to a service mesh

**About this guide:** Theory, labs, mock exams and a cheatsheet aligned with the official [CNCF ICA curriculum](https://github.com/cncf/curriculum) and its four domain weights. Everything targets the Istio version the exam environment runs and uses kind for hands-on practice.

**Exam Tool Versions**:

- Istio: v1.31.x (examples use 1.31.6, the latest 1.31 patch at time of writing)
- Kubernetes: v1.36 on kind (inside Istio 1.31's supported range)
- Helm: v3.x
- Gateway API: v1.6.0 (the version Istio 1.31 lists)

**Note**: This guide covers the Istio version reported for the ICA exam environment as of December 2026. The Linux Foundation lists the exam environment as Istio v1.31 and the passing score as 68%; confirm both in your exam portal before test day. Using a different Istio version may result in different behavior or syntax. Documentation links point to the versioned [Istio 1.31 docs](https://istio.io/v1.31/docs/), not the latest docs.

## What's in This Directory

- [ICA_CHEATSHEET.md](ICA_CHEATSHEET.md) - Condensed commands, API fields, tables and exam tips
- [domains/](domains/) - Theory for each exam domain with examples and key points
- [labs/](labs/README.md) - 20 hands-on labs on a local kind cluster, with solutions
- [mock-questions/](mock-questions/README.md) - Two timed, performance-based mock exams (16 tasks each; the real exam has 15-20)

## Topics Covered

### [Installation, Upgrades & Configuration](domains/01-installation-upgrades-configuration/README.md) (20%)

- [Installing Istio with istioctl](domains/01-installation-upgrades-configuration/installing-with-istioctl.md)
- [Installing Istio with Helm](domains/01-installation-upgrades-configuration/installing-with-helm.md)
- [Sidecar and Ambient Modes](domains/01-installation-upgrades-configuration/sidecar-and-ambient-modes.md)
- [Customizing Your Installation](domains/01-installation-upgrades-configuration/customizing-installation.md)
- [Upgrading Istio (canary and in-place)](domains/01-installation-upgrades-configuration/upgrading-istio.md)

### [Traffic Management](domains/02-traffic-management/README.md) (35%)

- [Ingress Gateways](domains/02-traffic-management/ingress-gateways.md)
- [Virtual Services and Routing](domains/02-traffic-management/virtual-services-routing.md)
- [DestinationRules and Traffic Policies](domains/02-traffic-management/destination-rules-traffic-policies.md)
- [Traffic Shifting](domains/02-traffic-management/traffic-shifting.md)
- [Egress and External Services](domains/02-traffic-management/egress-and-external-services.md)
- [Resilience](domains/02-traffic-management/resilience.md)
- [Fault Injection](domains/02-traffic-management/fault-injection.md)

### [Securing Workloads](domains/03-securing-workloads/README.md) (25%)

- [Mutual TLS and PeerAuthentication](domains/03-securing-workloads/mutual-tls-peer-authentication.md)
- [JWT Request Authentication](domains/03-securing-workloads/jwt-request-authentication.md)
- [Authorization Policies](domains/03-securing-workloads/authorization-policies.md)
- [Securing Edge Traffic with TLS](domains/03-securing-workloads/securing-edge-traffic-tls.md)

### [Troubleshooting](domains/04-troubleshooting/README.md) (20%)

- [Troubleshooting Configuration](domains/04-troubleshooting/troubleshooting-configuration.md)
- [Troubleshooting the Control Plane](domains/04-troubleshooting/troubleshooting-control-plane.md)
- [Troubleshooting the Data Plane](domains/04-troubleshooting/troubleshooting-data-plane.md)

## External Links

- [Official ICA certification page](https://training.linuxfoundation.org/certification/istio-certified-associate-ica/)
- [CNCF ICA curriculum](https://github.com/cncf/curriculum)
- [Istio 1.31 documentation](https://istio.io/v1.31/docs/)
- [Istio 1.31 release notes](https://istio.io/latest/news/releases/1.31.x/announcing-1.31/)
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Gateway API documentation](https://gateway-api.sigs.k8s.io/)
- [kind documentation](https://kind.sigs.k8s.io/)
- [Istio community](https://istio.io/latest/get-involved/)

## Getting Started

### Prerequisites

- Comfortable with Kubernetes basics: pods, deployments, services, namespaces, `kubectl`
- Basic YAML, `curl` and Linux shell skills
- Docker installed (for kind)
- Roughly 8 GB of free RAM for a three-node kind cluster running Istio

### Quick Start Path

1. Set up the cluster using the [lab environment setup](labs/README.md)
2. Read the [Installation domain overview](domains/01-installation-upgrades-configuration/README.md) and complete [Lab 01](labs/01-installation-upgrades-configuration/lab-01-install-with-istioctl.md)
3. Work through each domain's topics and labs in order (Traffic Management carries the most weight)
4. Skim the [cheatsheet](ICA_CHEATSHEET.md) and note the commands you hesitate on
5. Take [Mock Exam Set 1](mock-questions/mock-exam-set-1.md) under timed conditions
6. Review weak areas, then take [Mock Exam Set 2](mock-questions/mock-exam-set-2.md)

### Recommended Study Approach

| Week | Focus | Goal |
| --- | --- | --- |
| 1 | Domain 1: Installation, Upgrades & Configuration (labs 01-05) | Install and upgrade Istio from memory with `istioctl` and Helm |
| 2 | Domain 2, part 1: ingress, routing, DestinationRules, traffic shifting (labs 06-09) | Write Gateway, VirtualService and DestinationRule YAML quickly |
| 3 | Domain 2, part 2: egress, resilience, fault injection (labs 10-12) | Configure and verify timeouts, retries and circuit breaking |
| 4 | Domain 3: Securing Workloads (labs 13-16) | Apply mTLS, JWT and authorization policies and test them |
| 5 | Domain 4: Troubleshooting (labs 17-20) | Diagnose a broken mesh using only `istioctl` and `kubectl` |
| 6 | Mock exams and gap review | Score 68% or more (the real passing score; aim for 80%) on both mock exams within the time limit |

### The Real Exam Environment

Practice the way the exam works. These facts come from the Linux Foundation's exam instructions:

| Item | What to expect |
| --- | --- |
| Format | 15-20 performance-based tasks in 2 hours, on a remote desktop (PSI Secure Browser) |
| Passing score | 68% |
| Hosts | Each task names a host: `ssh <host>`, work there, then `exit` back to `base` before the next task. Nested SSH is not allowed |
| Tools on the hosts | `kubectl` (alias `k`, with completion), `istioctl` (with completion), `yq`, `curl`, `wget`, `man`. **Helm is not listed** |
| Allowed documentation | `istio.io/docs`, `istio.io/blog` and `kubernetes.io/docs` (search on those sites is allowed). GitHub and `helm.sh` are not allowed |
| Timer | Alerts at 30, 15 and 5 minutes. Pausing does not stop the clock |

How this guide maps to that:

- Each lab ends with **Exam-Style Tasks**: short tasks with exact names, no hints, graded by cluster state.
- Each topic file has an **Exam Focus** section: the typical task shape, the fastest approach, where to find it in the docs, and common traps.
- Helm and GitHub-sourced steps are labelled as lab setup only, because they are not available on the exam hosts.

### Lab Environment Setup

```bash
# Create the kind cluster (details and the full config are in labs/README.md)
kind create cluster --name ica --image kindest/node:v1.36.4

# Download Istio 1.31.6 and add istioctl to your PATH
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.31.6 sh -
export PATH="$PWD/istio-1.31.6/bin:$PATH"

# Install the demo profile and verify
istioctl x precheck
istioctl install --set profile=demo -y
kubectl get pods -n istio-system
```

See [labs/README.md](labs/README.md) for the full cluster configuration and reset procedures.

### Exam Day Habits

- Use `alias k=kubectl` and shell completion; set up both in the first minute
- Copy YAML from the Istio docs instead of typing it from scratch
- Always verify with a command (`istioctl analyze`, `curl` from a test pod) before moving on
- Skip a task that stalls you after about 10 minutes and return to it later
