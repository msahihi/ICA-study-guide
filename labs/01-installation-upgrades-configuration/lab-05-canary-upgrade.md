# Lab 05 — Canary Upgrade from 1.30.x to 1.31.6

## Objectives

By the end of this lab you will be able to:

1. Simulate a running 1.30.x Istio installation.
2. Run the pre-upgrade check with the new `istioctl` binary.
3. Install the new 1.31.6 control plane alongside the old one using a revision.
4. Migrate a namespace from the old revision to the new one.
5. Use revision tags to manage namespace labels.
6. Remove the old control plane after migration.

## Prerequisites

- Kubernetes 1.36 cluster (kind cluster named `ica`; see [../README.md](../README.md)).
- Istio not currently installed (clean cluster or run cleanup from Lab 04).
- `istioctl` for both **1.30.10** (old) and **1.31.6** (new) on your machine.
- Istio version target: upgrading **1.30.10 → 1.31.6**.
- Approximately 45 minutes.

## Estimated Time

45 minutes.

---

## Setup — Install Istio 1.30.10

> This setup step installs the "old" control plane you will be upgrading from.

**Commands:**

```bash
# Download 1.30.10
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.30.10 sh -
cd istio-1.30.10

# Install with revision 1-30-10
./bin/istioctl install \
  --set revision=1-30-10 \
  --set profile=default \
  --skip-confirmation

# Verify
kubectl get pods -n istio-system
kubectl get mutatingwebhookconfigurations | grep istio
```

**Expected Output (pods):**

```text
NAME                                   READY   STATUS    RESTARTS   AGE
istiod-1-30-10-...                      1/1     Running   0          ...
istio-ingressgateway-...               1/1     Running   0          ...
```

**Expected Output (webhooks):**

```text
istio-revision-tag-default            ...
istio-sidecar-injector-1-30-10         ...
```

Label the `default` namespace to use revision `1-30-10` and deploy a test application:

```bash
cd ..   # back to your working directory
kubectl label namespace default istio.io/rev=1-30-10

# Deploy bookinfo
kubectl apply -f istio-1.30.10/samples/bookinfo/platform/kube/bookinfo.yaml

# Wait for pods
kubectl get pods -n default -w
```

Verify that bookinfo pods have the 1.30 proxy version:

```bash
./istio-1.30.10/bin/istioctl proxy-status | head -6
```

---

## Part 1 — Pre-Flight Check with the New Binary

**Task:** Download `istioctl` 1.31.6 and run the pre-upgrade check.

**Commands:**

```bash
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.31.6 sh -
cd istio-1.31.6
export PATH=$PWD/bin:$PATH

# Pre-check with the new binary
istioctl x precheck
```

**Expected Output:**

```text
✔ No issues found when checking the cluster. Istio is safe to install or upgrade!
  To get started, check out https://istio.io/latest/docs/setup/getting-started/.
```

**Questions:**

1. Why must you use the **new version's** `istioctl` binary for the pre-check, not the old one?
2. What would happen if you ran the upgrade on a cluster where the pre-check reported issues?

---

## Part 2 — Install the New Control Plane

**Task:** Install Istio 1.31.6 alongside the existing 1.30.10 control plane using `revision=1-31-6`.

**Commands:**

```bash
istioctl install \
  --set revision=1-31-6 \
  --set profile=default \
  --skip-confirmation

# Confirm both control planes are running
kubectl get pods -n istio-system -l app=istiod
kubectl get mutatingwebhookconfigurations | grep istio
```

**Expected Output (istiod pods):**

```text
NAME                     READY   STATUS    RESTARTS   AGE
istiod-1-30-10-...        1/1     Running   0          ...
istiod-1-31-6-...        1/1     Running   0          ...
```

**Expected Output (webhooks):**

```text
istio-revision-tag-default          ...
istio-sidecar-injector-1-30-10       ...
istio-sidecar-injector-1-31-6       ...
```

**Questions:**

1. How does Kubernetes know which `istiod` to use for a given namespace?
2. Can the two control planes run permanently side by side? What is the operational concern?

---

## Part 3 — Migrate a Namespace

**Task:** Migrate the `default` namespace from revision `1-30-10` to `1-31-6` and restart
workloads.

**Commands:**

```bash
# Switch the namespace label (- removes istio.io/rev first if using old injection)
kubectl label namespace default istio.io/rev=1-31-6 --overwrite

# Restart workloads to inject the new proxy
kubectl rollout restart deployment -n default

# Watch pods restart
kubectl get pods -n default -w
```

Once all pods are running, verify that sidecars are using the new proxy:

```bash
istioctl proxy-status --revision=1-31-6
```

**Expected Output** (abbreviated):

```text
NAME                                     CLUSTER     ISTIOD                  VERSION  SUBSCRIBED TYPES
details-v1-....default                   Kubernetes  istiod-1-31-6-...       1.31.6   4 (CDS,LDS,EDS,RDS)
productpage-v1-....default               Kubernetes  istiod-1-31-6-...       1.31.6   4 (CDS,LDS,EDS,RDS)
...
```

> **Note:** `istioctl proxy-status` without `--revision` defaults to the installation without
> an explicit revision label (the `default` tag). During a canary upgrade you must specify
> `--revision=1-31-6` (or `--revision=1-30-10`) to query a specific control plane.

**Questions:**

1. What would happen to running traffic during the `kubectl rollout restart`?
2. How could you check that all pods in a namespace have the new proxy before proceeding to
   remove the old control plane?

---

## Part 4 — Use Revision Tags

**Task:** Create revision tags to manage multiple namespaces without hard-coding version strings.

**Commands:**

```bash
# Create a stable tag pointing to the old revision (simulate pre-upgrade state)
istioctl tag set prod-stable --revision 1-30-10

# Create a canary tag pointing to the new revision
istioctl tag set prod-canary --revision 1-31-6

# List all tags
istioctl tag list
```

**Expected Output:**

```text
TAG           REVISION  NAMESPACES
default       1-30-10    
prod-canary   1-31-6    
prod-stable   1-30-10    
```

Create a `staging` namespace and assign it to `prod-canary`:

```bash
kubectl create namespace staging
kubectl label namespace staging istio.io/rev=prod-canary
kubectl label namespace staging istio-injection-
```

Deploy a test pod to `staging`:

```bash
kubectl run testpod --image=curlimages/curl -n staging -- sleep infinity
kubectl get pod testpod -n staging
```

**Expected Output:**

```text
NAME      READY   STATUS    RESTARTS   AGE
testpod   2/2     Running   0          ...
```

The `2/2` READY count confirms `istio-proxy` was injected. On Kubernetes 1.29+ Istio 1.31
uses native sidecars (`istio-proxy` runs as an init container with `restartPolicy: Always`),
so `{.spec.containers[*].name}` returns only `testpod`; use the READY count to verify injection.

Repoint the `prod-stable` tag to 1.31.6 to simulate completing the upgrade:

```bash
istioctl tag set prod-stable --revision 1-31-6 --overwrite
istioctl tag list
```

**Questions:**

1. What is the advantage of using revision tags over labeling namespaces directly with the
   version string?
2. After `istioctl tag set prod-stable --revision 1-31-6 --overwrite`, do existing workloads in
   namespaces using `prod-stable` automatically get the new proxy?

---

## Part 5 — Remove the Old Control Plane

**Task:** After confirming all namespaces are on 1.31.6, remove the 1.30.10 control plane.

First, verify no namespace is still using revision `1-30-10`:

```bash
kubectl get namespace -l istio.io/rev=1-30-10
istioctl proxy-status | grep "1.30"
```

Both commands should return no output (or no 1.30 proxies).

Remove the old control plane:

```bash
./istio-1.30.10/bin/istioctl uninstall --revision 1-30-10 -y
```

Verify only the 1.31.6 control plane remains:

```bash
kubectl get pods -n istio-system -l app=istiod
kubectl get mutatingwebhookconfigurations | grep istio
```

**Expected Output:**

```text
NAME               READY   STATUS    RESTARTS   AGE
istiod-1-31-6-...  1/1     Running   0          ...
```

**Questions:**

1. What resources are shared between revisions and are NOT removed by `istioctl uninstall --revision`?
2. What command would you use if you needed to remove ALL Istio resources, including shared ones?

---

## Challenge Exercise

**Scenario:** A colleague accidentally removed the `istio.io/rev` label from the `default`
namespace before the migration was complete. Pods in `default` are still running 1.30.10 proxies
but the namespace has no revision label. You need to re-enroll `default` in the 1.31.6 revision
using the `prod-stable` tag (now pointing to 1.31.6).

**Requirements:**

1. Set the `default` namespace to use the `prod-stable` tag.
2. Restart workloads in `default`.
3. Verify all pods in `default` are using the 1.31.6 proxy.

**Hints:**

- Tags are referenced via the `istio.io/rev` label, not `istio-injection`.
- `istioctl proxy-status` shows the proxy version for each pod.

<details>

<summary>Solution</summary>

```bash
# 1. Apply the prod-stable tag to default
kubectl label namespace default istio.io/rev=prod-stable --overwrite
kubectl label namespace default istio-injection-

# 2. Restart workloads
kubectl rollout restart deployment -n default

# 3. Verify
istioctl proxy-status | grep default
# All entries should show version 1.31.6
```

</details>

---

## Exam-Style Tasks

### Task 1: Verify proxy versions on the upgraded cluster (5 pts)

On host `base`, confirm that all sidecar proxies in namespace `default` are connected to
`istiod-1-31-6` and running version `1.31.6`. Save the full `proxy-status` output to
`/tmp/proxy-status.txt`.

**Time target:** 4 min

**Docs:** [Canary Upgrades](https://istio.io/v1.31/docs/setup/upgrade/canary/) (search: "proxy-status revision")

**Verify:**

```bash
grep "\.default " /tmp/proxy-status.txt | head -3
# Expected: lines showing istiod-1-31-6 and version 1.31.6

grep "1\.30\." /tmp/proxy-status.txt
# Expected: no output (no 1.30 proxies remain)
```

<details>
<summary>Solution</summary>

```bash
istioctl proxy-status --revision=1-31-6 > /tmp/proxy-status.txt
grep "\.default " /tmp/proxy-status.txt
```

</details>

### Task 2: Create a revision tag and enroll a new namespace (8 pts)

On host `base`, create a revision tag named `testing` that points to revision `1-31-6`. Create
namespace `istio-testing` and configure it for sidecar injection via the `testing` tag (use
`istio.io/rev=testing`, not `istio-injection=enabled`). Deploy a Pod named `probe` using image
`curlimages/curl` running `sleep 3600` in namespace `istio-testing`.

After this task: tag `testing` → `1-31-6`; namespace `istio-testing` has label
`istio.io/rev=testing`; pod `probe` running in `istio-testing` with sidecar injected (READY 2/2).

**Time target:** 6 min

**Docs:** [Canary Upgrades](https://istio.io/v1.31/docs/setup/upgrade/canary/) (search: "revision tag set namespace")

**Verify:**

```bash
kubectl get pod probe -n istio-testing
# Expected: NAME   READY   STATUS    RESTARTS
#           probe  2/2     Running   0

istioctl tag list | grep testing
# Expected: testing  1-31-6  istio-testing
```

<details>
<summary>Solution</summary>

```bash
# Create the revision tag
istioctl tag set testing --revision 1-31-6

# Create and label the namespace
kubectl create namespace istio-testing
kubectl label namespace istio-testing istio.io/rev=testing

# Deploy the probe pod
kubectl run probe --image=curlimages/curl -n istio-testing -- sleep 3600

# Wait for the pod to be ready
kubectl wait pod/probe -n istio-testing --for=condition=Ready --timeout=60s
kubectl get pod probe -n istio-testing
```

</details>

### Task 3: Repoint the default tag and migrate namespace default to injection label (7 pts)

On host `base`, the `default` revision tag currently points to revision `1-30-10` (now removed).
Repoint it to revision `1-31-6` using `--overwrite`. Then migrate namespace `default` away from
its hard-coded `istio.io/rev` label: replace it with `istio-injection=enabled` so the namespace
uses the `default` tag. Restart all Deployments in `default` to verify injection still works.

After this task: `default` tag → `1-31-6`; namespace `default` has `istio-injection=enabled` and
no `istio.io/rev` label; all bookinfo Deployments are ready.

**Time target:** 6 min

**Docs:** [Canary Upgrades](https://istio.io/v1.31/docs/setup/upgrade/canary/) (search: "default revision tag overwrite")

**Verify:**

```bash
istioctl tag list | grep "^default"
# Expected: default  1-31-6  
# (NAMESPACES column is empty: namespace uses istio-injection=enabled, not istio.io/rev=default)

kubectl get namespace default --show-labels | grep "istio-injection=enabled"
# Expected: shows the label

kubectl get pods -n default
# Expected: all pods Running 2/2
```

<details>
<summary>Solution</summary>

```bash
# Repoint the default tag to the new revision
istioctl tag set default --revision 1-31-6 --overwrite

# Remove the hard-coded revision label; add the injection label
kubectl label namespace default istio.io/rev- istio-injection=enabled

# Restart bookinfo deployments
kubectl rollout restart deployment -n default
kubectl rollout status deployment -n default
```

</details>

---

## Cleanup

```bash
# Remove workloads and namespaces first (before removing tags that reference them)
kubectl delete -f istio-1.31.6/samples/bookinfo/platform/kube/bookinfo.yaml
kubectl delete namespace staging

# Remove the revision label from default so tag remove does not prompt
kubectl label namespace default istio.io/rev-

# Remove revision tags (use -y to skip confirmation)
istioctl tag remove prod-stable -y
istioctl tag remove prod-canary -y

# Uninstall Istio
istioctl uninstall --purge -y
kubectl delete namespace istio-system
```

---

## Summary

In this lab you:

- Installed Istio 1.30.10 with a revision label as a starting point.
- Ran `istioctl x precheck` with the 1.31.6 binary to confirm upgrade readiness.
- Installed 1.31.6 alongside 1.30.10 using `--set revision=1-31-6`.
- Migrated the `default` namespace by updating `istio.io/rev` and running `kubectl rollout restart`.
- Created revision tags (`prod-stable`, `prod-canary`) for stable namespace management.
- Removed the old control plane with `istioctl uninstall --revision 1-30-10`.

> **Exam-speed tip:** The canary upgrade sequence is: precheck → install new revision → relabel
> namespace (`istio.io/rev=<new>`) + remove old label → rollout restart → proxy-status → uninstall
> old revision. Know the syntax of `istioctl tag set <tag> --revision <rev>` and
> `istioctl tag set <tag> --revision <rev> --overwrite`.

---

## Solutions

<details>

<summary>Part 1 — Questions</summary>

1. The pre-check scans for issues that would affect the **upgrade target** version. The old binary
   only knows about issues relevant to 1.30.x; it cannot check 1.31-specific compatibility
   requirements.
2. The upgrade may succeed but leave the cluster in an inconsistent or broken state. Pre-check
   issues are blockers that must be resolved first.

</details>

<details>

<summary>Part 2 — Questions</summary>

1. Each `istiod` registers a mutating webhook with a name containing the revision (`istio-sidecar-injector-1-30-10`, etc.). Namespaces select a webhook via the `istio.io/rev` label, which Kubernetes matches to the correct webhook configuration.
2. Technically yes, but each control plane consumes memory and CPU. The operational concern is
   drift: if the old revision is never cleaned up, it still processes xDS for any pods still
   labeled for it, increasing resource usage and complexity.

</details>

<details>

<summary>Part 3 — Questions</summary>

1. Kubernetes `rollout restart` performs a rolling update, replacing pods one at a time. With a
   properly configured PodDisruptionBudget, traffic continues to be served by the remaining old
   pods during the transition. There is no full downtime.
2. `istioctl proxy-status` lists the proxy version for each pod. If any pod shows the old version,
   it has not been restarted yet.

</details>

<details>

<summary>Part 4 — Questions</summary>

1. Tags allow you to migrate many namespaces at once by repointing a single tag, without editing
   every namespace's label. You can also use human-readable names (`prod-stable`) instead of
   version strings (`1-31-6`) in your namespace labels.
2. No. Existing pods are NOT automatically restarted. You must run `kubectl rollout restart
   deployment` in each affected namespace to pick up the new proxy version.

</details>

<details>

<summary>Part 5 — Questions</summary>

1. CRDs and cluster-scoped resources (ClusterRoles, ClusterRoleBindings) are shared by all
   revisions and are not removed by `istioctl uninstall --revision`.
2. `istioctl uninstall --purge` removes all Istio resources including shared cluster-scoped ones.
   Use it only when removing the last control plane from the cluster.

</details>
