# Lab 06 — Ingress Gateway

## Objectives

By the end of this lab you will be able to:

1. Deploy the bookinfo sample application in an Istio-injected namespace.
2. Expose bookinfo externally using the classic Istio Gateway + VirtualService.
3. Send HTTP requests through the ingress gateway and verify the response.
4. Configure an HTTP-to-HTTPS redirect at the gateway level.
5. Expose the same application using the Kubernetes Gateway API (Gateway + HTTPRoute).

## Prerequisites

- Istio 1.31.x installed on the `ica` cluster (see [../../README.md](../../README.md)).
- Kubernetes 1.36.
- `istioctl`, `kubectl`, and `curl` available in your shell.
- The `ica` kind cluster has `extraPortMappings` for host ports 8080 (→ NodePort 30080)
  and 8443 (→ NodePort 30443).

## Estimated Time

25 minutes

---

## Part 1 — Deploy Bookinfo

### Exercise 1.1 — Label the namespace and deploy

**Task:** Create the `default` namespace injection label and deploy bookinfo.

**Commands:**

```bash
# Enable sidecar injection in the default namespace
kubectl label namespace default istio-injection=enabled --overwrite

# Deploy bookinfo from the Istio samples directory
kubectl apply -f istio-1.31.6/samples/bookinfo/platform/kube/bookinfo.yaml
```

**Expected Output:**

```text
service/details created
serviceaccount/bookinfo-details created
deployment.apps/details-v1 created
service/ratings created
...
```

**Commands:**

```bash
# Wait for all pods to be ready
kubectl wait --for=condition=Ready pods --all -n default --timeout=120s

# Verify sidecars are injected (READY should be 2/2)
kubectl get pods -n default
```

**Expected Output:**

```text
NAME                              READY   STATUS    RESTARTS   AGE
details-v1-...                    2/2     Running   0          ...
productpage-v1-...                2/2     Running   0          ...
ratings-v1-...                    2/2     Running   0          ...
reviews-v1-...                    2/2     Running   0          ...
reviews-v2-...                    2/2     Running   0          ...
reviews-v3-...                    2/2     Running   0          ...
```

**Questions:**

- Why is each pod showing `2/2` containers?
- What happens if you deploy a pod in a namespace without the `istio-injection=enabled` label?

---

## Part 2 — Classic Istio Ingress Gateway

### Exercise 2.1 — Create the Gateway resource

**Task:** Create a Gateway that listens on port 80 for `bookinfo.example.com`.

**Commands:**

```bash
kubectl apply -f - <<EOF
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
EOF
```

**Commands:**

```bash
# Confirm the Gateway is created (gw = Istio Gateway; a bare "gateway" means the
# Gateway API resource once its CRDs are installed in Part 4)
kubectl get gw -n istio-system
```

### Exercise 2.2 — Create the VirtualService

**Task:** Route traffic from the Gateway to the `productpage` service.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: bookinfo
  namespace: default
spec:
  hosts:
    - "bookinfo.example.com"
  gateways:
    - istio-system/bookinfo-gateway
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
EOF
```

### Exercise 2.3 — Send a request through the gateway

**Task:** Patch the ingress gateway service to use NodePort 30080 (the kind cluster maps
this to host port 8080), then send a request.

**Commands:**

```bash
# Patch the ingress gateway service to use NodePort 30080
# (kind extraPortMappings: containerPort 30080 → hostPort 8080)
kubectl patch svc istio-ingressgateway -n istio-system --type='json' \
  -p='[{"op":"replace","path":"/spec/ports/1/nodePort","value":30080}]'

# Send a request with the correct Host header
curl -s -o /dev/null -w "%{http_code}\n" \
  http://localhost:8080/productpage \
  -H "Host: bookinfo.example.com"
```

**Expected Output:**

```text
200
```

**Commands:**

```bash
# Verify via istioctl
istioctl analyze -n default

# Check listeners on the ingress gateway
istioctl proxy-config listeners deploy/istio-ingressgateway -n istio-system
```

**Questions:**

- What happens if you omit the `Host: bookinfo.example.com` header?
- What would you change to accept traffic for any hostname?

---

## Part 3 — HTTP-to-HTTPS Redirect

### Exercise 3.1 — Add httpsRedirect

**Task:** Update the Gateway so that port 80 redirects to HTTPS.

**Commands:**

```bash
kubectl apply -f - <<EOF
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
        credentialName: bookinfo-credential
EOF
```

**Commands:**

```bash
# Test: HTTP should return 301
curl -s -o /dev/null -w "%{http_code}\n" \
  http://localhost:8080/productpage \
  -H "Host: bookinfo.example.com"
```

**Expected Output:**

```text
301
```

> **Note:** Because we have no actual TLS certificate (the `bookinfo-credential` Secret
> does not exist), HTTPS requests will fail. The redirect itself works correctly.

**Commands:**

```bash
# Revert to plain HTTP for the remaining exercises
# Delete the redirect-configured gateway from istio-system first
kubectl delete gateway bookinfo-gateway -n istio-system --ignore-not-found
kubectl apply -f istio-1.31.6/samples/bookinfo/networking/bookinfo-gateway.yaml
```

---

## Part 4 — Kubernetes Gateway API

### Exercise 4.1 — Install Gateway API CRDs

**Task:** Ensure the Kubernetes Gateway API CRDs are installed.

**Commands:**

```bash
kubectl get crd gateways.gateway.networking.k8s.io 2>/dev/null \
  && echo "CRDs already installed" \
  || kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.0/standard-install.yaml
```

### Exercise 4.2 — Create a Kubernetes Gateway and HTTPRoute

**Task:** Expose bookinfo using a `gateway.networking.k8s.io/v1` Gateway and HTTPRoute.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: bookinfo-k8s-gateway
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
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: bookinfo-k8s
  namespace: default
spec:
  parentRefs:
    - name: bookinfo-k8s-gateway
  hostnames:
    - "bookinfo-k8s.example.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /productpage
      backendRefs:
        - name: productpage
          port: 9080
EOF
```

**Commands:**

```bash
# Check that Istio created a Deployment and Service for the new Gateway
kubectl get deploy,svc -l gateway.networking.k8s.io/gateway-name=bookinfo-k8s-gateway -n default

# Check the route status
kubectl get httproute bookinfo-k8s -n default -o yaml | grep -A5 "status:"
```

**Expected Output:**

```text
NAME                                         READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/bookinfo-k8s-gateway-istio   1/1     1            1           ...

NAME                                 TYPE           CLUSTER-IP   EXTERNAL-IP   PORT(S)                  AGE
service/bookinfo-k8s-gateway-istio   LoadBalancer   ...          <pending>     15021:...,80:...          ...
```

> **Note (kind):** `kubectl get gateways.gateway.networking.k8s.io` will show
> `PROGRAMMED: False` because the LoadBalancer service has no external IP on kind.
> The gateway is functional — the listener is configured and the HTTPRoute is Accepted.
> Confirm with `kubectl get gateways.gateway.networking.k8s.io -n default`.

**Questions:**

- What is the difference between `selector` in the classic Istio Gateway and
  `gatewayClassName` in the Kubernetes Gateway API?
- Which controller creates the backing Deployment for a Kubernetes Gateway API `Gateway`?

---

## Challenge Exercise

**Scenario:** A team runs the `httpbin` service in the `default` namespace on port 8000.
They need it accessible via the ingress gateway at the path `/httpbin/` with the prefix
stripped so that `httpbin` receives requests at `/`.

**Requirements:**

1. Deploy `httpbin` from `istio-1.31.6/samples/httpbin/httpbin.yaml`.
2. Create a Gateway (port 80, any host).
3. Create a VirtualService that matches `/httpbin/` prefix and rewrites the URI to `/`
   before forwarding to `httpbin:8000`.
4. Verify with `curl localhost:8080/httpbin/get -H "Host: *"` returns `200`.

**Hints:**

- Use `uri.prefix: /httpbin/` in the match condition.
- Use `rewrite.uri: /` to strip the prefix.
- Use `hosts: ["*"]` in both Gateway and VirtualService for simplicity.

---

## Cleanup

```bash
# Delete bookinfo resources
kubectl delete -f istio-1.31.6/samples/bookinfo/platform/kube/bookinfo.yaml
kubectl delete gateway bookinfo-gateway -n istio-system --ignore-not-found
kubectl delete gateway bookinfo-gateway -n default --ignore-not-found
kubectl delete virtualservice bookinfo -n default --ignore-not-found

# Delete Kubernetes Gateway API resources
kubectl delete gateway bookinfo-k8s-gateway -n default --ignore-not-found
kubectl delete httproute bookinfo-k8s -n default --ignore-not-found
```

---

## Summary

In this lab you:

- Deployed the bookinfo sample with sidecar injection.
- Exposed it using the classic Istio Gateway + VirtualService pattern.
- Configured HTTP-to-HTTPS redirect at the gateway level.
- Used the Kubernetes Gateway API (`Gateway` + `HTTPRoute`) as an alternative.

## Solutions

<details>
<summary>Challenge Solution</summary>

```bash
kubectl apply -f istio-1.31.6/samples/httpbin/httpbin.yaml
```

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
    - match:
        - uri:
            prefix: /httpbin/
      rewrite:
        uri: /
      route:
        - destination:
            host: httpbin
            port:
              number: 8000
```

```bash
# NodePort 30080 is already patched to host 8080 from Exercise 2.3
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/httpbin/get
```

Expected: `200`

</details>
