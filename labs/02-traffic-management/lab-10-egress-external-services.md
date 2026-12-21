# Lab 10 — Egress and External Services

## Objectives

By the end of this lab you will be able to:

1. Observe the default `ALLOW_ANY` outbound traffic policy.
2. Switch to `REGISTRY_ONLY` and confirm external traffic is blocked.
3. Create a ServiceEntry (DNS resolution) to allow a specific external host.
4. Create a ServiceEntry (STATIC resolution) for a known IP endpoint.
5. Apply a VirtualService to add a timeout to external service traffic.
6. Route egress traffic through the `istio-egressgateway`.

## Prerequisites

- Istio 1.31.x installed on the `ica` cluster (Kubernetes 1.36).
- The `sleep` sample pod deployed: `kubectl apply -f istio-1.31.6/samples/sleep/sleep.yaml`
- Istio installed with the egress gateway enabled (or install it now).
- `kubectl`, `istioctl`, and `curl` available.

## Estimated Time

30 minutes

---

## Part 1 — Default Outbound Policy

### Exercise 1.1 — Confirm ALLOW_ANY is the default

**Task:** Confirm that the `sleep` pod can reach external services before any changes.

**Commands:**

```bash
# Verify sleep pod is running with a sidecar
kubectl get pod -l app=sleep -n default

# Try reaching an external service (will work with ALLOW_ANY)
kubectl exec deploy/sleep -- curl -s -o /dev/null -w "%{http_code}\n" \
  http://httpbin.org/status/200
```

**Expected Output:** `200`

**Commands:**

```bash
# Check the current outbound policy from the mesh configmap
kubectl get configmap istio -n istio-system -o jsonpath='{.data.mesh}' | \
  grep -A2 outboundTrafficPolicy || echo "Using default (ALLOW_ANY)"
```

**Questions:**

- With `ALLOW_ANY`, does Istio apply any policies to external traffic?
- What metric would you check to see that traffic is passing through the sidecar?

---

## Part 2 — REGISTRY_ONLY Mode

### Exercise 2.1 — Switch to REGISTRY_ONLY

**Task:** Reconfigure Istio to block traffic to unregistered external hosts.

**Commands:**

```bash
istioctl install \
  --set meshConfig.outboundTrafficPolicy.mode=REGISTRY_ONLY \
  -y
```

**Commands:**

```bash
# Wait a few seconds for the change to propagate, then test
kubectl exec deploy/sleep -- curl -s -o /dev/null -w "%{http_code}\n" \
  http://httpbin.org/status/200
```

**Expected Output:** `502` (the sidecar blocks the request because `httpbin.org` is not
in the registry).

> **Note:** The exact status code may vary — Envoy returns `502` or connection reset
> when the outbound cluster has no registered endpoints.

**Questions:**

- Why does `REGISTRY_ONLY` return 502 rather than 403?
- How does `REGISTRY_ONLY` interact with services that are already in Kubernetes (i.e.,
  do in-cluster services still work)?

---

## Part 3 — DNS-Resolved ServiceEntry

### Exercise 3.1 — Allow httpbin.org with a ServiceEntry

**Task:** Create a ServiceEntry to allow egress traffic to `httpbin.org` on ports 80
and 443.

**Commands:**

```bash
kubectl apply -f - <<EOF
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
EOF
```

**Commands:**

```bash
# Verify the ServiceEntry is registered
kubectl get serviceentry httpbin-ext -n default

# Test external access again
kubectl exec deploy/sleep -- curl -s -o /dev/null -w "%{http_code}\n" \
  http://httpbin.org/status/200
```

**Expected Output:** `200`

**Commands:**

```bash
# Confirm the sidecar sees the external cluster
istioctl proxy-config cluster deploy/sleep | grep httpbin
```

**Questions:**

- What would change if you set `resolution: STATIC` without providing `endpoints`?
- Can you apply a DestinationRule to a ServiceEntry host?

---

## Part 4 — Static ServiceEntry

### Exercise 4.1 — Register an external service by IP

**Task:** Create a ServiceEntry for a fictitious internal service at `10.200.0.10:8080`
using STATIC resolution.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: legacy-api
  namespace: default
spec:
  hosts:
    - legacy-api.internal
  addresses:
    - 10.200.0.10/32
  ports:
    - number: 8080
      name: http
      protocol: HTTP
  location: MESH_EXTERNAL
  resolution: STATIC
  endpoints:
    - address: 10.200.0.10
      ports:
        http: 8080
EOF
```

**Commands:**

```bash
# Verify the endpoint appears in the sidecar's cluster list
istioctl proxy-config endpoint deploy/sleep \
  --cluster "outbound|8080||legacy-api.internal"
```

**Expected Output:**

```text
ENDPOINT          STATUS      OUTLIER CHECK   CLUSTER
10.200.0.10:8080  HEALTHY     OK              outbound|8080||legacy-api.internal
```

---

## Part 5 — VirtualService for External Service Timeout

### Exercise 5.1 — Add a timeout to external traffic

**Task:** Apply a 3-second timeout to all requests going to `httpbin.org`.

**Commands:**

```bash
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin-ext
  namespace: default
spec:
  hosts:
    - httpbin.org
  http:
    - timeout: 3s
      route:
        - destination:
            host: httpbin.org
            port:
              number: 80
EOF
```

**Commands:**

```bash
# Test: httpbin /delay/1 should complete in ~1s
kubectl exec deploy/sleep -- \
  curl -s -w "\nTime: %{time_total}s, Code: %{http_code}\n" -o /dev/null \
  http://httpbin.org/delay/1

# Test: httpbin /delay/5 should time out (5s > 3s timeout)
kubectl exec deploy/sleep -- \
  curl -s -w "\nTime: %{time_total}s, Code: %{http_code}\n" -o /dev/null \
  http://httpbin.org/delay/5
```

**Expected Output:**

```text
Time: 1.XXXs, Code: 200
Time: 3.XXXs, Code: 504
```

---

## Part 6 — Egress Gateway

### Exercise 6.1 — Verify the egress gateway is deployed

**Commands:**

```bash
kubectl get deploy istio-egressgateway -n istio-system
kubectl get svc istio-egressgateway -n istio-system
```

If not deployed, add it:

```bash
istioctl install \
  --set components.egressGateways[0].enabled=true \
  --set components.egressGateways[0].name=istio-egressgateway \
  --set meshConfig.outboundTrafficPolicy.mode=REGISTRY_ONLY \
  -y
```

### Exercise 6.2 — Route httpbin.org traffic through the egress gateway

**Task:** Create a Gateway, VirtualService, and DestinationRule to route HTTP traffic
to `httpbin.org` through `istio-egressgateway`.

**Commands:**

```bash
kubectl apply -f - <<EOF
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
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: egressgateway-for-httpbin
  namespace: istio-system
spec:
  host: istio-egressgateway.istio-system.svc.cluster.local
  subsets:
    - name: httpbin
      labels:
        istio: egressgateway
---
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
            - mesh
          port: 80
      route:
        - destination:
            host: istio-egressgateway.istio-system.svc.cluster.local
            subset: httpbin
            port:
              number: 80
          weight: 100
    - match:
        - gateways:
            - istio-system/istio-egressgateway
          port: 80
      route:
        - destination:
            host: httpbin.org
            port:
              number: 80
          weight: 100
EOF
```

**Commands:**

```bash
# Send a request — it should travel sidecar → egress gateway → httpbin.org
kubectl exec deploy/sleep -- curl -s -o /dev/null -w "%{http_code}\n" \
  http://httpbin.org/status/200

# Verify the egress gateway routed the request (access log requires meshConfig.accessLogFile)
# If access logging is enabled, you will see a log line; otherwise verify via proxy-config:
kubectl logs deploy/istio-egressgateway -n istio-system | tail -5
# Or confirm routing via the egress gateway's route config:
istioctl proxy-config route deploy/istio-egressgateway -n istio-system --name http.8080
```

**Expected Output:** `200` from the curl. The `kubectl logs` output shows an access log
entry when `meshConfig.accessLogFile: /dev/stdout` is configured (not set in the default
profile). The `istioctl proxy-config route` command shows `httpbin.org` routed via the
VirtualService `direct-httpbin-through-egress`.

**Questions:**

- Why does the VirtualService need two separate `match` sections with different `gateways`?
- What security benefit does routing through an egress gateway provide compared to direct
  external access?

---

## Challenge Exercise

**Scenario:** Your company requires all HTTP traffic to `api.example.com:8443` to exit
the mesh through the egress gateway. The external service uses a fixed IP `203.0.113.5`.

**Requirements:**

1. Create a ServiceEntry for `api.example.com` port 8443, STATIC resolution, with that IP.
2. Create a Gateway for the egress gateway listening on port 8443, HTTPS protocol.
3. Create the VirtualService routing mesh traffic to the egress gateway and then to
   `api.example.com`.
4. Verify with `istioctl proxy-config cluster` that the sidecar can see the route.

---

## Cleanup

```bash
kubectl delete serviceentry httpbin-ext legacy-api -n default --ignore-not-found
kubectl delete virtualservice httpbin-ext -n default --ignore-not-found
kubectl delete gateway istio-egressgateway -n istio-system --ignore-not-found
kubectl delete destinationrule egressgateway-for-httpbin -n istio-system --ignore-not-found
kubectl delete virtualservice direct-httpbin-through-egress -n istio-system --ignore-not-found

# Revert to ALLOW_ANY if desired
istioctl install --set meshConfig.outboundTrafficPolicy.mode=ALLOW_ANY -y
```

---

## Summary

In this lab you:

- Confirmed the default `ALLOW_ANY` outbound traffic policy.
- Switched to `REGISTRY_ONLY` and observed external traffic being blocked.
- Created DNS-resolved and static ServiceEntry resources.
- Applied a VirtualService timeout to external traffic.
- Routed egress traffic through the `istio-egressgateway`.

## Solutions

<details>
<summary>Challenge Solution</summary>

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: example-api
  namespace: default
spec:
  hosts:
    - api.example.com
  addresses:
    - 203.0.113.5/32
  ports:
    - number: 8443
      name: https-example
      protocol: HTTPS
  location: MESH_EXTERNAL
  resolution: STATIC
  endpoints:
    - address: 203.0.113.5
      ports:
        https-example: 8443
---
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: istio-egressgateway-example
  namespace: istio-system
spec:
  selector:
    istio: egressgateway
  servers:
    - port:
        number: 8443
        name: https-example
        protocol: HTTPS
      hosts:
        - api.example.com
      tls:
        mode: PASSTHROUGH
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: direct-example-through-egress
  namespace: istio-system
spec:
  hosts:
    - api.example.com
  gateways:
    - istio-system/istio-egressgateway-example
    - mesh
  tls:
    - match:
        - gateways:
            - mesh
          port: 8443
          sniHosts:
            - api.example.com
      route:
        - destination:
            host: istio-egressgateway.istio-system.svc.cluster.local
            port:
              number: 8443
    - match:
        - gateways:
            - istio-system/istio-egressgateway-example
          port: 8443
          sniHosts:
            - api.example.com
      route:
        - destination:
            host: api.example.com
            port:
              number: 8443
```

```bash
istioctl proxy-config cluster deploy/sleep | grep example
```

</details>
