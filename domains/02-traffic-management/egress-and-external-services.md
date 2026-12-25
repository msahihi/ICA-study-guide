# Egress and External Services

By default, Istio-injected pods can reach any external host — the sidecar proxy forwards
unrecognized traffic with minimal inspection. For production use, you typically want to
register external services explicitly so you can apply routing rules, telemetry, and
security policies to outbound traffic.

This topic covers:

- **ServiceEntry** — register an external host in the mesh service registry.
- **WorkloadEntry / WorkloadGroup** — connect VM workloads to the mesh.
- **Egress gateways** — route outbound traffic through a dedicated egress proxy.
- **outboundTrafficPolicy** — control whether unregistered hosts are allowed or blocked.

All resources use API version `networking.istio.io/v1` in Istio 1.31.

## Key Topics

### outboundTrafficPolicy Modes

`meshConfig.outboundTrafficPolicy.mode` controls what happens to traffic destined for a
host that is NOT in Istio's service registry:

- `ALLOW_ANY` (default) — traffic passes through without inspection.
- `REGISTRY_ONLY` — the sidecar blocks any traffic to unregistered external hosts; returns
  `502` to the application.

Set globally during installation:

```bash
istioctl install --set profile=demo --set meshConfig.outboundTrafficPolicy.mode=REGISTRY_ONLY -y
```

Re-running `istioctl install` without `--set profile=...` applies the `default` profile and removes components that profile lacks (such as the demo egress gateway), so repeat the profile you installed with.

Or patch the `istio` ConfigMap after installation:

```bash
kubectl patch configmap istio -n istio-system \
  --type merge \
  -p '{"data":{"mesh":"outboundTrafficPolicy:\n  mode: REGISTRY_ONLY\n"}}'
```

> **Exam tip:** `REGISTRY_ONLY` is the secure default for production. If a service
> suddenly cannot reach an external host, check `outboundTrafficPolicy` and ensure a
> ServiceEntry exists for that host.

### ServiceEntry

A **ServiceEntry** adds an external service to Istio's internal service registry so that
sidecars can route to it and apply policies.

**Key fields:**

- `hosts` — the external DNS names (required)
- `addresses` — optional virtual IPs (for `STATIC` resolution)
- `ports` — port list (each with `number`, `protocol`, `name`)
- `location` — `MESH_EXTERNAL` (default for external services) or `MESH_INTERNAL`
- `resolution` — `DNS`, `STATIC`, `DNS_ROUND_ROBIN`, or `NONE`
- `endpoints` — static endpoint IP/port list (used with `STATIC` resolution)
- `workloadSelector` — select WorkloadEntry objects instead of `endpoints`

**Example — DNS-resolved external service:**

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: httpbin-ext
  namespace: default
spec:
  hosts:
    - httpbin.org
  ports:
    - number: 80
      name: http
      protocol: HTTP
    - number: 443
      name: https
      protocol: HTTPS
  location: MESH_EXTERNAL
  resolution: DNS
```

**Example — STATIC resolution (known IP address):**

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: redis-external
  namespace: default
spec:
  hosts:
    - redis.external.corp
  addresses:
    - 10.100.0.50/32
  ports:
    - number: 6379
      name: tcp-redis
      protocol: TCP
  location: MESH_EXTERNAL
  resolution: STATIC
  endpoints:
    - address: 10.100.0.50
```

**Resolution modes:**

- `DNS` — resolve the hostname at runtime; works for public hostnames
- `DNS_ROUND_ROBIN` — like DNS but round-robins across all resolved IPs
- `STATIC` — use the `endpoints` list directly; no DNS lookup
- `NONE` — Envoy forwards directly to the original destination without resolution

**Location values:**

- `MESH_EXTERNAL` — service is outside the mesh; mTLS policy does not apply
- `MESH_INTERNAL` — service is inside the mesh boundary (e.g., a legacy VM with a
  registered WorkloadEntry)

### Routing to a ServiceEntry with VirtualService

Once registered, you can apply VirtualService routing rules to an external service:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin-ext
  namespace: default
spec:
  hosts:
    - httpbin.org
  http:
    - timeout: 10s
      route:
        - destination:
            host: httpbin.org
```

### WorkloadEntry and WorkloadGroup (VM Connectivity)

A **WorkloadEntry** represents a single non-Kubernetes workload (e.g., a VM) in the mesh.
It is equivalent to a Kubernetes `Endpoints` entry but for external workloads.

```yaml
apiVersion: networking.istio.io/v1
kind: WorkloadEntry
metadata:
  name: db-vm
  namespace: default
spec:
  address: 192.168.1.100
  ports:
    mysql: 3306
  labels:
    app: mysql
    version: "8.0"
  serviceAccount: mysql-sa
```

A **WorkloadGroup** is a template for WorkloadEntry objects — used when multiple VMs share
the same configuration. The Istio VM agent uses WorkloadGroup to self-register.

```yaml
apiVersion: networking.istio.io/v1
kind: WorkloadGroup
metadata:
  name: mysql-vms
  namespace: default
spec:
  metadata:
    labels:
      app: mysql
  template:
    ports:
      mysql: 3306
    serviceAccount: mysql-sa
```

After creating a WorkloadGroup, run `istioctl x workload entry configure` on the VM to
generate the registration configuration.

To expose a WorkloadEntry to in-mesh services, pair it with a ServiceEntry using
`workloadSelector`:

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: mysql-external
  namespace: default
spec:
  hosts:
    - mysql.internal
  ports:
    - number: 3306
      name: tcp-mysql
      protocol: TCP
  location: MESH_INTERNAL
  resolution: STATIC
  workloadSelector:
    labels:
      app: mysql
```

### Egress Gateway

An **egress gateway** routes outbound traffic from the mesh through a dedicated proxy pod
(`istio-egressgateway`) before it leaves the cluster. This provides:

- A single auditable exit point for external traffic.
- The ability to apply TLS origination and policies at the gateway level.

**Step 1 — Ensure the egress gateway is deployed:**

```bash
kubectl get deploy istio-egressgateway -n istio-system
```

If not present, install Istio with the egress gateway profile or add it:

```bash
istioctl install --set components.egressGateways[0].enabled=true \
  --set components.egressGateways[0].name=istio-egressgateway -y
```

**Step 2 — Register the external service:**

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: httpbin-ext
  namespace: istio-system
spec:
  hosts:
    - httpbin.org
  ports:
    - number: 80
      name: http
      protocol: HTTP
  location: MESH_EXTERNAL
  resolution: DNS
```

**Step 3 — Gateway resource for the egress gateway:**

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: istio-egressgateway
  namespace: istio-system
spec:
  selector:
    istio: egressgateway
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - httpbin.org
```

**Step 4 — VirtualService that routes sidecar traffic through the egress gateway:**

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: direct-httpbin-through-egress
  namespace: istio-system
spec:
  hosts:
    - httpbin.org
  gateways:
    - istio-system/istio-egressgateway
    - mesh
  http:
    - match:
        - gateways:
            - mesh             # from sidecar: forward to the egress gateway
          port: 80
      route:
        - destination:
            host: istio-egressgateway.istio-system.svc.cluster.local
            port:
              number: 80
    - match:
        - gateways:
            - istio-system/istio-egressgateway  # from gateway: forward to external
          port: 80
      route:
        - destination:
            host: httpbin.org
            port:
              number: 80
```

**Verification:**

```bash
# From a pod in the mesh
kubectl exec deploy/sleep -- curl -s http://httpbin.org/headers | grep -i host

# Check the egress gateway access log
kubectl logs deploy/istio-egressgateway -n istio-system | tail -20
```

## Minimal Example

Allow `httpbin.org` on ports 80 and 443 when outbound policy is `REGISTRY_ONLY`:

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: httpbin-ext
  namespace: default
spec:
  hosts:
    - httpbin.org
  ports:
    - number: 80
      name: http
      protocol: HTTP
    - number: 443
      name: https
      protocol: HTTPS
  location: MESH_EXTERNAL
  resolution: DNS
```

```bash
kubectl get serviceentry httpbin-ext -n default
kubectl exec deploy/sleep -- curl -s -o /dev/null -w "%{http_code}\n" http://httpbin.org/status/200
# 200
```

See [Lab 10 — Egress and External Services](../../labs/02-traffic-management/lab-10-egress-external-services.md)
for the full walkthrough including egress gateway routing.

## Key Points to Remember

- `ALLOW_ANY` (default) is permissive; `REGISTRY_ONLY` requires a ServiceEntry for every
  external host.
- ServiceEntry `resolution: DNS` is the most common choice for public services.
- `MESH_INTERNAL` location is for VM workloads that should participate in the mesh's mTLS
  and policy enforcement.
- An egress gateway adds a single auditable choke point; it requires a Gateway resource,
  a VirtualService, and a ServiceEntry all working together.
- WorkloadEntry/WorkloadGroup pair with ServiceEntry (`workloadSelector`) to expose VMs as
  mesh services.

## Exam Focus

- **Curriculum:** Traffic Management — configure `outboundTrafficPolicy`; create `ServiceEntry` resources to register external hosts; route egress traffic through an egress gateway.
- **Typical task:** The mesh outbound policy is `REGISTRY_ONLY`. The `sleep` pod in namespace `ext-test` cannot reach `api.example.com:443`. Create a ServiceEntry named `example-ext` in namespace `ext-test` that restores access.
- **Fastest approach:**
  1. `kubectl apply` a ServiceEntry: set `hosts`, `ports`, `location: MESH_EXTERNAL`, `resolution: DNS`.
  2. Verify: `kubectl exec deploy/sleep -n ext-test -- curl -s -o /dev/null -w "%{http_code}" https://api.example.com/`.
  3. If an egress gateway is required: apply ServiceEntry → Gateway (selector `istio: egressgateway`) → VirtualService with two `http` match sections — one for `mesh` gateways routing to `istio-egressgateway.istio-system.svc.cluster.local`, one for the named gateway routing to the external host.
- **Find it in the docs:** [Accessing External Services](https://istio.io/v1.31/docs/tasks/traffic-management/egress/egress-control/) (search: "ServiceEntry external service").
- **Common traps:**
  - Using `MESH_INTERNAL` for a truly external host — mTLS policy then applies and causes 503 `UC` under STRICT PeerAuthentication.
  - Registering only port 80 when the application also uses port 443 — `REGISTRY_ONLY` blocks the unregistered port separately.
  - Egress gateway VirtualService missing the `mesh` match block — sidecar traffic bypasses the gateway and goes directly to the external host.
  - `resolution: NONE` skips cluster creation; Envoy forwards to the original destination IP without applying policies or telemetry.
  - Applying a DestinationRule `tls.mode: DISABLE` on a `MESH_EXTERNAL` host with STRICT mTLS returns 503 `UC`.

## Study Resources

- [Istio 1.31 — Accessing External Services](https://istio.io/v1.31/docs/tasks/traffic-management/egress/egress-control/)
- [Istio 1.31 — Egress Gateways](https://istio.io/v1.31/docs/tasks/traffic-management/egress/egress-gateway/)
- [ServiceEntry API reference](https://istio.io/v1.31/docs/reference/config/networking/service-entry/)
- [WorkloadEntry API reference](https://istio.io/v1.31/docs/reference/config/networking/workload-entry/)

## Hands-On Practice

- [Lab 10 — Egress and External Services](../../labs/02-traffic-management/lab-10-egress-external-services.md)
