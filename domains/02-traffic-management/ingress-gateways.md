# Ingress Gateways

An ingress gateway is Istio's entry point for traffic arriving from outside the mesh.
Unlike a Kubernetes Ingress object, an Istio gateway is implemented by the same Envoy
proxy used as sidecars — giving you full Layer-7 control over protocols, TLS, and routing
before traffic reaches any service. You configure it with two resources: a **Gateway**
(which listens on a port and handles TLS) and a **VirtualService** (which routes matching
requests to upstream services).

Istio 1.31 supports two gateway models:

- **Istio Gateway API** (`networking.istio.io/v1`): the classic model with `Gateway` and
  `VirtualService` resources.
- **Kubernetes Gateway API** (`gateway.networking.k8s.io/v1`): a standards-track API with
  `Gateway` and `HTTPRoute` resources.

The ICA exam tests both models. The classic model is more common in existing clusters;
the Kubernetes Gateway API is growing and is fully supported by Istio 1.31.

## Key Topics

### Ingress Gateway Deployment

Istio ships a pre-built `istio-ingressgateway` Deployment in the `istio-system` namespace.
It is a standalone Envoy pod (no application sidecar) managed by Istiod.

```bash
# Verify the gateway pod is running
kubectl get pods -n istio-system -l app=istio-ingressgateway

# View the Service (type LoadBalancer; kind clusters show <pending> EXTERNAL-IP)
kubectl get svc istio-ingressgateway -n istio-system

# Get the NodePort for HTTP (port 80) on kind
kubectl get svc istio-ingressgateway -n istio-system \
  -o jsonpath='{.spec.ports[?(@.name=="http2")].nodePort}'
```

On a real cloud cluster `EXTERNAL_IP` is populated. On kind, patch the service to use
NodePort 30080 (the kind `extraPortMappings` map 30080 → host port 8080):

```bash
kubectl patch svc istio-ingressgateway -n istio-system --type='json' \
  -p='[{"op":"replace","path":"/spec/ports/1/nodePort","value":30080}]'
# Then: curl http://localhost:8080/...
```

Alternatively, use `kubectl port-forward`:

```bash
kubectl port-forward svc/istio-ingressgateway -n istio-system 8080:80 &
```

### Classic Istio Gateway Resource

The **Gateway** resource binds to one or more gateway workloads via `spec.selector` and
declares which ports/hosts/TLS modes to expose.

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: bookinfo-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway   # matches the label on the istio-ingressgateway pod
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - "bookinfo.example.com"
```

**Key fields:**

- `selector` — label selector for the gateway workload (must match `app: istio-ingressgateway` or a custom gateway pod label)
- `servers[].port.protocol` — `HTTP`, `HTTPS`, `GRPC`, `TCP`, `TLS`
- `servers[].hosts` — virtual hosts this server accepts; use `"*"` to accept any host
- `servers[].tls` — optional TLS configuration (see [Securing Edge Traffic](destination-rules-traffic-policies.md))

### Binding a VirtualService to a Gateway

A VirtualService routes traffic entering through a Gateway by listing the gateway name in
`spec.gateways`. Without this, the VirtualService applies only to in-mesh (sidecar-to-sidecar)
traffic.

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: bookinfo
  namespace: default
spec:
  hosts:
    - "bookinfo.example.com"
  gateways:
    - istio-system/bookinfo-gateway   # <namespace>/<gateway-name>
  http:
    - match:
        - uri:
            exact: /productpage
        - uri:
            prefix: /static
        - uri:
            exact: /login
        - uri:
            exact: /logout
        - uri:
            prefix: /api/v1/products
      route:
        - destination:
            host: productpage
            port:
              number: 9080
```

> **Exam tip:** The `gateways` field in a VirtualService uses the format
> `<namespace>/<name>`. When the VirtualService is in the same namespace as the Gateway,
> you may omit the namespace prefix, but being explicit avoids ambiguity under exam time
> pressure.

### Namespacing and Scope

By default, a Gateway in `istio-system` is visible to VirtualServices in any namespace.
A Gateway in another namespace is visible only to VirtualServices in that same namespace
unless `exportTo` is configured. For the exam, placing the Gateway in `istio-system` and
the VirtualService in the application namespace is the most common and safest pattern.

### HTTP-to-HTTPS Redirect at the Gateway

Add a second server on port 443 and set `httpsRedirect: true` on the HTTP server:

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: bookinfo-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - "bookinfo.example.com"
      tls:
        httpsRedirect: true
    - port:
        number: 443
        name: https
        protocol: HTTPS
      hosts:
        - "bookinfo.example.com"
      tls:
        mode: SIMPLE
        credentialName: bookinfo-credential   # references a Kubernetes Secret
```

**TLS modes for Gateway servers (`ServerTLSSettings.mode`):**

- `PASSTHROUGH` — forward TLS without termination (SNI routing)
- `SIMPLE` — terminate TLS; requires `credentialName` or `serverCertificate`/`privateKey`
- `MUTUAL` — terminate mTLS; requires a CA cert in addition to server cert
- `AUTO_PASSTHROUGH` — multi-cluster pass-through
- `ISTIO_MUTUAL` — Istio manages certs automatically for gateway→sidecar mTLS

### Kubernetes Gateway API

The Kubernetes Gateway API is a standard extension to Kubernetes for describing gateways.
Istio 1.31 supports `gateway.networking.k8s.io/v1` (GA). Install the CRDs first:

```bash
kubectl get crd gateways.gateway.networking.k8s.io 2>/dev/null || \
  kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.0/standard-install.yaml
```

**GatewayClass** — created by Istio automatically; selects the Istio controller:

```bash
kubectl get gatewayclass istio
```

**Gateway** (Kubernetes Gateway API):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: bookinfo-gateway
  namespace: default
spec:
  gatewayClassName: istio
  listeners:
    - name: http
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Same
```

Istio automatically creates a Deployment and Service for this Gateway in the same namespace.

**HTTPRoute** (replaces VirtualService for ingress):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: bookinfo
  namespace: default
spec:
  parentRefs:
    - name: bookinfo-gateway
  hostnames:
    - "bookinfo.example.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /productpage
      backendRefs:
        - name: productpage
          port: 9080
```

**Key differences from the classic API:**

- No `selector` in the Gateway spec — Istio picks the controller via `gatewayClassName: istio`
- Routes use `parentRefs` instead of `gateways` list in VirtualService
- `HTTPRoute` is namespace-scoped; `allowedRoutes` controls which namespaces can attach routes

### Verifying Ingress

```bash
# Check that the Gateway and VirtualService are accepted (classic API)
kubectl get gw,virtualservice -A

# Check route status (Kubernetes Gateway API)
kubectl get gtw,httproute -n default

# Check istioctl for config issues
istioctl analyze -n default

# Send a test request (replace HOST and PORT)
export INGRESS_HOST=localhost
export INGRESS_PORT=8080
curl -s -o /dev/null -w "%{http_code}" \
  http://$INGRESS_HOST:$INGRESS_PORT/productpage \
  -H "Host: bookinfo.example.com"
```

Expected output for a healthy setup: `200`

```bash
# Inspect the Envoy listener config on the ingress gateway
istioctl proxy-config listeners deploy/istio-ingressgateway -n istio-system

# Check routes (the ingressgateway pod listens on port 8080; service maps 80 → 8080)
istioctl proxy-config routes deploy/istio-ingressgateway -n istio-system --name http.8080
```

## Minimal Example

Expose the `httpbin` service in `default` on port 8080 via the ingress gateway,
accepting any hostname.

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: httpbin-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - "*"
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin
  namespace: default
spec:
  hosts:
    - "*"
  gateways:
    - istio-system/httpbin-gateway
  http:
    - route:
        - destination:
            host: httpbin
            port:
              number: 8080
```

See [Lab 06 — Ingress Gateway](../../labs/02-traffic-management/lab-06-ingress-gateway.md)
for a full guided walkthrough with TLS, path rewrites, and Kubernetes Gateway API examples.

## Key Points to Remember

- A `Gateway` and a `VirtualService` are always needed together for classic ingress.
- The `selector` in a Gateway must match labels on the ingress gateway pod, not a Service.
- TLS configuration lives in the `Gateway`, not the `VirtualService`.
- For the Kubernetes Gateway API: `gatewayClassName: istio` triggers Istio's controller to
  provision the actual gateway pod.
- Use `istioctl analyze` to catch misconfigured gateways instantly.
- `istioctl proxy-config` shows the resulting Envoy config — the definitive source of truth.

## Exam Focus

- **Curriculum:** Traffic Management — configure ingress gateways; expose mesh services to external clients using Gateway and VirtualService resources.
- **Typical task:** Create a Gateway named `demo-gw` in `istio-system` listening on port 80 for host `demo.example.com` and a VirtualService named `demo-vs` in namespace `demo-ns` routing to service `demo` on port 8080.
- **Fastest approach:**
  1. `kubectl apply -f - <<EOF` — combine Gateway and VirtualService in one manifest
  2. `kubectl get gw demo-gw -n istio-system` — confirm the Gateway was created
  3. `istioctl analyze -n demo-ns` — catch misconfigured hosts or missing selectors
  4. `curl -s -o /dev/null -w "%{http_code}" -H "Host: demo.example.com" http://localhost:8080/`
- **Find it in the docs:** [Ingress Gateways](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/ingress-control/) (search: "ingress gateway virtualservice")
- **Common traps:**
  - `selector` in a Gateway matches pod *labels* (use `istio: ingressgateway`), not Service names or Deployment names.
  - The VirtualService `gateways` field takes `<namespace>/<name>` format; dropping the namespace prefix can silently mismatch when the VS and Gateway are in different namespaces.
  - `hosts` in Gateway servers and in the VirtualService must be compatible; `"*"` in the VirtualService requires `"*"` (not a specific hostname) in the Gateway server.
  - `gw` is the `kubectl` shortname for `gateways.networking.istio.io`; `gtw` is the shortname for `gateways.gateway.networking.k8s.io` (Kubernetes Gateway API). They are different resources.
  - TLS settings (`mode`, `credentialName`) belong on the Gateway server, not the VirtualService.

## Study Resources

- [Istio 1.31 — Ingress Gateways task](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/ingress-control/)
- [Istio 1.31 — Kubernetes Gateway API task](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/gateway-api/)
- [Gateway API reference](https://istio.io/v1.31/docs/reference/config/networking/gateway/)
- [VirtualService API reference](https://istio.io/v1.31/docs/reference/config/networking/virtual-service/)

## Hands-On Practice

- [Lab 06 — Ingress Gateway](../../labs/02-traffic-management/lab-06-ingress-gateway.md)
