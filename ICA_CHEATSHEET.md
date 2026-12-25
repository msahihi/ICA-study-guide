# ICA Exam Cheatsheet & Study Guide

> Quick Reference for the Istio Certified Associate (ICA) exam

**Version**: v1.0.0 | **Last Updated**: 2026-12-21 | **Covers**: Istio v1.31.x (examples use 1.31.6), Kubernetes v1.36, Gateway API v1.6.0, Helm v3

## Table of Contents

1. [Domain 1 - Installation, Upgrades & Configuration (20%)](#domain-1---installation-upgrades--configuration-20)
2. [Domain 2 - Traffic Management (35%)](#domain-2---traffic-management-35)
3. [Domain 3 - Securing Workloads (25%)](#domain-3---securing-workloads-25)
4. [Domain 4 - Troubleshooting (20%)](#domain-4---troubleshooting-20)
5. [Essential Commands](#essential-commands)
6. [Quick Reference Tables](#quick-reference-tables)
7. [Common Patterns & Best Practices](#common-patterns--best-practices)
8. [Exam Tips](#exam-tips)
9. [Speed Sheet](#speed-sheet)

---

## Domain 1 - Installation, Upgrades & Configuration (20%)

<details>
<summary><strong>Key Concepts Summary</strong></summary>

### Installing with istioctl

*Source: [domains/01-installation-upgrades-configuration/installing-with-istioctl.md](domains/01-installation-upgrades-configuration/installing-with-istioctl.md)*

- `istioctl install` is the recommended install method; always run `istioctl x precheck` first
- Profiles are starting points: layer `--set` flags or an `IstioOperator` file (`-f`) on top
- `istioctl manifest generate` renders manifests for GitOps (1.31 adds `-o <file>`); it does not create the namespace or prune
- Sidecar injection needs the `istio-injection=enabled` namespace label plus a pod restart
- `istioctl uninstall --purge -y` removes cluster-scoped resources; delete `istio-system` separately

### Installing with Helm

*Source: [`domains/01-installation-upgrades-configuration/installing-with-helm.md`](domains/01-installation-upgrades-configuration/installing-with-helm.md)*

- Install order: `base` (CRDs) then `istiod` then `gateway`
- 1.31 chart repository: `https://blob.istio.io/istio-release/charts`; the old GCP-hosted URL is not used for 1.31
- `helm delete` does not remove CRDs
- Use `--wait` so Helm blocks until pods are ready

### Sidecar and Ambient Modes

*Source: [domains/01-installation-upgrades-configuration/sidecar-and-ambient-modes.md](domains/01-installation-upgrades-configuration/sidecar-and-ambient-modes.md)*

- Sidecar: one Envoy per pod, full feature set, restart pods after labeling
- Ambient: ztunnel per node (L4, mTLS) plus optional waypoint proxies (L7); no pod restart
- Enroll a namespace in ambient: `kubectl label namespace <ns> istio.io/dataplane-mode=ambient`
- Ambient has been generally available since Istio 1.24
- The exam mostly exercises sidecar mode with `istioctl`

### Customizing the Installation

*Source: [domains/01-installation-upgrades-configuration/customizing-installation.md](domains/01-installation-upgrades-configuration/customizing-installation.md)*

- `IstioOperator` has `meshConfig`, `components` and `values` sections
- Most common customization: `meshConfig.accessLogFile=/dev/stdout`
- Per-component Kubernetes tuning lives under `components.<name>.k8s`
- Add extra gateways with a separate `IstioOperator` using `profile: empty`

### Upgrading Istio

*Source: [`domains/01-installation-upgrades-configuration/upgrading-istio.md`](domains/01-installation-upgrades-configuration/upgrading-istio.md)*

- **Canary**: install a new revision beside the old one, migrate namespaces gradually, then remove the old revision
- **In-place**: replace the single control plane at once; simpler, no incremental rollback
- Revision names use dashes (`1-31-6`)
- Remove the `istio-injection` label before using `istio.io/rev=<revision>`, then `kubectl rollout restart`
- `istioctl tag set <tag> --revision <rev>` gives namespaces a stable label

</details>

---

## Domain 2 - Traffic Management (35%)

<details>
<summary><strong>Key Concepts Summary</strong></summary>

### Ingress Gateways

*Source: [domains/02-traffic-management/ingress-gateways.md](domains/02-traffic-management/ingress-gateways.md)*

- Classic ingress needs a `Gateway` and a `VirtualService` that references it in `gateways:`
- The Gateway `selector` matches the gateway pod labels (default `istio: ingressgateway`)
- TLS configuration lives in the Gateway, not the VirtualService
- Gateway API: `gatewayClassName: istio` makes Istio provision the gateway pod; routes use `HTTPRoute`
- kind has no cloud load balancer: use NodePort or `kubectl port-forward`

### Routing

*Source: [domains/02-traffic-management/virtual-services-routing.md](domains/02-traffic-management/virtual-services-routing.md)*

- First match wins: order specific rules before general ones
- Conditions inside one `match` entry are AND; separate list entries are OR
- `gateways: [mesh]` targets sidecar traffic; naming a Gateway restricts the rule to that gateway
- Supports rewrite, redirect, header manipulation, `mirror` (fire-and-forget) and delegation
- End with a catch-all route to avoid dropping unmatched traffic

### DestinationRules

*Source: [domains/02-traffic-management/destination-rules-traffic-policies.md](domains/02-traffic-management/destination-rules-traffic-policies.md)*

- `host` must match the Service name (or FQDN); subsets select pods by label
- `trafficPolicy` covers `loadBalancer`, `connectionPool`, `outlierDetection` and `tls`
- Port-level settings override, not merge with, the top-level policy
- 1.31 adds `zoneAwareLbSetting`; `localityLbSetting` is the static-percentage option
- Verify with `istioctl proxy-config cluster <pod> --fqdn <host>`

### Traffic Shifting

*Source: [domains/02-traffic-management/traffic-shifting.md](domains/02-traffic-management/traffic-shifting.md)*

- Weights must sum to exactly 100
- Define the subsets (DestinationRule) before referencing them in the VirtualService
- The split is enforced by the proxy, not by replica counts
- Roll back by restoring 100/0

### Egress and External Services

*Source: [domains/02-traffic-management/egress-and-external-services.md](domains/02-traffic-management/egress-and-external-services.md)*

- `outboundTrafficPolicy.mode`: `ALLOW_ANY` (default) or `REGISTRY_ONLY` (needs a ServiceEntry per host)
- ServiceEntry: `location: MESH_EXTERNAL` or `MESH_INTERNAL`; `resolution: DNS`, `STATIC` or `NONE`
- WorkloadEntry/WorkloadGroup bring VMs into the mesh
- Egress gateway needs a Gateway, a VirtualService and a ServiceEntry together

### Resilience

*Source: [domains/02-traffic-management/resilience.md](domains/02-traffic-management/resilience.md)*

- Timeouts and retries are in the **VirtualService** (`http[].timeout`, `http[].retries`)
- Circuit breaking is in the **DestinationRule** (`connectionPool` plus `outlierDetection`)
- `perTryTimeout` is per attempt; `timeout` is the overall limit
- Locality failover needs `outlierDetection` to trigger
- Test circuit breaking with fortio

### Fault Injection

*Source: [domains/02-traffic-management/fault-injection.md](domains/02-traffic-management/fault-injection.md)*

- `http[].fault.delay` (`fixedDelay`) and `http[].fault.abort` (`httpStatus`), each with `percentage.value`
- Applied by the calling proxy (client sidecar or ingress gateway)
- `timeout` and `retries` in the same route do not act on injected faults (the fault filter runs before the router); put them on the caller's VirtualService
- Scope a fault to a user with `match.headers`
- Remove faults by deleting the `fault` block

</details>

---

## Domain 3 - Securing Workloads (25%)

<details>
<summary><strong>Key Concepts Summary</strong></summary>

### Mutual TLS

*Source: [domains/03-securing-workloads/mutual-tls-peer-authentication.md](domains/03-securing-workloads/mutual-tls-peer-authentication.md)*

- `PeerAuthentication` configures the server side; clients use auto-mTLS
- Modes: `PERMISSIVE` (default), `STRICT`, `DISABLE`
- Narrowest scope wins: workload, then namespace, then mesh-wide (policy in `istio-system` with no selector)
- Port-level mTLS needs a workload selector and uses the container port
- A client with no sidecar calling a STRICT workload gets a connection reset

### JWT Authentication

*Source: [domains/03-securing-workloads/jwt-request-authentication.md](domains/03-securing-workloads/jwt-request-authentication.md)*

- `RequestAuthentication` only validates tokens that are present: invalid token gives 401, missing token passes through
- To require a token, add an `AuthorizationPolicy` with `requestPrincipals: ["*"]` (or a DENY on `notRequestPrincipals: ["*"]`)
- Request principal format is `<iss>/<sub>`
- Use `request.auth.claims[name]` in `when` conditions
- `fromHeaders` accepts tokens from custom headers; `forwardOriginalToken: true` forwards the token upstream

### Authorization Policies

*Source: [domains/03-securing-workloads/authorization-policies.md](domains/03-securing-workloads/authorization-policies.md)*

- Evaluation order: CUSTOM, then DENY, then ALLOW; DENY always wins
- No policies on a workload: everything allowed
- ALLOW policy with no `rules` (empty spec): allows nothing; ALLOW with an empty rule `- {}`: allows all
- `principals` and `namespaces` need mTLS; `requestPrincipals` needs JWT
- 1.31 adds `trustDomains` and `notTrustDomains` under `from.source`
- Ambient L7 policies attach to a waypoint with `targetRefs`

### Edge TLS

*Source: [domains/03-securing-workloads/securing-edge-traffic-tls.md](domains/03-securing-workloads/securing-edge-traffic-tls.md)*

- Gateway `tls.mode`: `SIMPLE`, `MUTUAL`, `PASSTHROUGH`, `ISTIO_MUTUAL`, `AUTO_PASSTHROUGH`
- `credentialName` refers to a secret in the **gateway's namespace**
- SIMPLE: `kubectl create secret tls`; MUTUAL: a secret that also carries `ca.crt`
- `httpsRedirect: true` on the port-80 server sends a 301
- Test with `curl --resolve host:port:ip --cacert ca.crt` (plus `--cert` and `--key` for MUTUAL)
- Gateway API uses `tls.mode: Terminate` with `certificateRefs`

</details>

---

## Domain 4 - Troubleshooting (20%)

<details>
<summary><strong>Key Concepts Summary</strong></summary>

### Configuration

*Source: [domains/04-troubleshooting/troubleshooting-configuration.md](domains/04-troubleshooting/troubleshooting-configuration.md)*

- First command: `istioctl analyze -A`
- `istioctl validate` checks schema; `analyze` checks cross-resource references
- IST0101 means a referenced resource (host, subset, gateway) does not exist
- IST0173: a DestinationRule subset selects no pods (label typo); IST0174: a DestinationRule host matches no service; IST0132: a VirtualService host is not in the Gateway; IST0102: namespace not injected; IST0118: port name lacks a protocol prefix
- Service port names need a protocol prefix (`http-`, `grpc-`, `tcp-`) or Istio treats the port as TCP
- STRICT PeerAuthentication plus a DestinationRule with `tls.mode: DISABLE` gives 503 `UC`; with no DestinationRule, auto mTLS works
- Do not combine `istio-injection=enabled` with `istio.io/rev`

### Control Plane

*Source: [domains/04-troubleshooting/troubleshooting-control-plane.md](domains/04-troubleshooting/troubleshooting-control-plane.md)*

- `istioctl proxy-status` lists connected proxies with their istiod and version (1.31 dropped the per-type `SYNCED`/`STALE` columns); `istioctl proxy-status <pod>.<ns>` diffs one proxy; add `--revision <rev>` during a canary
- Webhooks fail closed: if istiod is down, applying Istio resources and injecting pods can fail
- `istioctl proxy-config secret <pod>` shows certificate identity and expiry
- ControlZ: `istioctl dashboard controlz <istiod-pod>.istio-system`
- Check client/server versions with `istioctl version`

### Data Plane

*Source: [domains/04-troubleshooting/troubleshooting-data-plane.md](domains/04-troubleshooting/troubleshooting-data-plane.md)*

- Trace the pipeline: listener, route, cluster, endpoint (`istioctl proxy-config`)
- Access logs: `meshConfig.accessLogFile=/dev/stdout` or the Telemetry API
- Response flags: `NR` no route, `NC` no cluster (missing subset), `UC` upstream reset (mTLS mismatch), `UH` no healthy upstream, `UF` upstream connection failure, `UO` overflow (circuit breaker), `URX` retry limit exceeded, `DC` downstream disconnect
- Raise proxy log levels with `istioctl proxy-config log <pod> --level rbac:debug`
- Ambient: `istioctl ztunnel-config`, and L7 policy lives on the waypoint

</details>

---

## Essential Commands

<details>
<summary><strong>istioctl Commands</strong></summary>

### Install and Upgrade

```bash
# Check the cluster before installing or upgrading
istioctl x precheck

# Install a profile
istioctl install --set profile=demo -y

# Install with a customization file or inline setting
istioctl install -f operator.yaml -y
istioctl install --set meshConfig.accessLogFile=/dev/stdout -y

# Canary upgrade: install a new control plane revision
istioctl install --set revision=1-31-6 -y

# Point a stable tag at a revision
istioctl tag set prod-stable --revision 1-31-6
istioctl tag list

# Render manifests without applying
istioctl manifest generate --set profile=demo > manifests.yaml

# Remove a revision, or everything
istioctl uninstall --revision 1-30-10 -y
istioctl uninstall --purge -y
```

### Inspect and Debug

```bash
# Analyze configuration (all namespaces, or one)
istioctl analyze -A
istioctl analyze -n default

# Validate YAML files against the schema
istioctl validate -f virtualservice.yaml

# Sync status of every proxy
istioctl proxy-status

# Envoy configuration of one pod
istioctl proxy-config listeners <pod>
istioctl proxy-config routes <pod>
istioctl proxy-config clusters <pod> --fqdn <host>
istioctl proxy-config endpoints <pod>
istioctl proxy-config secret <pod>

# Summary of how Istio sees a pod (mTLS, policies, routes)
istioctl x describe pod <pod>

# Proxy log levels
istioctl proxy-config log <pod> --level rbac:debug

# Dashboards
istioctl dashboard envoy <pod>
istioctl dashboard controlz <istiod-pod>.istio-system

# Ambient
istioctl ztunnel-config workload
istioctl waypoint apply -n <ns> --enroll-namespace
```

</details>

<details>
<summary><strong>kubectl and Helm Commands</strong></summary>

### Namespace and Injection

```bash
# Sidecar injection
kubectl label namespace default istio-injection=enabled
kubectl label namespace default istio.io/rev=1-31-6

# Ambient enrollment
kubectl label namespace default istio.io/dataplane-mode=ambient

# Restart workloads so new sidecars are injected or revisions picked up
kubectl rollout restart deployment -n default
```

### Istio Resources

```bash
# List Istio traffic and security resources
kubectl get gw,virtualservice,destinationrule,serviceentry -A

# Two kinds are called Gateway: gw = Istio (networking.istio.io), gtw = Gateway API.
# With both CRD sets installed, a bare "kubectl get gateway" returns the Gateway API one.
kubectl get gtw,httproute -A
kubectl get peerauthentication,requestauthentication,authorizationpolicy -A

# Generate YAML quickly
kubectl create secret tls my-cert -n istio-system --cert=server.crt --key=server.key
kubectl run test --image=curlimages/curl --dry-run=client -o yaml -- sleep 3600
```

### Helm Install Order

Helm is not on the exam hosts; know this order for understanding, and use `istioctl install` on the exam.

```bash
helm repo add istio https://blob.istio.io/istio-release/charts
helm repo update

kubectl create namespace istio-system
helm install istio-base istio/base -n istio-system --wait
helm install istiod istio/istiod -n istio-system --wait
helm install istio-ingress istio/gateway -n istio-ingress --create-namespace --wait
```

</details>

---

## Quick Reference Tables

<details>
<summary><strong>Resource and API Reference</strong></summary>

| Resource | API group / version | Purpose |
| --- | --- | --- |
| `Gateway` | `networking.istio.io/v1` | Opens ports and TLS on an ingress/egress gateway pod |
| `VirtualService` | `networking.istio.io/v1` | Routing, timeouts, retries, faults, mirroring |
| `DestinationRule` | `networking.istio.io/v1` | Subsets, load balancing, connection pool, outlier detection, client TLS |
| `ServiceEntry` | `networking.istio.io/v1` | Add external or VM services to the registry |
| `Sidecar` | `networking.istio.io/v1` | Limit what a proxy imports or intercepts |
| `PeerAuthentication` | `security.istio.io/v1` | Server-side mTLS mode |
| `RequestAuthentication` | `security.istio.io/v1` | JWT validation rules |
| `AuthorizationPolicy` | `security.istio.io/v1` | Allow, deny, audit or custom access control |
| `Telemetry` | `telemetry.istio.io/v1` | Access logs, metrics, tracing |
| `Gateway` / `HTTPRoute` | `gateway.networking.k8s.io/v1` | Kubernetes Gateway API ingress and routing |

</details>

<details>
<summary><strong>Where Does This Setting Live?</strong></summary>

| I need to... | Resource | Field |
| --- | --- | --- |
| Set a timeout | VirtualService | `http[].timeout` |
| Retry failed requests | VirtualService | `http[].retries` |
| Split traffic by weight | VirtualService | `http[].route[].weight` |
| Define versions (subsets) | DestinationRule | `subsets[].labels` |
| Circuit break | DestinationRule | `trafficPolicy.connectionPool`, `outlierDetection` |
| Terminate TLS at the edge | Gateway | `servers[].tls` |
| Enforce mTLS | PeerAuthentication | `mtls.mode: STRICT` |
| Validate a JWT | RequestAuthentication | `jwtRules` |
| Require a JWT or restrict callers | AuthorizationPolicy | `rules[].from` / `when` |
| Block unknown external hosts | MeshConfig | `outboundTrafficPolicy.mode: REGISTRY_ONLY` |
| Enable access logs | MeshConfig or Telemetry | `accessLogFile` / `accessLogging` |

</details>

<details>
<summary><strong>Envoy Response Flags and Typical Causes</strong></summary>

| Flag | Meaning | Typical cause |
| --- | --- | --- |
| `NR` | No route configured | Wrong host or missing VirtualService match |
| `UH` | No healthy upstream | All endpoints ejected or not ready |
| `UF` | Upstream connection failure | Wrong port, service down |
| `UC` | Upstream connection termination | mTLS mismatch: STRICT server, client DestinationRule `tls.mode: DISABLE` |
| `NC` | No cluster found | VirtualService references a subset no DestinationRule defines |
| `UO` | Upstream overflow | Circuit breaker `connectionPool` limit hit |
| `URX` | Retry limit exceeded | Retries exhausted |
| `DC` | Downstream connection terminated | Client closed the connection |
| `RL` | Rate limited | Rate limit filter |

</details>

<details>
<summary><strong>Symptom to Likely Cause</strong></summary>

| Symptom | Likely cause | First command |
| --- | --- | --- |
| 404 from the gateway | VirtualService host or gateway binding is wrong | `istioctl analyze` |
| 503 with `UC` | mTLS conflict between PeerAuthentication and DestinationRule | `istioctl x describe pod` |
| 503 with `NC` | VirtualService references a missing subset | `istioctl analyze` |
| 503 with `UH` | No healthy endpoints, or an empty subset | `istioctl proxy-config endpoints` |
| 403 `RBAC: access denied` | AuthorizationPolicy denies the request | `istioctl proxy-config log --level rbac:debug` |
| 401 `Jwt verification fails` | Bad token, issuer or JWKS mismatch | Inspect `RequestAuthentication` |
| No sidecar in the pod | Namespace not labelled or pod not restarted | `kubectl get ns --show-labels` |
| Proxy missing from `proxy-status` | Proxy not connected to istiod (or on another revision) | `istioctl proxy-status --revision <rev>` |

</details>

---

## Common Patterns & Best Practices

<details>
<summary><strong>Traffic Management Patterns</strong></summary>

### Canary Release with Weights

**Use Case**: Send 10% of traffic to a new version.

**Implementation**:

```yaml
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
---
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
          weight: 90
        - destination:
            host: reviews
            subset: v2
          weight: 10
```

**Best Practices**:

- Apply the DestinationRule first, then the VirtualService
- Check that weights sum to 100
- Verify with `istioctl analyze` and repeated `curl` calls

### Circuit Breaker

**Use Case**: Protect a service from overload and eject failing endpoints.

**Implementation**:

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin
spec:
  host: httpbin
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 1
      http:
        http1MaxPendingRequests: 1
        maxRequestsPerConnection: 1
    outlierDetection:
      consecutive5xxErrors: 1
      interval: 1s
      baseEjectionTime: 3m
      maxEjectionPercent: 100
```

**Best Practices**:

- Use tight limits only for testing; production values are higher
- Confirm overflow with `UO` in logs or fortio results

</details>

<details>
<summary><strong>Security Patterns</strong></summary>

### Mesh-Wide Strict mTLS

**Use Case**: Reject all plaintext traffic in the mesh.

**Implementation**:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
```

### Require a JWT

**Use Case**: Validate tokens and reject requests that have none.

**Implementation**:

```yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: jwt-example
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  jwtRules:
    - issuer: "testing@secure.istio.io"
      jwksUri: "https://raw.githubusercontent.com/istio/istio/release-1.31/security/tools/jwt/samples/jwks.json"
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: require-jwt
  namespace: foo
spec:
  selector:
    matchLabels:
      app: httpbin
  action: ALLOW
  rules:
    - from:
        - source:
            requestPrincipals: ["*"]
```

**Best Practices**:

- `RequestAuthentication` alone never rejects a request that has no token
- Deny-by-default: start with an empty ALLOW policy and add rules

</details>

---

## Exam Tips

### General Test-Taking Strategy

- The exam is 2 hours, hands-on, 15-20 tasks; the passing score is 68%
- Each task names a host: `ssh <host>`, do the work, then `exit` back to `base` (no nested SSH)
- Tools on the hosts: `kubectl` (alias `k`), `istioctl`, `yq`, `curl`, `wget`, `man`. Helm is not listed
- Allowed docs: `istio.io/docs`, `istio.io/blog`, `kubernetes.io/docs` only. GitHub and `helm.sh` are not allowed
- Set `alias k=kubectl` and completion in the first minute
- Read the whole task, noting the namespace, resource names and cluster context
- Skip a task that stalls you after about 10 minutes; return to it later
- Copy YAML from the Istio docs and adapt it; do not write from memory
- Verify every task with a command before moving on

### Focus Areas by Domain

**Domain 1 (20%)**:

- Install with `istioctl` from memory; know the Helm order (base, istiod, gateway), but Helm is not on the exam hosts
- Canary upgrade with revisions and `istioctl tag set`
- Ambient enrollment label and waypoints

**Domain 2 (35%)**:

- Gateway plus VirtualService wiring, and the Gateway API equivalent
- Subsets, weighted routing, header matches
- ServiceEntry and `REGISTRY_ONLY`
- Timeouts, retries, circuit breaking, fault injection

**Domain 3 (25%)**:

- STRICT mTLS at mesh, namespace and workload scope
- `RequestAuthentication` plus the `AuthorizationPolicy` that requires it
- ALLOW and DENY precedence
- TLS and mutual TLS at the ingress gateway

**Domain 4 (20%)**:

- `istioctl analyze`, `proxy-status`, `proxy-config`, `x describe`
- Reading Envoy response flags
- Injection label problems

### Common Exam Traps

- A `VirtualService` that references a subset which no DestinationRule defines: traffic gets 503
- JWT: `RequestAuthentication` without an `AuthorizationPolicy` still lets token-less requests through
- Edge TLS secret created in the wrong namespace: it must be in the gateway's namespace
- Revision labels: `istio-injection=enabled` overrides `istio.io/rev`
- Weights that do not sum to 100
- Empty ALLOW policy (denies all) versus ALLOW with an empty rule (allows all)
- Port names without a protocol prefix are treated as TCP
- Forgetting to restart pods after changing an injection label

### Last-Minute Checklist

□ `istioctl install`, `x precheck`, `tag set`, `uninstall --revision`
□ Helm chart order: base, istiod, gateway
□ Gateway, VirtualService and DestinationRule skeletons
□ ServiceEntry and `outboundTrafficPolicy`
□ `PeerAuthentication`, `RequestAuthentication`, `AuthorizationPolicy` skeletons
□ `kubectl create secret tls` and the curl TLS flags
□ `istioctl analyze -A`, `proxy-status`, `proxy-config`, `x describe pod`

---

## Quick Wins for Exam Day

- Run `istioctl analyze -A` after every change
- Use `istioctl x describe pod` to see which policies apply to a workload
- Test traffic from a `sleep` or `curl` pod inside the mesh
- Check the official docs search for example YAML: [Istio 1.31 docs](https://istio.io/v1.31/docs/)
- Re-read the task before you move on, to confirm you used the exact names it asked for

---

## Speed Sheet

The exam gives about 6-8 minutes per task. These patterns save the most time.

**Set up in the first minute**:

```bash
alias k=kubectl
source <(kubectl completion bash); complete -o default -F __start_kubectl k
export do="--dry-run=client -o yaml"
```

**Generate, do not type**:

```bash
k create deployment web --image=nginx $do > web.yaml      # skeleton workload
k create secret tls gw-cert --cert=tls.crt --key=tls.key -n istio-system
k label namespace demo istio-injection=enabled --overwrite
yq -i '.spec.hosts[0] = "reviews"' vs.yaml                # edit YAML in place
```

**Find YAML in the docs fast**: open a *Tasks* page for copy-ready YAML, a *Reference* page for field names and allowed values, and *Ops* for common problems. Skip Concepts pages on the exam. Prefix every path with `https://istio.io/v1.31/docs/`.

| Exam task | Page |
| --- | --- |
| Ingress Gateway + VirtualService | [`tasks/traffic-management/ingress/ingress-control/`](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/ingress-control/) |
| TLS or mTLS at the gateway | [`tasks/traffic-management/ingress/secure-ingress/`](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/secure-ingress/) |
| Route by header or version | [`tasks/traffic-management/request-routing/`](https://istio.io/v1.31/docs/tasks/traffic-management/request-routing/) |
| Weighted split | [`tasks/traffic-management/traffic-shifting/`](https://istio.io/v1.31/docs/tasks/traffic-management/traffic-shifting/) |
| Fault injection | [`tasks/traffic-management/fault-injection/`](https://istio.io/v1.31/docs/tasks/traffic-management/fault-injection/) |
| Timeout and retry | [`tasks/traffic-management/request-timeouts/`](https://istio.io/v1.31/docs/tasks/traffic-management/request-timeouts/) |
| Circuit breaker | [`tasks/traffic-management/circuit-breaking/`](https://istio.io/v1.31/docs/tasks/traffic-management/circuit-breaking/) |
| Mirroring | [`tasks/traffic-management/mirroring/`](https://istio.io/v1.31/docs/tasks/traffic-management/mirroring/) |
| ServiceEntry, egress | [`tasks/traffic-management/egress/egress-control/`](https://istio.io/v1.31/docs/tasks/traffic-management/egress/egress-control/) |
| Egress gateway | [`tasks/traffic-management/egress/egress-gateway/`](https://istio.io/v1.31/docs/tasks/traffic-management/egress/egress-gateway/) |
| PeerAuthentication, mTLS | [`tasks/security/authentication/authn-policy/`](https://istio.io/v1.31/docs/tasks/security/authentication/authn-policy/) |
| JWT | [`tasks/security/authentication/jwt-route/`](https://istio.io/v1.31/docs/tasks/security/authentication/jwt-route/), [`tasks/security/authorization/authz-jwt/`](https://istio.io/v1.31/docs/tasks/security/authorization/authz-jwt/) |
| AuthorizationPolicy | [`tasks/security/authorization/authz-http/`](https://istio.io/v1.31/docs/tasks/security/authorization/authz-http/), [`tasks/security/authorization/authz-deny/`](https://istio.io/v1.31/docs/tasks/security/authorization/authz-deny/) |
| Canary upgrade | [`setup/upgrade/canary/`](https://istio.io/v1.31/docs/setup/upgrade/canary/) |
| Troubleshooting | [`ops/common-problems/network-issues/`](https://istio.io/v1.31/docs/ops/common-problems/network-issues/), [`ops/diagnostic-tools/istioctl-analyze/`](https://istio.io/v1.31/docs/ops/diagnostic-tools/istioctl-analyze/) |
| Field tables | [`reference/config/networking/virtual-service/`](https://istio.io/v1.31/docs/reference/config/networking/virtual-service/), [`reference/config/networking/destination-rule/`](https://istio.io/v1.31/docs/reference/config/networking/destination-rule/), [`reference/config/security/authorization-policy/`](https://istio.io/v1.31/docs/reference/config/security/authorization-policy/), [`reference/config/security/peer_authentication/`](https://istio.io/v1.31/docs/reference/config/security/peer_authentication/) |

**Docs workflow per task (about 60 seconds)**:

1. Write down the namespace, resource names, hosts, ports and subsets from the task text.
2. Open the matching page and copy the smallest block that works (copy button, or Ctrl+Shift+C in the exam terminal; paste with Ctrl+Shift+V).
3. Skip the sample-app deployment steps (Bookinfo, httpbin): the exam workloads already exist. Copy only the Istio resources.
4. Replace every sample name and namespace (`default`, `bookinfo`, `productpage`) with the ones in the task. This is the most common way to lose points.
5. Apply, then verify with `istioctl analyze -n <ns>` and a `curl` from a `sleep` pod.

**Docs habits**: keep one tab per domain open all exam; search with the resource name plus the verb (`VirtualService weighted`, `AuthorizationPolicy deny`, `PeerAuthentication port`); take the shape from the Tasks page and check unusual fields in the Reference page; use `k explain virtualservice.spec.http.retries` as an offline fallback.

**Verify in under 30 seconds**:

| Check | Command |
| --- | --- |
| Config is sane | `istioctl analyze -A` |
| What applies to this pod | `istioctl x describe pod <pod> -n <ns>` |
| Proxy has the config | `istioctl proxy-config routes <pod> -n <ns>` |
| Actual behaviour | `k exec deploy/sleep -- curl -s -o /dev/null -w "%{http_code}\n" http://svc:port/path` |
| Split ratio | `for i in $(seq 20); do k exec deploy/sleep -- curl -s http://svc/ ; done \| sort \| uniq -c` |

**Typical mistakes that cost points**: wrong namespace, forgetting to label the namespace before creating pods, a secret in the wrong namespace, weights not summing to 100, and running `curl` from inside the `istio-proxy` container (it bypasses the mesh).
