# Upgrading Istio

## Overview

Istio supports two upgrade strategies: **canary** (recommended for production) and **in-place**
(simpler but riskier). The ICA exam expects you to understand both approaches, know the commands
involved, and explain when each is appropriate. The realistic exam scenario is upgrading from a
1.30.x installation to Istio **1.31.6**.

---

## Key Topics

### Pre-Upgrade Checklist

Before any upgrade, run the precheck command with the **new** version's `istioctl` binary:

```bash
istioctl x precheck
```

Successful output:

```text
✔ No issues found when checking the cluster. Istio is safe to install or upgrade!
  To get started, check out https://istio.io/latest/docs/setup/getting-started/.
```

The precheck scans for:

- Deprecated API versions in existing Istio resources
- CRD version compatibility with the target release
- Known upgrade blockers specific to the version pair

### Canary Upgrade (Recommended)

A **canary upgrade** installs the new control plane *beside* the existing one using Istio's
**revision** mechanism. Namespaces are migrated one at a time, so if problems appear you can
roll back without touching other workloads.

#### How revisions work

A revision is a named variant of the control plane. When you install with `--set revision=<name>`,
Istio:

1. Deploys a second `istiod` deployment named `istiod-<revision>`.
2. Creates a second mutating webhook named `istio-sidecar-injector-<revision>`.
3. Keeps the original control plane running.

Namespaces select which control plane to use via the `istio.io/rev` label.

**Naming convention:** Use the version string with dashes (dots are not valid in label values), for
example `1-31-6`:

```bash
# Install the new control plane alongside the existing 1.30.x one
istioctl install --set revision=1-31-6 --skip-confirmation
```

Confirm both control planes are running:

```bash
kubectl get pods -n istio-system -l app=istiod
kubectl get mutatingwebhookconfigurations | grep istio
```

#### Migrate a namespace to the new revision

Remove the old `istio-injection` label (it takes precedence over `istio.io/rev` and must be
removed) and add the revision label:

```bash
kubectl label namespace default istio-injection- istio.io/rev=1-31-6
```

Restart workloads to trigger re-injection with the new proxy:

```bash
kubectl rollout restart deployment -n default
```

Verify the new proxy version:

```bash
istioctl proxy-status --revision=1-31-6
```

> **Note:** `istioctl proxy-status` without `--revision` queries the default tag's control
> plane. During a canary, use `--revision=<new-rev>` to see proxies of a specific revision.

Migrate all application namespaces one by one before removing the old control plane.

#### Revision Tags

**Revision tags** let you use a stable label (e.g., `prod-stable`) instead of hard-coding the
version string in every namespace. You can then repoint the tag to migrate all namespaces at once:

```bash
# Create tags pointing to each revision
istioctl tag set prod-stable --revision 1-30-10
istioctl tag set prod-canary --revision 1-31-6

# Apply the stable tag to production namespaces
kubectl label namespace app-ns-1 istio.io/rev=prod-stable
kubectl label namespace app-ns-2 istio.io/rev=prod-stable

# Apply canary tag to a test namespace
kubectl label namespace app-ns-3 istio.io/rev=prod-canary
```

Once the canary is validated, repoint the stable tag to the new revision and restart workloads:

```bash
istioctl tag set prod-stable --revision 1-31-6 --overwrite

kubectl rollout restart deployment -n app-ns-1
kubectl rollout restart deployment -n app-ns-2
```

List tags and their current revision targets:

```bash
istioctl tag list
```

#### The Default Tag

The `default` tag is special: it handles injection for namespaces labeled `istio-injection=enabled`
(without a `istio.io/rev` label), validates resources, and owns singleton control-plane tasks.
After migration, point it at the new revision:

```bash
istioctl tag set default --revision 1-31-6
```

If the cluster originally had a non-revisioned install (`istio-sidecar-injector`
`MutatingWebhookConfiguration` without a revision suffix), remove it to prevent duplicate injection:

```bash
kubectl delete mutatingwebhookconfiguration istio-sidecar-injector
```

#### Remove the Old Control Plane

After all namespaces and workloads are migrated:

```bash
istioctl uninstall --revision 1-30-10 -y
```

This removes the old istiod deployment and its webhook. Cluster-scoped CRDs and cluster roles are
shared by all revisions and are **not** removed.

#### Canary Rollback

If problems appear before all namespaces are migrated, roll back a namespace by switching its label
back to the old revision and restarting workloads:

```bash
kubectl label namespace default istio.io/rev=1-30-10 --overwrite
kubectl rollout restart deployment -n default
```

Then remove the canary control plane:

```bash
istioctl uninstall --revision 1-31-6 -y
```

### In-Place Upgrade

An **in-place upgrade** replaces the running control plane with the new version using the new
`istioctl upgrade` command. It is simpler but provides no incremental rollback for the data plane.

> The Istio docs explicitly state: **"Canary Upgrade is safer than doing an in-place upgrade and
> is the recommended upgrade method."**

#### Constraints

- The installed version must be at most **one minor version** behind the target.
- Istio must have been installed with `istioctl` (not Helm, and not with `--revision`).
- Use the **new version's** `istioctl` binary.

#### In-Place Upgrade Steps

```bash
# 1. Download and unpack the new istioctl
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.31.6 sh -
cd istio-1.31.6
export PATH=$PWD/bin:$PATH

# 2. Pre-flight check
istioctl x precheck

# 3. Upgrade (pass the same flags used during install)
istioctl upgrade --skip-confirmation

# 4. Restart workloads to update the data plane
kubectl rollout restart deployment -n default
```

Pass your original install flags or values file so customizations are not reverted:

```bash
istioctl upgrade -f my-istio.yaml --skip-confirmation
```

#### Downgrade

Downgrade follows the same steps, using the **older** version's `istioctl`:

```bash
cd istio-1.30.10
export PATH=$PWD/bin:$PATH
istioctl upgrade --skip-confirmation   # "upgrade" to 1.30.10
```

---

## Minimal Example

Canary upgrade from 1.30.10 to 1.31.6, one namespace:

```bash
# Pre-check with new binary
istioctl x precheck

# Install 1.31.6 alongside existing 1.30.10 revision
istioctl install --set revision=1-31-6 --skip-confirmation

# Migrate the default namespace (- removes the old label)
kubectl label namespace default istio-injection- istio.io/rev=1-31-6
kubectl rollout restart deployment -n default

# Verify new proxies, then remove old control plane
istioctl proxy-status --revision=1-31-6
istioctl uninstall --revision 1-30-10 -y
```

See [Lab 05 — Canary Upgrade](../../labs/01-installation-upgrades-configuration/lab-05-canary-upgrade.md) for a full walkthrough.

---

## Key Points to Remember

- **Canary** = two control planes run simultaneously; namespaces migrate incrementally. Recommended.
- **In-place** = single control plane replaced atomically; simpler but no incremental rollback.
- Revision names use dashes, not dots (`1-31-6`, not `1.31.6`).
- Remove `istio-injection` label before adding `istio.io/rev` (the former overrides the latter).
- Always `kubectl rollout restart deployment` after changing the revision label.
- `istioctl tag set` creates stable labels so you don't hard-code version strings in namespaces.
- `istioctl x precheck` must pass before any upgrade.
- In-place upgrade requires the installed version to be at most one minor version behind the target.

---

## Exam Focus

- **Curriculum:** Domain 1 — "Manage and upgrade Istio"; canary and in-place upgrade strategies.
- **Typical task:** On host `base`, install Istio 1.31.6 alongside the running 1.30.10 control plane using revision `1-31-6`. Migrate namespace `app-ns` to the new revision and verify that all pods report proxy version `1.31.6`.
- **Fastest approach:**
  1. `istioctl install --set revision=1-31-6 --skip-confirmation`
  2. `kubectl label namespace app-ns istio-injection- istio.io/rev=1-31-6`
  3. `kubectl rollout restart deployment -n app-ns`
  4. `istioctl proxy-status --revision=1-31-6` — confirm all pods show `1.31.6`
  5. `istioctl uninstall --revision 1-30-10 -y` (only after all namespaces migrated)
- **Find it in the docs:** [Canary Upgrades](https://istio.io/v1.31/docs/setup/upgrade/canary/) (search: "canary upgrade revision").
- **Common traps:**
  - Revision names use dashes, not dots: `1-31-6`, not `1.31.6` (dots are not valid in Kubernetes label values).
  - `istio-injection=enabled` takes precedence over `istio.io/rev`; remove it before labeling with a revision (`kubectl label ns <ns> istio-injection-`).
  - After relabeling a namespace, pods must be restarted (`kubectl rollout restart deployment`) to pick up the new proxy.
  - `istioctl proxy-status` without `--revision` queries the control plane behind the `default` tag, which may not be the new one; always use `--revision=<rev>` during a canary.
  - Removing the old revision before all namespaces are migrated leaves orphaned pods pointing at a deleted control plane.

---

## Study Resources

- [Istio 1.31 — Canary Upgrades](https://istio.io/v1.31/docs/setup/upgrade/canary/)
- [Istio 1.31 — In-Place Upgrades](https://istio.io/v1.31/docs/setup/upgrade/in-place/)
- [Istio 1.31 — General Upgrade Guide](https://istio.io/v1.31/docs/setup/upgrade/)

## Hands-On Practice

- [Lab 05 — Canary Upgrade](../../labs/01-installation-upgrades-configuration/lab-05-canary-upgrade.md)
