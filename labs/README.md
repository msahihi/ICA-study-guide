# Hands-On Labs

This directory contains practical exercises for hands-on learning. The real ICA exam is performance-based, so these labs are the most important part of your preparation.

**Exam Tool Versions**:

- Istio: v1.31.x (labs use 1.31.6, the latest 1.31 patch at time of writing)
- Kubernetes: v1.36 (inside the supported range for Istio 1.31)
- kind: v0.33.0 (the first release that ships the `kindest/node:v1.36.4` image)
- Helm: v3.x (needed only for the Helm lab; it is not pre-installed on the exam hosts)

## Structure

Labs are organized by exam domain and numbered globally:

- [01-installation-upgrades-configuration/](01-installation-upgrades-configuration/README.md) - Install, customize and upgrade Istio (20% of exam)
- [02-traffic-management/](02-traffic-management/README.md) - Gateways, routing, traffic policies, resilience, fault injection (35% of exam)
- [03-securing-workloads/](03-securing-workloads/README.md) - mTLS, JWT, authorization, edge TLS (25% of exam)
- [04-troubleshooting/](04-troubleshooting/README.md) - Configuration, control plane and data plane debugging (20% of exam)

## How to Use Labs

1. **Prerequisites**: Ensure you have the required environment setup (below)
2. **Order**: Complete labs in numerical order within each domain
3. **Time**: Each lab includes estimated completion time
4. **Practice**: Type commands yourself rather than copy-pasting
5. **Questions**: Answer embedded questions to reinforce learning
6. **Cleanup**: Always run cleanup steps to avoid conflicts
7. **Speed**: Once comfortable, redo labs without reading the steps, using only the [official Istio docs](https://istio.io/latest/docs/) as you would in the exam
8. **Exam-Style Tasks**: Every lab ends with short tasks in the style of the real exam: exact names, no hints, graded by what the cluster looks like afterwards. Do these after the guided walkthrough, with the clock running, and open only `istio.io/docs`, `istio.io/blog` and `kubernetes.io/docs`
9. **Exam tools**: On the exam hosts you get `kubectl` (alias `k`), `istioctl`, `yq`, `curl` and `wget`. Helm and GitHub are not available, so steps that need them are marked as lab setup only

## Environment Setup

Install these tools: [Docker](https://docs.docker.com/get-docker/), [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation), [kubectl](https://kubernetes.io/docs/tasks/tools/) and [Helm](https://helm.sh/docs/intro/install/).

**Create the cluster**:

```bash
# Create a 3-node kind cluster (1 control plane + 2 workers) on Kubernetes v1.36
cat <<EOF | kind create cluster --name ica --image kindest/node:v1.36.4 --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 8080
        protocol: TCP
      - containerPort: 30443
        hostPort: 8443
        protocol: TCP
  - role: worker
  - role: worker
EOF

# Confirm the cluster is ready
kubectl get nodes
```

Older kind releases may not run this node image. If you must use an older kind, pick the v1.36.x image listed in that release on the [kind releases page](https://github.com/kubernetes-sigs/kind/releases).

**Download istioctl and the sample applications**:

```bash
# Download Istio 1.31.6 (istioctl, samples, and manifests) into the current directory
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.31.6 sh -

# Add istioctl to your PATH for this shell
export PATH="$PWD/istio-1.31.6/bin:$PATH"

# Verify the client version
istioctl version --remote=false
```

**Shell setup that also helps on exam day**:

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
source <(kubectl completion bash)   # use zsh instead of bash if applicable
complete -o default -F __start_kubectl k
```

**Resetting between labs**:

```bash
# Remove Istio completely so the next lab starts clean
istioctl uninstall --purge -y
kubectl delete namespace istio-system --ignore-not-found

# Or recreate the whole cluster
kind delete cluster --name ica
```

**Note on load balancers**: kind has no cloud load balancer, so `LoadBalancer` services stay `Pending`. Labs that need ingress traffic use a `NodePort` service or `kubectl port-forward`; each lab states which one.

**Note on "too many open files"**: if pods such as `kube-proxy` crash-loop with this error (common when several kind clusters run on one Docker host), raise the inotify limits on the Docker host as described in the [kind known issues](https://kind.sigs.k8s.io/docs/user/known-issues/#pod-errors-due-to-too-many-open-files), for example `sudo sysctl fs.inotify.max_user_instances=512`.
