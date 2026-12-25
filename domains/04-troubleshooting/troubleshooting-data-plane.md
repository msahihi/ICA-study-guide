# Troubleshooting the Data Plane

## Overview

The data plane consists of the Envoy sidecar proxies (in sidecar mode) or ztunnel and waypoint proxies (in ambient mode). When traffic does not reach its destination despite correct Istio configuration, the problem is usually in how Envoy has resolved that configuration into listeners, routes, clusters, and endpoints. This topic covers the full data-plane troubleshooting toolkit: `istioctl proxy-config`, access logs, Envoy response flags, log levels, and ambient-specific tools.

---

## Key Topics

### Following a Request Through the Proxy Pipeline

Envoy processes each outbound request through four stages: **Listener → Route → Cluster → Endpoint**. The `istioctl proxy-config` subcommands expose each stage.

```bash
# 1. What listeners is the source proxy exposing?
istioctl proxy-config listener <pod-name> -n <namespace>

# 2. What routes are configured for a listener?
istioctl proxy-config route <pod-name> -n <namespace> --name <route-name>

# 3. What clusters does the route resolve to?
istioctl proxy-config cluster <pod-name> -n <namespace> \
  --fqdn reviews.bookinfo.svc.cluster.local

# 4. What endpoints back those clusters?
istioctl proxy-config endpoint <pod-name> -n <namespace> \
  --cluster "outbound|9080||reviews.bookinfo.svc.cluster.local"
```

**Useful output formats:**

```bash
# Default human-readable table
istioctl proxy-config listener <pod-name>

# JSON for scripting or deeper inspection
istioctl proxy-config cluster <pod-name> -n <namespace> -o json

# Filter by port
istioctl proxy-config listener <pod-name> --port 9080

# Filter by address and port
istioctl proxy-config listener <pod-name> -o json --address 0.0.0.0 --port 9080
```

**Bootstrap config** (rarely needed but useful when debugging startup or certificate issues):

```bash
istioctl proxy-config bootstrap <pod-name> -n istio-system
```

---

### istioctl proxy-status

As described in the control-plane topic, `proxy-status` also gives per-proxy detail:

```bash
# Show sync state for all proxies
istioctl proxy-status

# Show config diff for one proxy
istioctl proxy-status <pod-name>.<namespace>
```

A config diff shows what istiod would push versus what the proxy has loaded — useful when a resource update appears to have no effect.

---

### istioctl x describe

`istioctl x describe pod` (alias `istioctl experimental describe pod`) gives a human-readable summary of all Istio configuration that applies to a pod.

```bash
istioctl x describe pod <pod-name>.<namespace>
```

The output includes:

- The Kubernetes service(s) that select the pod and their protocol.
- VirtualService routes that apply, with weights and match conditions.
- DestinationRule subsets and traffic policy (including TLS mode).
- PeerAuthentication mode (PERMISSIVE, STRICT, etc.).
- mTLS conflict warnings.
- AuthorizationPolicy summary.

---

### Access Logs

Access logs record every request handled by a proxy, including the response code and Envoy response flags. They are written to the `istio-proxy` container's stdout.

**Enable access logging** (Telemetry API, namespace-scoped):

```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: access-log
  namespace: bookinfo
spec:
  accessLogging:
    - providers:
        - name: envoy
```

**Enable globally** via meshConfig:

```bash
istioctl install --set meshConfig.accessLogFile=/dev/stdout
```

**Read the logs:**

```bash
kubectl logs <pod-name> -n <namespace> -c istio-proxy | tail -20
```

**Example access log line:**

```text
[2024-01-15T10:00:00.000Z] "GET /reviews/1 HTTP/1.1" 200 - via_upstream - "-" 0 379 4 3 "-" "curl/7.81.0" "req-id" "reviews:9080" "10.244.0.5:9080" outbound|9080||reviews.bookinfo.svc.cluster.local 10.244.0.4:52000 10.96.0.3:9080 10.244.0.4:0 - default
```

Fields in order: timestamp, method/path/protocol, response code, **response flags**, response code details, bytes in/out, duration, upstream service time, headers, upstream host, upstream cluster, local/remote addresses, route name.

---

### Envoy Response Flags

The response flags field in an access log entry explains *why* Envoy returned the status code it did.

| Flag | Meaning | Common Cause |
| --- | --- | --- |
| `-` | No flags (success) | Normal |
| `UF` | Upstream connection Failure | Upstream not reachable (wrong port, pod down, connection refused) |
| `UH` | No healthy Upstream Hosts | All endpoints are unhealthy or removed |
| `NR` | No Route configured | No route matches the request, e.g. a gateway host with no bound VirtualService (404) |
| `NC` | No Cluster found | A VirtualService references a subset that no DestinationRule defines (503 `cluster_not_found`) |
| `URX` | Upstream Request max-Retries eXceeded | Retry budget exhausted |
| `DC` | Downstream Connection terminated | Client closed the connection early |
| `UO` | Upstream Overflow (circuit break) | DestinationRule `connectionPool` limits exceeded |
| `UC` | Upstream Connection termination | Upstream reset the connection, e.g. a STRICT mTLS server receiving plaintext from a client whose DestinationRule has `tls.mode: DISABLE` |
| `RL` | Rate Limited | Envoy-level rate limit triggered |

**Quick 503 decision table:**

| Response flag | Most likely cause |
| --- | --- |
| `UC` | mTLS mismatch — check PeerAuthentication vs DestinationRule `tls.mode` |
| `NC` | Missing subset — check DestinationRule `subsets` against the VirtualService |
| `UF` | Upstream unreachable — check the Service port and pod health |
| `UH` | All endpoints unhealthy — check pod readiness and DestinationRule subsets |
| `NR` | No matching route — check VirtualService host and gateway binding |
| `URX` | Retry storm — check retry policy in VirtualService |
| `UO` | Circuit breaker — tune DestinationRule `connectionPool` or `outlierDetection` |

---

### Changing Proxy Log Levels

Raising the log level for specific Envoy components helps trace request path problems.

**View current log levels for a pod:**

```bash
istioctl proxy-config log <pod-name>.<namespace>
```

**Set a specific logger to debug:**

```bash
# Debug HTTP processing on the reviews pod
istioctl proxy-config log deploy/reviews -n bookinfo --level http:debug

# Debug RBAC enforcement
istioctl proxy-config log deploy/reviews -n bookinfo --level rbac:debug

# Set multiple loggers
istioctl proxy-config log deploy/reviews -n bookinfo --level http:debug,router:debug

# Reset all loggers to default (warning)
istioctl proxy-config log deploy/reviews -n bookinfo -r
```

**Available log levels (least to most verbose):** off, critical, error, warning, info, debug, trace.

**Change istiod log levels (admin log):**

```bash
# Set the authorization scope to debug in istiod
istioctl admin log --level authorization:debug -n istio-system
```

Then watch istiod logs for the debug output:

```bash
kubectl -n istio-system logs -l app=istiod -f | grep authorization
```

---

### Envoy Admin Interface

The Envoy admin port (15000) exposes config dumps, stats, and runtime control.

```bash
# Open Envoy admin UI in a browser
istioctl dashboard envoy <pod-name>.<namespace>

# Alternatively, port-forward manually
kubectl -n <namespace> port-forward <pod-name> 15000:15000
# Then: curl http://localhost:15000/
```

**Useful admin endpoints:**

| Endpoint | Purpose |
| --- | --- |
| `/config_dump` | Full Envoy configuration (listeners, routes, clusters, endpoints) |
| `/stats/prometheus` | All metrics in Prometheus format |
| `/clusters` | Current endpoint health per cluster |
| `/server_info` | Envoy version and state |
| `/logging` | View or change log levels |
| `/ready` | Health check (returns 200 when ready) |

---

### 503 / 404 / 403 Decision Table

Use this table when you know the status code but not the cause:

| Code | Flag | First command to run | Likely cause |
| --- | --- | --- | --- |
| 503 | UF | `istioctl x describe pod <dest>` | mTLS mode mismatch |
| 503 | UH | `istioctl pc endpoint <src>` | No healthy endpoints; check pod readiness |
| 503 | NR | `istioctl pc route <src>` | Missing route; check VirtualService host/subset |
| 503 | UO | `kubectl get dr <name> -o yaml` | Circuit breaker overflow |
| 404 | - | `istioctl pc route <gateway-pod>` | Gateway VirtualService routing type mismatch (HTTP vs TLS) |
| 403 | - | `kubectl logs <pod> -c istio-proxy` | RBAC deny; check AuthorizationPolicy |

---

### Ambient Mode Troubleshooting

In ambient mode there is no sidecar. Traffic is handled by **ztunnel** (node-level L4 proxy) and optionally a **waypoint** (namespace-level L7 proxy). The standard `istioctl proxy-config` commands do not apply to ztunnel.

**Check which workloads ztunnel is tracking:**

```bash
# List workloads visible to ztunnel (shows waypoint assignment, protocol)
istioctl ztunnel-config workload

# Show ztunnel certificate state
istioctl ztunnel-config certificates "$ZTUNNEL_POD".istio-system

# Full ztunnel config dump
istioctl ztunnel-config all -o json
```

**ztunnel logs:**

```bash
# Confirm traffic is flowing over HBONE tunnel
kubectl -n istio-system logs -l app=ztunnel | grep -E "inbound|outbound"
```

If HBONE log lines are absent, traffic redirection (via iptables or eBPF) may not be working.

**Waypoint status:**

```bash
# List waypoints and their status
istioctl waypoint list -n <namespace>

# Check the waypoint configuration
istioctl waypoint status -n <namespace>
```

Traffic policy (L7 routing via VirtualService) is applied on the **waypoint**, not on ztunnel. If L7 policies have no effect in ambient mode, verify that a waypoint is deployed and that the namespace is annotated to use it.

---

## Minimal Example

Trace a 503 `UC` from `sleep` to `reviews` in `bookinfo`:

```bash
# 1. Read the access log on the client sidecar
kubectl logs deploy/sleep -c istio-proxy -n bookinfo | tail -5
# 503 UC upstream_reset_before_response_started...

# 2. Identify which policies apply to the destination
istioctl x describe pod <reviews-pod>.bookinfo

# 3. Fix: align DestinationRule tls.mode with the STRICT PeerAuthentication
kubectl patch destinationrule reviews -n bookinfo \
  --type merge -p '{"spec":{"trafficPolicy":{"tls":{"mode":"ISTIO_MUTUAL"}}}}'
```

See [Lab 19 — Troubleshooting the Data Plane](../../labs/04-troubleshooting/lab-19-troubleshooting-data-plane.md) for a full walkthrough.

---

## Key Points to Remember

- Follow the pipeline: `listener → route → cluster → endpoint` with `istioctl proxy-config` subcommands.
- `NR` = no route; `NC` = no cluster (missing subset); `UC` = upstream reset (typical mTLS mismatch); `UF` = could not connect; `UH` = no healthy endpoints.
- Enable access logs via the Telemetry API or `meshConfig.accessLogFile=/dev/stdout`.
- Use `istioctl proxy-config log --level rbac:debug` to diagnose 403 RBAC denials.
- Use `istioctl admin log --level authorization:debug` to trace istiod-side policy processing.
- In ambient mode, use `istioctl ztunnel-config` instead of `proxy-config`; L7 policy lives on the waypoint.
- `istioctl dashboard envoy` opens the Envoy admin UI for detailed config and stats.

---

## Exam Focus

- **Curriculum:** Troubleshooting (20%) — trace the Envoy request pipeline with `istioctl proxy-config`; interpret access log response flags (`NC`, `UC`, `UH`, `UF`, `NR`, `UO`); raise proxy log levels to diagnose 403 and 503 errors.
- **Typical task:** "Customers report `503 UC` from `sleep` to `ratings` in `bookinfo`. Find the cause and fix it without changing the PeerAuthentication."
- **Fastest approach — decision flow:**
  1. `kubectl logs <pod> -n <ns> -c istio-proxy | tail -20` — read the response flag (NC, UC, UH, UF …)
  2. `istioctl x describe pod <dest-pod>.<ns>` — summarise PeerAuthentication, DestinationRule TLS mode, and AuthorizationPolicy
  3. `istioctl proxy-config cluster/endpoint <src-pod>.<ns>` — confirm the proxy sees the expected cluster and healthy endpoints
  4. Apply the fix; re-read the access log to confirm the flag is gone and the status is 200
- **Find it in the docs:** [Debugging Envoy and Istiod](https://istio.io/v1.31/docs/ops/diagnostic-tools/proxy-cmd/) (search: "proxy-config response flags")
- **Common traps:**
  - Confusing `UC` (server reset the connection — mTLS mismatch) with `UF` (could not connect — wrong port or pod down).
  - Confusing `NC` (no cluster — missing subset in DestinationRule) with `UH` (cluster exists but zero healthy endpoints — subset label mismatch).
  - Enabling access logs globally at install time is permanent; using the Telemetry API scopes logging to a namespace and is safer.
  - `istioctl proxy-config log` changes log levels **in memory only** — they reset on pod restart; always reset with `-r` after debugging.
  - In ambient mode `istioctl proxy-config` does not apply to ztunnel; use `istioctl ztunnel-config workload` instead.

---

## Study Resources

- [Istio 1.31 — Debugging Envoy and Istiod](https://istio.io/v1.31/docs/ops/diagnostic-tools/proxy-cmd/)
- [Istio 1.31 — istioctl describe](https://istio.io/v1.31/docs/ops/diagnostic-tools/istioctl-describe/)
- [Istio 1.31 — Traffic Management Problems](https://istio.io/v1.31/docs/ops/common-problems/network-issues/)
- [Istio 1.31 — Ambient ztunnel Troubleshooting](https://istio.io/v1.31/docs/ambient/usage/troubleshoot-ztunnel/)
- [Istio 1.31 — Access Log](https://istio.io/v1.31/docs/tasks/observability/logs/access-log/)

## Hands-On Practice

- [Lab 19 — Troubleshooting the Data Plane](../../labs/04-troubleshooting/lab-19-troubleshooting-data-plane.md)
- [Lab 20 — Broken Mesh Challenge](../../labs/04-troubleshooting/lab-20-broken-mesh-challenge.md)
