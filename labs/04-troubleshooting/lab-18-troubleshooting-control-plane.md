# Lab 18 — Troubleshooting the Control Plane

## Objectives

By the end of this lab you will be able to:

1. Verify istiod health using `kubectl` and `istioctl version`.
2. Interpret `istioctl proxy-status` output and spot proxies that are disconnected or on the wrong version.
3. Diagnose a sidecar injection failure caused by a missing namespace label.
4. Inspect sidecar certificates and SPIFFE identity with `istioctl proxy-config secret`.
5. Access the ControlZ dashboard and istiod debug endpoints.

## Prerequisites

- Istio **1.31.x** installed in sidecar mode on a Kubernetes **1.36** cluster (see [Environment Setup](../README.md)).
- `istioctl` 1.31.6 on your PATH.
- Bookinfo deployed with sidecar injection enabled in a namespace named `bookinfo`.

## Estimated Time

45 minutes.

---

## Part 1 — Verify Control Plane Health

### Exercise 1.1 — Check istiod Pod Status

**Task:** Confirm istiod is running and ready.

**Commands:**

```bash
kubectl -n istio-system get pod -l app=istiod

kubectl -n istio-system get endpoints istiod

istioctl version
```

**Expected Output:**

```text
NAME                      READY   STATUS    RESTARTS   AGE
istiod-7c9f9b7f8d-xxxxx   1/1     Running   0          5m

NAME     ENDPOINTS              AGE
istiod   10.244.0.5:15010,...   5m

client version: 1.31.6
control plane version: 1.31.6
data plane version: 1.31.6 (N proxies)
```

**Questions:**

- What would an empty ENDPOINTS column indicate?
- Why is a client/server version mismatch significant?

### Exercise 1.2 — Check Proxy Sync State

**Task:** View the xDS sync state for all proxies in the mesh.

**Commands:**

```bash
istioctl proxy-status
```

**Expected Output:**

```text
NAME                                              CLUSTER      ISTIOD                    VERSION   SUBSCRIBED TYPES
productpage-v1-...bookinfo                        Kubernetes   istiod-...-xxxxx          1.31.6    4 (CDS,LDS,EDS,RDS)
reviews-v1-...bookinfo                            Kubernetes   istiod-...-xxxxx          1.31.6    4 (CDS,LDS,EDS,RDS)
...
```

> **Note:** In Istio 1.31 the per-type `CDS/LDS/EDS/RDS` SYNCED/STALE columns were replaced by `CLUSTER`, `ISTIOD`, `VERSION`, and `SUBSCRIBED TYPES`. All proxies that appear in the list are connected and in sync. A proxy missing from the list entirely is not connected to any istiod instance.

**Questions:**

- What does it mean when a proxy is not shown in this list at all?
- What would cause a proxy to be missing from this list entirely?

### Exercise 1.3 — Simulate a Disconnected Control Plane

**Task:** Observe what `proxy-status` shows when istiod is unavailable by temporarily scaling it to zero. *(Read-only exercise — do not scale to zero in a production cluster.)*

> This exercise is observation-only. Scaling istiod to zero in a shared cluster breaks all injection and certificate rotation. On your personal kind cluster, you may try it briefly and then scale back up.

```bash
# Optional — scale istiod to zero (undo immediately)
kubectl -n istio-system scale deployment/istiod --replicas=0
sleep 5
istioctl proxy-status   # proxies should start showing as not responding or absent
kubectl -n istio-system scale deployment/istiod --replicas=1
kubectl -n istio-system rollout status deployment/istiod
```

---

## Part 2 — Inject a New Namespace and Diagnose Failure

### Exercise 2.1 — Deploy Without Injection Label

**Task:** Deploy a simple workload without the injection label and confirm no sidecar is injected.

**Commands:**

```bash
kubectl create namespace lab18
kubectl run curl --image=curlimages/curl:8.6.0 --restart=Never \
  -n lab18 -- sleep 3600
kubectl get pod curl -n lab18
```

**Expected Output:**

```text
NAME   READY   STATUS    RESTARTS   AGE
curl   1/1     Running   0          10s
```

Notice `1/1` — only one container, no sidecar.

### Exercise 2.2 — Add the Label and Re-inject

**Task:** Add the injection label and recreate the pod to inject the sidecar.

**Commands:**

```bash
kubectl label namespace lab18 istio-injection=enabled
kubectl delete pod curl -n lab18
kubectl run curl --image=curlimages/curl:8.6.0 --restart=Never \
  -n lab18 -- sleep 3600
kubectl get pod curl -n lab18
```

**Expected Output:**

```text
NAME   READY   STATUS    RESTARTS   AGE
curl   2/2     Running   0          10s
```

### Exercise 2.3 — Verify the Injection Webhook

**Task:** Confirm the MutatingWebhookConfiguration is configured correctly.

**Commands:**

```bash
kubectl get mutatingwebhookconfiguration istio-sidecar-injector

kubectl get mutatingwebhookconfiguration istio-sidecar-injector \
  -o jsonpath='{.webhooks[0].namespaceSelector}' | jq .
```

**Questions:**

- What namespace selector rule controls which namespaces get injection?

---

## Part 3 — Inspect Sidecar Certificates

### Exercise 3.1 — View Certificate Summary

**Task:** Inspect the certificates held by the productpage sidecar.

**Commands:**

```bash
PPOD=$(kubectl get pod -n bookinfo -l app=productpage \
  -o jsonpath='{.items[0].metadata.name}')

istioctl proxy-config secret "$PPOD".bookinfo
```

**Expected Output:**

```text
RESOURCE NAME     TYPE           STATUS    VALID CERT  SERIAL NUMBER  NOT AFTER
default           Cert Chain     ACTIVE    true        ...            ...
ROOTCA            CA             ACTIVE    true        ...            ...
```

**Questions:**

- What do the two entries (`default` and `ROOTCA`) represent?
- What would an EXPIRED status or a future `NOT AFTER` date indicate?

### Exercise 3.2 — Decode the SPIFFE Identity

**Task:** Extract and decode the workload certificate to verify the SPIFFE URI SAN.

**Commands:**

```bash
istioctl proxy-config secret "$PPOD".bookinfo -o json \
  | jq '[.dynamicActiveSecrets[] | select(.name == "default")][0]
         .secret.tlsCertificate.certificateChain.inlineBytes' -r \
  | base64 -d | openssl x509 -noout -text | grep URI
```

**Expected Output:**

```text
URI:spiffe://cluster.local/ns/bookinfo/sa/bookinfo-productpage
```

**Questions:**

- What namespace and service account does this identity belong to?
- Why is the SPIFFE URI format significant for mTLS peer verification?

---

## Part 4 — Access Debug Endpoints

### Exercise 4.1 — ControlZ Dashboard

**Task:** Open the ControlZ dashboard for istiod.

**Commands:**

```bash
istioctl dashboard controlz deployment/istiod.istio-system
```

The dashboard opens at `http://localhost:9876`. Explore the **Logging** tab to view and change istiod log scopes.

> **Exam tip:** On the exam you can change istiod log levels without a UI using `istioctl admin log --level <scope>:<level> -n istio-system`.

### Exercise 4.2 — istiod Debug Endpoints

**Task:** Query the istiod debug port for version and sync state information.

**Commands:**

```bash
kubectl -n istio-system port-forward svc/istiod 15014:15014 &
sleep 2

curl -s http://localhost:15014/version

curl -s http://localhost:15014/debug/syncz | head -40

kill %1
```

**Questions:**

- What information does `/debug/syncz` provide compared to `istioctl proxy-status`?

---

## Part 5 — Run a Pre-check

### Exercise 5.1 — istioctl x precheck

**Task:** Run a cluster-level health check using `istioctl x precheck`.

**Commands:**

```bash
istioctl x precheck
```

Review the output. Any warnings indicate potential issues with the current installation or upgrade path.

```bash
# If you plan to simulate an upgrade check from 1.30 to 1.31:
istioctl x precheck --from-version 1.30
```

---

## Challenge Exercise

**Scenario:** A colleague reports that new pods in the `challenge` namespace are starting without an `istio-proxy` container even though injection is supposedly configured. Without changing any existing resources, determine and fix the root cause.

**Requirements:**

1. Create namespace `challenge` with the annotation `istio-injection: disabled` (note: label, not annotation).
2. Deploy any pod.
3. Use `istioctl` and `kubectl` commands only to identify the fault.
4. Fix it and confirm the next pod gets a sidecar.

**Hints:** Check both the namespace labels and the mutating webhook configuration. `kubectl describe` on a fresh pod often surfaces webhook-related events.

---

## Exam-Style Tasks

### Task 1: Fix pod-level injection override (5 pts)

**Setup (not part of the task):**

```bash
kubectl create namespace lab18-task
kubectl label namespace lab18-task istio-injection=enabled
kubectl run httpbin --image=mccutchen/go-httpbin:latest \
  -n lab18-task \
  --labels='sidecar.istio.io/inject=false'
```

Pod `httpbin` in namespace `lab18-task` shows `1/1` READY despite the namespace injection label. The team needs it in the mesh for mTLS. Find the cause and fix it.

**Time target:** 4 min

**Docs:** [Sidecar Injection](https://istio.io/v1.31/docs/setup/additional-setup/sidecar-injection/) (search: "per-pod injection override")

**Verify:**

```bash
kubectl get pod httpbin -n lab18-task
# NAME      READY   STATUS    RESTARTS   AGE
# httpbin   2/2     Running   0          20s
```

<details><summary>Solution</summary>

The pod carries the label `sidecar.istio.io/inject=false`, which overrides the namespace injection setting. Delete the pod and recreate it without the override label:

```bash
kubectl delete pod httpbin -n lab18-task
kubectl run httpbin --image=mccutchen/go-httpbin:latest -n lab18-task
kubectl get pod httpbin -n lab18-task
```

</details>

---

### Task 2: Fix IST0123 — namespace has both injection labels (5 pts)

**Setup (not part of the task):**

```bash
kubectl create namespace lab18-dual
kubectl label namespace lab18-dual istio-injection=enabled
kubectl label namespace lab18-dual 'istio.io/rev=1-31'
```

`istioctl analyze` reports IST0123 on namespace `lab18-dual`. Fix the injection label conflict.

**Time target:** 4 min

**Docs:** [Canary Upgrades](https://istio.io/v1.31/docs/setup/upgrade/canary/) (search: "revision label canary injection")

**Verify:**

```bash
istioctl analyze --namespace lab18-dual
# ✔ No validation issues found when analyzing namespace: lab18-dual.
kubectl get namespace lab18-dual --show-labels
```

<details><summary>Solution</summary>

Having both `istio-injection=enabled` and `istio.io/rev=<rev>` on the same namespace is a misconfiguration. Remove one label. To keep the default revision, remove the revision label:

```bash
kubectl label namespace lab18-dual 'istio.io/rev-'
```

To keep the pinned revision instead, remove the default injection label:

```bash
kubectl label namespace lab18-dual istio-injection-
```

</details>

---

### Task 3: Verify sidecar certificate validity (5 pts)

**Setup (not part of the task):** None. Use the `bookinfo` namespace in its current state.

Verify that the `productpage` pod in `bookinfo` holds an active, non-expired workload certificate and trust root. Confirm the SPIFFE identity namespace and service account match the pod.

**Time target:** 4 min

**Docs:** [Istio Security Architecture](https://istio.io/v1.31/docs/concepts/security/) (search: "SPIFFE identity SVID")

**Verify:**

```bash
PPOD=$(kubectl get pod -n bookinfo -l app=productpage \
  -o jsonpath='{.items[0].metadata.name}')
istioctl proxy-config secret "$PPOD".bookinfo
# RESOURCE NAME   TYPE        STATUS   VALID CERT  ...
# default         Cert Chain  ACTIVE   true        ...
# ROOTCA          CA          ACTIVE   true        ...
```

<details><summary>Solution</summary>

```bash
PPOD=$(kubectl get pod -n bookinfo -l app=productpage \
  -o jsonpath='{.items[0].metadata.name}')

# Check certificate status
istioctl proxy-config secret "$PPOD".bookinfo
```

Both `default` (workload cert chain) and `ROOTCA` (trust root) must show `STATUS: ACTIVE` and `VALID CERT: true`. The `NOT AFTER` date must be in the future.

The SPIFFE identity follows the format `spiffe://cluster.local/ns/<namespace>/sa/<serviceaccount>`. For `productpage` in `bookinfo` the expected identity is `spiffe://cluster.local/ns/bookinfo/sa/bookinfo-productpage`. Confirm the identity from the pod's service account:

```bash
kubectl get pod "$PPOD" -n bookinfo \
  -o jsonpath='{.spec.serviceAccountName}'
# bookinfo-productpage
```

</details>

---

### Task 4: Diagnose injection eligibility with check-inject (5 pts)

**Setup (not part of the task):**

```bash
kubectl create namespace lab18-check
kubectl create deployment httpbin --image=mccutchen/go-httpbin:latest \
  -n lab18-check
```

Pods in namespace `lab18-check` start with `1/1` READY. Use `istioctl experimental check-inject` to identify why injection is not occurring. Fix the namespace configuration so new pods receive sidecars.

**Time target:** 5 min

**Docs:** [Sidecar Injection](https://istio.io/v1.31/docs/setup/additional-setup/sidecar-injection/) (search: "check-inject diagnostic")

**Verify:**

```bash
kubectl get pod -n lab18-check
# httpbin-...  2/2  Running  ...
istioctl proxy-status | grep lab18-check
```

<details><summary>Solution</summary>

```bash
# Step 1 — diagnose
istioctl experimental check-inject -n lab18-check deployment/httpbin
# Output shows: pod not injected; namespace lacks injection label

# Step 2 — fix
kubectl label namespace lab18-check istio-injection=enabled

# Step 3 — restart to trigger injection
kubectl -n lab18-check rollout restart deployment/httpbin

# Step 4 — verify
kubectl get pod -n lab18-check
```

</details>

---

## Cleanup

```bash
kubectl delete namespace lab18
# If you created the challenge namespace:
kubectl delete namespace challenge --ignore-not-found
```

---

## Summary

In this lab you:

- Verified istiod health with `kubectl` and `istioctl version`.
- Observed SYNCED and absent proxy states with `istioctl proxy-status`.
- Diagnosed and fixed a sidecar injection failure caused by a missing namespace label.
- Inspected sidecar certificates and SPIFFE identity with `istioctl proxy-config secret`.
- Accessed the ControlZ dashboard and istiod debug port.
- Ran `istioctl x precheck` to verify cluster readiness.

---

## Solutions

<details>

<summary>Exercise 1.1 — What does an empty ENDPOINTS column indicate?</summary>

An empty ENDPOINTS column for the `istiod` service means no istiod pod is running and passing its readiness probe. Because both the injection webhook and the validation webhook are fail-close, this causes all new pod creation and all Istio resource `kubectl apply` operations to fail with a "no endpoints available" error.

</details>

<details>

<summary>Exercise 1.2 — What causes a proxy to be missing from proxy-status?</summary>

A proxy missing from `istioctl proxy-status` is not connected to any istiod instance. Common causes include: (1) the pod was not injected and therefore has no Envoy proxy; (2) the proxy cannot reach istiod at the discovery address (e.g., network policy blocking port 15012); (3) istiod was scaled to zero or restarted and the proxy has not yet reconnected.

</details>

<details>

<summary>Challenge — Fixing injection when the label is correct but injection still fails</summary>

The fault is that the namespace has the **annotation** `istio-injection: disabled` rather than the **label** `istio-injection=disabled`. Annotations have no effect on webhook namespace selection; only labels matter. The fix is to remove the annotation and add the label:

```bash
kubectl annotate namespace challenge istio-injection-
kubectl label namespace challenge istio-injection=enabled
```

Then delete and recreate a test pod to confirm injection.

</details>

---

**Next Lab:** [Lab 19 — Troubleshooting the Data Plane](lab-19-troubleshooting-data-plane.md)

**Domain Reference:** [Troubleshooting the Control Plane](../../domains/04-troubleshooting/troubleshooting-control-plane.md)
