# Customizing Your Istio Installation

## Overview

Istio's default profiles are starting points, not final configurations. For the ICA exam you need
to know how to customize an installation using the **IstioOperator API**, including how to adjust
mesh-wide settings (`meshConfig`), tune component resources, add or remove components, and patch
Kubernetes objects produced by the installer.

---

## Key Topics

### The IstioOperator API

Every `istioctl install` and `istioctl manifest generate` command is driven by an
`IstioOperator` custom resource. The API has three main sections:

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: control-plane
  namespace: istio-system
spec:
  profile: default          # base profile to inherit from
  meshConfig: {}            # mesh-wide settings (access logging, tracing, etc.)
  components: {}            # enable/disable/tune individual components
  values: {}                # pass-through to underlying Helm values
```

Pass a file to `istioctl`:

```bash
istioctl install -f my-istio.yaml --skip-confirmation
```

You can layer multiple files; later files override earlier ones:

```bash
istioctl install -f base.yaml -f production-overrides.yaml --skip-confirmation
```

### meshConfig Settings

`meshConfig` controls mesh-wide behavior. Common settings for the exam:

```yaml
spec:
  meshConfig:
    # Send Envoy access logs to stdout (readable with kubectl logs)
    accessLogFile: /dev/stdout

    # JSON format for structured logging (optional)
    accessLogEncoding: JSON

    # Enable distributed tracing
    enableTracing: true

    # Tracing sampling rate (0.0 to 100.0, default 1.0 = 1%)
    defaultConfig:
      tracing:
        sampling: 100.0

    # Outbound traffic policy: ALLOW_ANY (default) or REGISTRY_ONLY
    outboundTrafficPolicy:
      mode: REGISTRY_ONLY

    # Trust domain for SPIFFE identity
    trustDomain: cluster.local
```

Apply a single `meshConfig` override via `--set`:

```bash
istioctl install \
  --set meshConfig.accessLogFile=/dev/stdout \
  --set meshConfig.enableTracing=true
```

### Components

The `components` section controls which Istio components are installed and how they are configured.
Available components:

| Component key | What it installs |
| ------------- | ---------------- |
| `pilot` | istiod (control plane) |
| `ingressGateways` | Ingress gateway(s) |
| `egressGateways` | Egress gateway(s) |
| `cni` | Istio CNI plugin |
| `istiodRemote` | Remote cluster control plane proxy |

Disable the ingress gateway:

```yaml
spec:
  components:
    ingressGateways:
      - name: istio-ingressgateway
        enabled: false
```

Enable the egress gateway (disabled in `default` profile):

```yaml
spec:
  components:
    egressGateways:
      - name: istio-egressgateway
        enabled: true
```

Enable the CNI plugin (alternative to `istio-init` init container):

```yaml
spec:
  components:
    cni:
      enabled: true
```

### Kubernetes Resource Tuning

Each component exposes a `k8s` section for Kubernetes-level settings:

```yaml
spec:
  components:
    pilot:
      k8s:
        # CPU and memory requests/limits
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        # Horizontal Pod Autoscaler
        hpaSpec:
          minReplicas: 2
          maxReplicas: 5
        # Pod Disruption Budget
        podDisruptionBudget:
          minAvailable: 1
        # Extra environment variables
        env:
          - name: PILOT_TRACE_SAMPLING
            value: "100"
        # Node affinity, tolerations, etc.
        affinity:
          nodeAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
              nodeSelectorTerms:
                - matchExpressions:
                    - key: kubernetes.io/os
                      operator: In
                      values:
                        - linux
```

### Adding Extra Ingress Gateways

You can add gateways beyond the default one by adding entries to the `ingressGateways` list. Use a
separate `IstioOperator` with `profile: empty` to avoid re-installing everything:

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: extra-gateway
spec:
  profile: empty
  components:
    ingressGateways:
      - name: istio-ingressgateway-internal
        namespace: istio-system
        enabled: true
        label:
          istio: ingressgateway-internal
        k8s:
          serviceAnnotations:
            service.beta.kubernetes.io/aws-load-balancer-internal: "true"
```

```bash
istioctl install -f extra-gateway.yaml
```

### Helm Values Pass-Through

Settings that exist in the underlying Helm `values.yaml` but have no `IstioOperator` equivalent
can be set under `spec.values`:

```yaml
spec:
  values:
    global:
      logging:
        level: "default:info,ads:debug"
    pilot:
      traceSampling: 100
```

Via command line, prefix with `values.`:

```bash
istioctl install --set values.global.logging.level=default:info,ads:debug
```

### Manifest Patching with `k8s.overlays`

For advanced cases where you need to modify the final Kubernetes resource (after all other
customization), use `k8s.overlays`:

```yaml
spec:
  components:
    pilot:
      k8s:
        overlays:
          - kind: Deployment
            name: istiod
            patches:
              - path: spec.template.spec.containers.[name:discovery].args.[--keepaliveMaxServerConnectionAge]
                value: "30m"
```

Overlays use a JSON-patch-like syntax with list selectors by index (`[0]`), value (`[value]`), or
key-value pair (`[name:discovery]`).

---

## Minimal Example

Enable access logging and the egress gateway in a single overlay file:

```yaml
# overlay.yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: control-plane
  namespace: istio-system
spec:
  profile: default
  meshConfig:
    accessLogFile: /dev/stdout
  components:
    egressGateways:
      - name: istio-egressgateway
        enabled: true
```

```bash
istioctl install -f overlay.yaml --skip-confirmation
kubectl get pods -n istio-system
```

See [Lab 04 — Customize Installation](../../labs/01-installation-upgrades-configuration/lab-04-customize-installation.md) for a full walkthrough.

---

## Key Points to Remember

- `IstioOperator` has three main customization areas: `meshConfig`, `components`, and `values`.
- `meshConfig.accessLogFile=/dev/stdout` is the most common exam customization.
- Each component has a `k8s` section for Kubernetes-level resource tuning.
- Use `profile: empty` with a separate `IstioOperator` to add extra gateways without re-deploying.
- `k8s.overlays` patches the final Kubernetes manifest after all other processing.
- `values.*` passes settings to the underlying Helm layer.

---

## Exam Focus

- **Curriculum:** Domain 1 — "Customize the Istio installation with the IstioOperator API"; configure mesh-wide settings.
- **Typical task:** On host `base`, enable Envoy access logging to stdout and restrict outbound traffic to `REGISTRY_ONLY` on the existing Istio installation in `istio-system`.
- **Fastest approach:**
  1. Write `/tmp/overlay.yaml` with `spec.meshConfig.accessLogFile: /dev/stdout` and `spec.meshConfig.outboundTrafficPolicy.mode: REGISTRY_ONLY`.
  2. Run `istioctl install -f /tmp/overlay.yaml --skip-confirmation`.
  3. Verify: `kubectl get cm istio -n istio-system -o yaml | grep -E "accessLogFile|outboundTrafficPolicy"`.
- **Find it in the docs:** [Customize Installation](https://istio.io/v1.31/docs/setup/additional-setup/customize-installation/) (search: "IstioOperator meshConfig accessLogFile").
- **Common traps:**
  - Using `profile: default` in a gateway-only overlay re-deploys istiod and all default components; use `profile: empty` when adding an extra gateway without touching the control plane.
  - `istio-injection=enabled` on a namespace overrides `istio.io/rev`; remove it before adding a revision label.
  - `components.pilot` in `IstioOperator` maps to the `istiod` Deployment, not a resource literally named `pilot`.
  - `values.*` settings are passed to the underlying Helm layer and are not validated by the IstioOperator schema; typos silently have no effect.
  - `istioctl manifest generate` only previews resources; it does **not** apply them to the cluster.

---

## Study Resources

- [Istio 1.31 — Customize Installation](https://istio.io/v1.31/docs/setup/additional-setup/customize-installation/)
- [IstioOperator API reference](https://istio.io/v1.31/docs/reference/config/istio.operator.v1alpha1/)
- [Istio 1.31 — Global Mesh Options (meshConfig)](https://istio.io/v1.31/docs/reference/config/istio.mesh.v1alpha1/)

## Hands-On Practice

- [Lab 04 — Customize Installation](../../labs/01-installation-upgrades-configuration/lab-04-customize-installation.md)
