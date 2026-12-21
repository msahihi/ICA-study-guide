# Troubleshooting Configuration

## Overview

Configuration errors are the most frequent source of problems in Istio. A single typo in a `VirtualService` host, a missing DestinationRule subset, or the wrong namespace label can silently break traffic. Istio provides `istioctl analyze` and `istioctl validate` to surface these issues before—or after—you apply resources. This topic covers the full configuration-level troubleshooting workflow.

---

## Key Topics

### istioctl analyze

`istioctl analyze` inspects resources in the cluster (or in local YAML files) and reports warnings and errors with structured message codes.

**Common flags:**

| Flag | Purpose |
| --- | --- |
| `--all-namespaces` / `-A` | Analyze all namespaces |
| `--namespace <ns>` | Analyze one namespace |
| `--use-kube=false` | Analyze only local files (no cluster access required) |
| `--suppress "CODE=resource"` | Suppress a specific message on a resource |
| `@file.yaml@` | Simulate applying extra YAML on top of the live cluster |

**Examples:**

```bash
# Analyze the default namespace against the live cluster
istioctl analyze --namespace default

# Analyze every namespace
istioctl analyze --all-namespaces

# Analyze local YAML files without a cluster
istioctl analyze --use-kube=false samples/bookinfo/networking/*.yaml

# Analyze local files combined with live cluster state
istioctl analyze samples/bookinfo/networking/bookinfo-gateway.yaml

# Suppress a known info-level message
istioctl analyze -A --suppress "IST0102=Namespace default"
```

**Key analysis message codes:**

| Code | Name | What it means |
| --- | --- | --- |
| IST0101 | ReferencedResourceNotFound | A host, subset, or gateway reference does not resolve to anything in the mesh |
| IST0102 | NamespaceNotInjected | The namespace lacks an injection label (info only) |
| IST0106 | SchemaValidationError | A resource field value failed schema validation |
| IST0107 | MisplacedAnnotation | An annotation is on the wrong resource kind |
| IST0118 | PortNameIsNotUnderNamingConvention | Port name does not start with a protocol prefix |
| IST0123 | NamespaceMultipleInjectionLabels | Namespace has both `istio-injection` and `istio.io/rev` labels |
| IST0127 | NoMatchingWorkloadsFound | A selector does not match any pods |
| IST0132 | VirtualServiceHostNotFoundInGateway | A VirtualService `gateways` field references a Gateway that does not expose that host |

**Enabling continuous analysis in-cluster:**

```bash
istioctl install --set values.global.istiod.enableAnalysis=true
```

When enabled, analysis messages appear on the resource as `Status` conditions.

---

### istioctl validate

`istioctl validate` checks local YAML files against the Istio API schema without applying them. Use it in CI pipelines.

```bash
istioctl validate -f my-virtualservice.yaml
istioctl validate -f networking/
```

A zero exit code means the resources are schema-valid; it does not check cross-resource references. Use `analyze` for that.

---

### Namespace Injection Labels

Sidecar injection is controlled by namespace labels. Only one injection label should be present per namespace.

| Label | Value | Effect |
| --- | --- | --- |
| `istio-injection` | `enabled` | Opt-in injection (default revision) |
| `istio-injection` | `disabled` | Opt-out injection |
| `istio.io/rev` | `<revision>` | Pin namespace to a specific Istio revision (canary) |
| `istio.io/dataplane-mode` | `ambient` | Use ambient mode for this namespace |

**Check which namespaces have injection enabled:**

```bash
kubectl get namespace -L istio-injection,istio.io/rev
```

**Add or change the label:**

```bash
# Enable sidecar injection for the default namespace
kubectl label namespace default istio-injection=enabled --overwrite

# Switch to a revision-pinned label
kubectl label namespace default istio.io/rev=1-31 istio-injection-
```

**Warning:** Having both `istio-injection` and `istio.io/rev` on the same namespace triggers IST0123. Remove one.

---

### Configuration Validation Webhook

Istio installs a `ValidatingWebhookConfiguration` that rejects invalid Istio resources on `kubectl apply`. If you can apply an invalid resource without error, the webhook may be missing or misconfigured.

**Verify the webhook exists:**

```bash
kubectl get validatingwebhookconfiguration istio-validator-istio-system -o yaml
```

**Common webhook failure symptoms and fixes:**

| Symptom | Cause | Fix |
| --- | --- | --- |
| `x509: unknown authority` on `kubectl apply` | Empty `caBundle` in webhook config | Restart istiod; check `ClusterRole istio-reader-istio-system` has write access to `validatingwebhookconfigurations` |
| `no endpoints available for service istiod` | istiod is not running or not ready | Check `kubectl -n istio-system get endpoints istiod` and istiod pod logs |
| Invalid resource accepted silently | Webhook not installed | Reinstall with `global.configValidation=true` |

---

### Common Misconfigurations

#### Wrong Host Names

A VirtualService or DestinationRule `host` field must exactly match the Kubernetes service name as `istioctl analyze` resolves it. The short name is expanded within the same namespace; cross-namespace references must be fully qualified.

```yaml
# Correct: short name in same namespace
host: reviews

# Correct: cross-namespace FQDN
host: reviews.bookinfo.svc.cluster.local

# Wrong: missing .svc.cluster.local for cross-namespace
host: reviews.bookinfo
```

**Diagnosis:** `istioctl analyze` reports IST0101 (ReferencedResourceNotFound) when a host is not found.

#### Missing Subsets

A VirtualService that routes to a subset (e.g., `v1`, `v2`) requires a DestinationRule that defines those subsets. If the DestinationRule is missing or the subset name is misspelled, all traffic to that destination fails with 503.

```bash
# Check whether a DestinationRule defines the expected subsets
kubectl get destinationrule reviews -o yaml

# istioctl analyze will report IST0101 for a missing subset reference
istioctl analyze --namespace bookinfo
```

#### VirtualService Bound to Wrong Gateway

The `gateways` field in a VirtualService must name a Gateway that exposes the same `hosts`. A common mistake is referencing `mesh` for external traffic or omitting the namespace when the Gateway is in a different namespace.

```yaml
# Reference a Gateway in a different namespace
spec:
  gateways:
    - istio-system/bookinfo-gateway

# Reference the mesh internal traffic AND a Gateway
spec:
  gateways:
    - bookinfo-gateway
    - mesh
```

**Diagnosis:** IST0132 (VirtualServiceHostNotFoundInGateway) when the VirtualService host does not match any host in the referenced Gateway.

#### Port Naming and Protocol Selection

Istio infers the protocol for a service port from its name. The name must start with the protocol prefix followed by a hyphen: `http-`, `grpc-`, `tcp-`, `tls-`, `https-`, `mongo-`, `mysql-`.

```yaml
# Correct
ports:
  - name: http-web
    port: 80

# Wrong — Istio treats this as TCP, disabling HTTP features
ports:
  - name: web
    port: 80
```

**Diagnosis:** IST0118 (PortNameIsNotUnderNamingConvention).

#### Selector Label Mismatch

`PeerAuthentication`, `DestinationRule`, and `AuthorizationPolicy` use a `selector.matchLabels` field to target workloads. If the labels do not match any running pod, the policy applies to nothing (or everything, for namespace-wide resources).

```bash
# Verify a selector matches the expected pods
kubectl get pods -n bookinfo -l app=reviews,version=v1

# istioctl analyze reports IST0127 for unmatched selectors
istioctl analyze --namespace bookinfo
```

---

### PeerAuthentication and DestinationRule TLS Conflicts

A 503 `UC` (upstream connection termination, a reset) commonly results from a mismatch between the **server's PeerAuthentication** and the **client's DestinationRule TLS mode**.

| Server PeerAuthentication mode | Client DestinationRule tls.mode | Result |
| --- | --- | --- |
| STRICT | `ISTIO_MUTUAL` | OK |
| STRICT | DISABLE | 503 `UC` — server requires mTLS, client sends plaintext |
| STRICT | No DestinationRule | OK — auto mTLS sends mTLS to sidecar workloads |
| PERMISSIVE | DISABLE | OK (plaintext) |
| PERMISSIVE | `ISTIO_MUTUAL` | OK (mTLS) |
| DISABLE | `ISTIO_MUTUAL` | 503 — server expects plaintext, client wraps in mTLS |

**Diagnosis workflow:**

```bash
# 1. Check the PeerAuthentication for the destination service
kubectl get peerauthentication -n bookinfo -o yaml

# 2. Check the DestinationRule for the destination service
kubectl get destinationrule reviews -n bookinfo -o yaml

# 3. Use istioctl x describe to show the conflict
istioctl x describe pod <reviews-pod-name>.bookinfo
```

The describe output reports: *"WARNING: TLS mismatch — pod enforces STRICT mTLS, client DestinationRule sends plaintext."*

**Fix:** Set the DestinationRule `trafficPolicy.tls.mode` to `ISTIO_MUTUAL` for STRICT servers, or `DISABLE` for servers with PeerAuthentication `DISABLE`.

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
  namespace: bookinfo
spec:
  host: reviews
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL
```

---

### AuthorizationPolicy 403 — RBAC: access denied

An AuthorizationPolicy with `action: DENY` or a missing `ALLOW` policy causes 403 responses. The sidecar logs the denial.

**Check the proxy logs:**

```bash
# Enable RBAC debug logging on the target pod
istioctl proxy-config log deploy/reviews -n bookinfo --level rbac:debug

# Then check the logs
kubectl logs -l app=reviews -n bookinfo -c istio-proxy | grep -E "denied|allowed"
```

Expected log line format:

```text
[rbac] enforced denied, matched deny policy: <policy-name>
[rbac] enforced allowed, no matching deny policy
```

**Common RBAC mistakes:**

| Mistake | Symptom |
| --- | --- |
| A `-` before `from:` or `to:` creates a separate rule (OR semantics) | Policy is more permissive than intended |
| HTTP path/header fields in a policy targeting a TCP port | ALLOW rules never match; DENY rules always match |
| `action: DENY` applied namespace-wide without exclusions | All traffic denied |
| Wrong namespace on the policy | Policy does not apply to intended workloads |

---

## Practice Example

**Scenario:** Requests to `reviews.bookinfo` return 503 immediately after applying a DestinationRule.

```bash
# Step 1 — Run analysis
istioctl analyze --namespace bookinfo
# Expected: IST0101 or a warning about TLS mismatch

# Step 2 — Describe the target pod
istioctl x describe pod <reviews-v1-pod>.bookinfo

# Step 3 — Check the DestinationRule
kubectl get destinationrule reviews -n bookinfo -o yaml
```

**Explanation:** If the mesh has global STRICT mTLS and the DestinationRule omits the `trafficPolicy.tls` block, Envoy sends plaintext to a server that rejects it. The fix is to set `tls.mode: ISTIO_MUTUAL` in the DestinationRule.

---

## Key Points to Remember

- `istioctl analyze --all-namespaces` is the first command to run when traffic breaks.
- IST0101 means a referenced resource (host, subset, gateway) does not exist.
- Port names must start with a protocol prefix (`http-`, `grpc-`, `tcp-`) or Istio defaults to TCP.
- Both `istio-injection=enabled` and `istio.io/rev=<rev>` on the same namespace is a misconfiguration (IST0123).
- PeerAuthentication STRICT + DestinationRule `tls.mode: DISABLE` = 503 `UC`. With no DestinationRule, auto mTLS works.
- RBAC 403 is logged in the sidecar at `rbac:debug` level.
- `istioctl validate` checks schema; `istioctl analyze` checks cross-resource references.

---

## Study Resources

- [Istio 1.31 — istioctl analyze](https://istio.io/v1.31/docs/ops/diagnostic-tools/istioctl-analyze/)
- [Istio 1.31 — Configuration Validation](https://istio.io/v1.31/docs/ops/common-problems/validation/)
- [Istio 1.31 — Security Problems](https://istio.io/v1.31/docs/ops/common-problems/security-issues/)
- [Istio 1.31 — Network Problems](https://istio.io/v1.31/docs/ops/common-problems/network-issues/)
- [Configuration Analysis Message Reference](https://istio.io/v1.31/docs/reference/config/analysis/)

## Hands-On Practice

- [Lab 17 — Troubleshooting Configuration](../../labs/04-troubleshooting/lab-17-troubleshooting-configuration.md)
- [Lab 20 — Broken Mesh Challenge](../../labs/04-troubleshooting/lab-20-broken-mesh-challenge.md)
