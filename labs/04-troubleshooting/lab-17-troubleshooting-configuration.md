# Lab 17 — Troubleshooting Configuration

## Objectives

By the end of this lab you will be able to:

1. Run `istioctl analyze` against a live namespace and interpret the output.
2. Identify and fix a VirtualService with an unresolvable host.
3. Identify and fix a missing DestinationRule subset.
4. Add the correct namespace injection label and verify pod injection.
5. Use `istioctl validate` to catch schema errors in local YAML files.

## Prerequisites

- Istio **1.31.x** installed in sidecar mode on a Kubernetes **1.36** cluster (see [Environment Setup](../README.md)).
- `istioctl` 1.31.6 on your PATH.
- Bookinfo sample application YAML files available at `istio-1.31.6/samples/bookinfo/`.

## Estimated Time

30 minutes.

---

## Part 1 — Deploy a Broken Bookinfo Configuration

### Exercise 1.1 — Set Up the Namespace

**Task:** Create a namespace and deploy bookinfo, but intentionally omit the injection label.

**Commands:**

```bash
kubectl create namespace lab17
kubectl apply -f istio-1.31.6/samples/bookinfo/platform/kube/bookinfo.yaml -n lab17
kubectl get pod -n lab17
```

**Expected Output:**

```text
NAME                              READY   STATUS    RESTARTS   AGE
details-v1-...                    1/1     Running   0          30s
ratings-v1-...                    1/1     Running   0          30s
reviews-v1-...                    1/1     Running   0          30s
productpage-v1-...                1/1     Running   0          30s
```

**Questions:**

- Why do the pods show `1/1` instead of `2/2`?
- What is missing from the namespace?

### Exercise 1.2 — Run istioctl analyze

**Task:** Run analysis on the namespace and identify the injection issue.

**Commands:**

```bash
istioctl analyze --namespace lab17
```

**Expected Output:**

```text
Info [IST0102] (Namespace lab17) The namespace is not enabled for Istio injection. Run 'kubectl label namespace lab17 istio-injection=enabled' to enable it, or 'kubectl label namespace lab17 istio-injection=disabled' to explicitly mark it as not needing injection.
```

**Questions:**

- What code is reported? What does it mean?
- Is this an error or an informational message?

### Exercise 1.3 — Fix the Injection Label

**Task:** Add the injection label and roll out the deployments.

**Commands:**

```bash
kubectl label namespace lab17 istio-injection=enabled
kubectl -n lab17 rollout restart deployment
kubectl get pod -n lab17 --watch
```

**Expected Output:**

```text
NAME                              READY   STATUS    RESTARTS   AGE
productpage-v1-...                2/2     Running   0          20s
```

> **Exam tip:** On the exam, `kubectl rollout restart deployment -n <ns>` restarts all deployments in one command. You do not need to restart them individually.

---

## Part 2 — Apply a Broken VirtualService

### Exercise 2.1 — Apply a VirtualService with a Wrong Host

**Task:** Apply the following VirtualService and observe the error.

**Commands:**

```bash
cat <<'EOF' | kubectl apply -n lab17 -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews-broken
spec:
  hosts:
    - reviews-typo
  http:
    - route:
        - destination:
            host: reviews-typo
            port:
              number: 9080
EOF

istioctl analyze --namespace lab17
```

**Expected Output:**

```text
Error [IST0101] (VirtualService lab17/reviews-broken) Referenced host not found: "reviews-typo"
```

**Questions:**

- What analysis code is reported?
- How do you determine the correct host name?

### Exercise 2.2 — Fix the Host Name

**Task:** Patch the VirtualService to use the correct host.

**Commands:**

```bash
kubectl patch virtualservice reviews-broken -n lab17 \
  --type json \
  -p '[{"op":"replace","path":"/spec/hosts/0","value":"reviews"},
       {"op":"replace","path":"/spec/http/0/route/0/destination/host","value":"reviews"}]'

istioctl analyze --namespace lab17
```

**Expected Output:**

```text
✔ No validation issues found when analyzing namespace: lab17.
```

> **Note:** Before moving on, delete `reviews-broken` to avoid a VirtualService host conflict in Part 3:
>
> ```bash
> kubectl delete virtualservice reviews-broken -n lab17
> ```

---

## Part 3 — Missing DestinationRule Subset

### Exercise 3.1 — Apply a Route That References a Missing Subset

**Task:** Apply a VirtualService that routes to a subset not yet defined.

**Commands:**

```bash
cat <<'EOF' | kubectl apply -n lab17 -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
    - reviews
  http:
    - route:
        - destination:
            host: reviews
            subset: v1
            port:
              number: 9080
EOF

istioctl analyze --namespace lab17
```

**Expected Output:**

```text
Error [IST0101] (VirtualService lab17/reviews) Referenced host+subset in destinationrule not found: "reviews+v1"
```

### Exercise 3.2 — Add the DestinationRule

**Task:** Apply the missing DestinationRule.

**Commands:**

```bash
cat <<'EOF' | kubectl apply -n lab17 -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
    - name: v3
      labels:
        version: v3
EOF

istioctl analyze --namespace lab17
```

**Expected Output:**

```text
✔ No validation issues found when analyzing namespace: lab17.
```

---

## Part 4 — Validate Local YAML Files

### Exercise 4.1 — Validate Before Applying

**Task:** Use `istioctl validate` to check a local file for schema errors before applying it.

**Commands:**

```bash
cat <<'EOF' > /tmp/bad-dr.yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: bad-dr
spec:
  host: reviews
  trafficPolicy:
    tls:
      mode: INVALID_MODE
EOF

istioctl validate -f /tmp/bad-dr.yaml
```

**Expected Output:**

```text
Error: 1 error occurred:
    * DestinationRule//bad-dr: cannot parse proto message: unknown value "\"INVALID_MODE\"" for enum istio.networking.v1alpha3.ClientTLSSettings.TLSmode
```

**Questions:**

- What is the difference between `istioctl validate` and `istioctl analyze`?
- When would you use each?

---

## Challenge Exercise

**Scenario:** A colleague applied bookinfo networking resources to the `lab17` namespace, but the productpage returns errors. Run `istioctl analyze` and find all issues. For each issue, explain what is broken and how to fix it.

**Requirements:**

1. At least one IST0101 reference error.
2. At least one IST0118 port naming issue.
3. At least one IST0123 multiple injection labels issue.

**Hint:** Apply the files from `istio-1.31.6/samples/bookinfo/networking/` and then modify them to introduce each fault. Use `istioctl analyze --all-namespaces` to see the full picture.

---

## Cleanup

```bash
kubectl delete namespace lab17
rm -f /tmp/bad-dr.yaml
```

---

## Summary

In this lab you:

- Used `istioctl analyze` to find IST0102 (no injection label), IST0101 (bad host reference), and reference errors for missing subsets.
- Fixed the injection label and performed a rollout restart to inject sidecars.
- Used `istioctl validate` to check a local file for schema errors before applying.
- Learned when each tool is appropriate.

---

## Solutions

<details>

<summary>Exercise 2.1 — Why is IST0101 reported and what is the correct host?</summary>

IST0101 (ReferencedResourceNotFound) is reported because Istio resolves the `hosts` field against existing Kubernetes services. `reviews-typo` is not a service in the `lab17` namespace. The correct name is `reviews` (matching the Kubernetes service created by the bookinfo manifest).

</details>

<details>

<summary>Exercise 4.1 — Difference between validate and analyze</summary>

`istioctl validate -f` checks YAML files against the Istio API schema. It catches invalid field values, unknown fields, and type errors. It does not require a cluster and cannot check cross-resource references (e.g., whether a referenced subset exists).

`istioctl analyze` checks cross-resource consistency in a live cluster (or simulated cluster). It catches missing referenced resources, label conflicts, and configuration that is structurally valid but logically broken. Use `validate` in CI before apply; use `analyze` to investigate a running cluster.

</details>

---

**Next Lab:** [Lab 18 — Troubleshooting the Control Plane](lab-18-troubleshooting-control-plane.md)

**Domain Reference:** [Troubleshooting Configuration](../../domains/04-troubleshooting/troubleshooting-configuration.md)
