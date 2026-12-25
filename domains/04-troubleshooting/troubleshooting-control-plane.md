# Troubleshooting the Control Plane

## Overview

The Istio control plane is istiod — a single binary that serves as the certificate authority, configuration distributor (xDS), and webhook server. When istiod is unhealthy, the mesh stops receiving configuration updates, certificates expire, and sidecar injection fails. This topic covers how to verify istiod health, diagnose xDS sync problems, and investigate certificate and webhook failures.

---

## Key Topics

### Verifying istiod Health

**Check pod readiness and logs:**

```bash
# Is istiod running and ready?
kubectl -n istio-system get pod -l app=istiod

# View istiod logs (follow)
kubectl -n istio-system logs -l app=istiod -f

# View the most recent 100 log lines
kubectl -n istio-system logs -l app=istiod --tail=100

# Describe a pod for events (CrashLoopBackOff, OOMKilled, etc.)
kubectl -n istio-system describe pod -l app=istiod
```

**Check endpoints (required for injection webhook):**

```bash
kubectl -n istio-system get endpoints istiod
```

An empty ENDPOINTS column means no healthy pod is backing the service. The webhook is fail-close, so no endpoints means no sidecar injection and no config validation.

**Check the version of the running control plane vs. client:**

```bash
istioctl version
```

The output shows both the client version and the server (istiod) version. A large mismatch indicates an upgrade or rollout issue.

---

### istioctl proxy-status

`istioctl proxy-status` (alias `ps`) shows the xDS synchronization state between istiod and every connected proxy.

```bash
# Cluster-wide sync status
istioctl proxy-status

# Diff between what istiod would send and what a specific proxy has loaded
istioctl proxy-status <pod-name>.<namespace>
```

**Reading the output in Istio 1.31:**

```text
NAME                                CLUSTER      ISTIOD             VERSION   SUBSCRIBED TYPES
productpage-v1-...bookinfo          Kubernetes   istiod-...-xxxxx   1.31.6    4 (CDS,LDS,EDS,RDS)
```

| Column | Meaning |
| --- | --- |
| `ISTIOD` | The istiod instance the proxy is connected to |
| `VERSION` | Proxy version; a mismatch with the control plane points to pods not restarted after an upgrade |
| `SUBSCRIBED TYPES` | The xDS resource types the proxy subscribes to |

Older Istio releases showed per-type `SYNCED` / `NOT SENT` / `STALE` columns; Istio 1.31 no longer does. To check whether one proxy has the configuration istiod wants it to have, diff them with `istioctl proxy-status <pod-name>.<namespace>`. During a canary upgrade, proxies of a non-default revision only appear with `istioctl proxy-status --revision <rev>`.

A proxy **missing from the list entirely** is not connected to any istiod instance. Check the proxy's network connectivity and that the discovery address in the proxy bootstrap resolves.

---

### istioctl x precheck

`istioctl x precheck` (also written `istioctl experimental precheck`) inspects the cluster for install and upgrade readiness. It is most useful before an upgrade but also helpful as a general health scan.

```bash
# Check cluster readiness
istioctl x precheck

# Limit to one namespace
istioctl x precheck --namespace default

# Check for behavioral changes since an older version
istioctl x precheck --from-version 1.30

# Show only errors (suppress info and warnings)
istioctl x precheck --output-threshold Error
```

---

### Debug Endpoints and ControlZ

**ControlZ** is the istiod introspection UI. It exposes logging scopes, memory, and runtime state.

```bash
# Open the ControlZ UI in a browser (port-forwards to localhost:9876)
istioctl dashboard controlz deployment/istiod.istio-system
```

**istiod debug endpoints** are served on port 15014. Access them via port-forward or from within the cluster.

```bash
# Port-forward istiod debug port
kubectl -n istio-system port-forward svc/istiod 15014:15014

# From another terminal — list available debug endpoints
curl http://localhost:15014/debug/

# Key endpoints
curl http://localhost:15014/version
curl http://localhost:15014/debug/configz       # all config istiod holds
curl http://localhost:15014/debug/syncz          # xDS sync state per proxy
curl http://localhost:15014/debug/endpointz      # endpoints as seen by istiod
curl http://localhost:15014/debug/cachez         # istiod internal cache
```

**Envoy admin** on port 15000 (data-plane side, see the data-plane topic):

```bash
istioctl dashboard envoy <pod-name>.<namespace>
```

---

### Webhook Failures

Istio installs two webhooks:

- **MutatingWebhookConfiguration** `istio-sidecar-injector` — injects sidecars at pod creation.
- **ValidatingWebhookConfiguration** `istio-validator-istio-system` — validates Istio resource schemas.

**Symptoms of a broken injection webhook:**

- New pods start without an `istio-proxy` container.
- `kubectl describe deployment` shows webhook error events.
- `x509: certificate signed by unknown authority` on pod creation.

**Diagnose the injection webhook:**

```bash
# Is the MutatingWebhookConfiguration present?
kubectl get mutatingwebhookconfiguration istio-sidecar-injector

# Check the namespace selector
kubectl get mutatingwebhookconfiguration istio-sidecar-injector \
  -o jsonpath='{.webhooks[0].namespaceSelector}' | jq .

# Compare webhook CA bundle with the root cert ConfigMap
kubectl get mutatingwebhookconfiguration istio-sidecar-injector \
  -o jsonpath='{.webhooks[0].clientConfig.caBundle}' | md5sum

kubectl -n istio-system get configmap istio-ca-root-cert \
  -o jsonpath='{.data.root-cert\.pem}' | base64 -w 0 | md5sum
```

If the checksums differ, restart istiod:

```bash
kubectl -n istio-system rollout restart deployment/istiod
```

---

### Sidecar Injection Not Happening

Work through this checklist when pods start without a sidecar:

1. **Namespace label:** Confirm `istio-injection=enabled` or `istio.io/rev=<rev>` is present.

   ```bash
   kubectl get namespace <ns> --show-labels
   ```

2. **Pod override annotation:** A `sidecar.istio.io/inject: "false"` label on the pod template suppresses injection for that workload.

   ```bash
   kubectl get pod <pod> -n <ns> -o jsonpath='{.metadata.labels}'
   ```

3. **Excluded namespaces:** `kube-system` and `kube-public` are always excluded.

4. **Host networking:** Pods with `hostNetwork: true` are skipped by the injector.

5. **istiod not ready:** The webhook is fail-close. If istiod has no ready endpoints, pod creation fails or the webhook is bypassed (depending on `failurePolicy`).

   ```bash
   kubectl -n istio-system get endpoints istiod
   ```

6. **Webhook default policy:** Check the injection configmap default.

   ```bash
   kubectl -n istio-system get configmap istio-sidecar-injector \
     -o jsonpath='{.data.config}' | grep policy:
   ```

7. **Check-inject command:** Verify whether a specific deployment would be injected.

   ```bash
   istioctl experimental check-inject -n <ns> deployment/<name>
   ```

---

### Certificate and CA Problems

Istio's internal CA issues certificates to every sidecar via the xDS SDS API. Certificate problems cause mTLS handshake failures and 503 errors.

**Inspect sidecar certificates:**

```bash
# List the certificates a sidecar holds
istioctl proxy-config secret <pod-name> -n <namespace>

# Full certificate detail in JSON
istioctl proxy-config secret <pod-name> -n <namespace> -o json
```

The output shows two entries:

- `default` — the workload's TLS certificate chain.
- `ROOTCA` — the trust root certificate.

Check that both show `ACTIVE` status and that `NOT AFTER` is in the future.

**Decode the SPIFFE identity:**

```bash
istioctl proxy-config secret <pod-name> -n <namespace> -o json \
  | jq '[.dynamicActiveSecrets[] | select(.name == "default")][0]
         .secret.tlsCertificate.certificateChain.inlineBytes' -r \
  | base64 -d | openssl x509 -noout -text | grep URI
```

The URI SAN should be `spiffe://cluster.local/ns/<namespace>/sa/<serviceaccount>`.

**Use describe to summarize mTLS state:**

```bash
istioctl x describe pod <pod-name>.<namespace>
```

This reports whether the pod enforces mTLS, which PeerAuthentication applies, and whether clients are sending the right TLS mode.

**Check the CA issuer configmap:**

```bash
kubectl -n istio-system get configmap istio-ca-root-cert -o yaml
```

If this ConfigMap is missing or empty in a workload namespace, sidecars in that namespace cannot validate mTLS peers.

---

## Minimal Example

Diagnose sidecar injection failure in namespace `lab18`:

```bash
kubectl get namespace lab18 --show-labels
# Missing istio-injection=enabled label
kubectl label namespace lab18 istio-injection=enabled
kubectl -n lab18 rollout restart deployment
kubectl get pod -n lab18
# READY column should show 2/2 for injected pods
istioctl proxy-status | grep lab18
```

See [Lab 18 — Troubleshooting the Control Plane](../../labs/04-troubleshooting/lab-18-troubleshooting-control-plane.md) for a full walkthrough.

---

## Key Points to Remember

- `istioctl proxy-status` lists every connected proxy, its istiod and its version; a proxy missing from the list is not connected.
- `istioctl proxy-status <pod>.<namespace>` diffs istiod's intended config with the proxy's; use `--revision <rev>` during a canary.
- The injection and validation webhooks are fail-close — if istiod is down, `kubectl apply` fails.
- `istioctl x describe pod` summarizes the mTLS state and certificate health for a pod.
- `istioctl proxy-config secret` shows the SPIFFE identity and certificate expiry for a sidecar.
- ControlZ (`istioctl dashboard controlz`) lets you change istiod log levels at runtime.
- Always `istioctl version` to check client/server version alignment before troubleshooting further.

---

## Exam Focus

- **Curriculum:** Troubleshooting (20%) — verify istiod health; diagnose sidecar injection failures; inspect proxy sync state with `istioctl proxy-status`; read sidecar certificates and SPIFFE identity.
- **Typical task:** "Pods in namespace `lab18` start with `1/1` READY. The team requires mTLS. Find and fix the control plane configuration issue."
- **Fastest approach:**
  1. `kubectl -n istio-system get pod -l app=istiod` — confirm istiod is running and ready
  2. `kubectl get namespace <ns> --show-labels` — check for the injection label
  3. `kubectl label namespace <ns> istio-injection=enabled && kubectl -n <ns> rollout restart deployment` — fix and re-inject
  4. `istioctl proxy-status` — confirm the new pods appear in the connected proxy list
- **Find it in the docs:** [Sidecar Injection](https://istio.io/v1.31/docs/setup/additional-setup/sidecar-injection/) (search: "namespace injection label")
- **Common traps:**
  - Using the **annotation** `istio-injection: enabled` instead of the **label** `istio-injection=enabled` — injection silently does not happen.
  - Forgetting `kubectl rollout restart` after adding the label — existing pods are not re-injected automatically.
  - Both `istio-injection=enabled` and `istio.io/rev=<rev>` on the same namespace (IST0123) — only one injection label should be active.
  - A pod with the label `sidecar.istio.io/inject: "false"` overrides the namespace-level setting regardless of the namespace label.
  - `istioctl proxy-status` during a canary upgrade only shows proxies connected to the default revision; use `--revision <rev>` to see revision-specific proxies.

---

## Study Resources

- [Istio 1.31 — istioctl](https://istio.io/v1.31/docs/ops/diagnostic-tools/istioctl/)
- [Istio 1.31 — Debugging Envoy and Istiod](https://istio.io/v1.31/docs/ops/diagnostic-tools/proxy-cmd/)
- [Istio 1.31 — Sidecar Injection Problems](https://istio.io/v1.31/docs/ops/common-problems/injection/)
- [Istio 1.31 — ControlZ](https://istio.io/v1.31/docs/ops/diagnostic-tools/controlz/)
- [istioctl Reference](https://istio.io/v1.31/docs/reference/commands/istioctl/)

## Hands-On Practice

- [Lab 18 — Troubleshooting the Control Plane](../../labs/04-troubleshooting/lab-18-troubleshooting-control-plane.md)
- [Lab 20 — Broken Mesh Challenge](../../labs/04-troubleshooting/lab-20-broken-mesh-challenge.md)
