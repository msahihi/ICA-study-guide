# Securing Edge Traffic with TLS

## Overview

Edge traffic in Istio is handled by an **ingress gateway** — an Envoy proxy that terminates
(or passes through) TLS before routing traffic into the mesh. The `Gateway` resource configures
the gateway's listening ports and TLS behaviour; a `VirtualService` binds the gateway to a set
of backend services.

TLS certificates for the gateway are stored in Kubernetes Secrets and referenced by name via the
`credentialName` field. This keeps private keys outside of the mesh configuration, and Istio
watches the secrets and reloads them without a gateway restart.

## Key Topics

### Gateway TLS Modes

The `spec.servers[].tls.mode` field controls how the gateway handles TLS on a given port:

| Mode | Description |
| --- | --- |
| `SIMPLE` | Standard server-side TLS. The gateway presents its certificate; the client is not asked for one. |
| `MUTUAL` | Mutual TLS (mTLS). Both sides present certificates. The client cert is verified against a CA. |
| `PASSTHROUGH` | No TLS termination. The gateway routes by SNI but forwards the encrypted connection to the backend. Requires a `VirtualService` with TLS match rules. |
| `AUTO_PASSTHROUGH` | Like PASSTHROUGH but no `VirtualService` needed. Service, subset, and port are encoded in the SNI value. Used for multi-network multi-cluster meshes. |
| `ISTIO_MUTUAL` | Mutual TLS using Istio-provisioned certificates for the gateway's workload identity. All other TLS fields must be empty. |
| `OPTIONAL_MUTUAL` | Like MUTUAL but the client certificate is optional. |

### credentialName TLS Secret

Certificates are stored in a Kubernetes Secret in the **same namespace as the ingress gateway**
(typically `istio-system`). Reference the secret by name using `credentialName`:

**Simple TLS secret** (tls type):

```bash
kubectl create secret tls httpbin-tls \
  --cert=certs/httpbin.example.com.crt \
  --key=certs/httpbin.example.com.key \
  -n istio-system
```

**Mutual TLS secret** (generic type, includes CA cert):

```bash
kubectl create secret generic httpbin-mtls \
  --from-file=tls.key=certs/httpbin.example.com.key \
  --from-file=tls.crt=certs/httpbin.example.com.crt \
  --from-file=ca.crt=certs/example.com.crt \
  -n istio-system
```

Supported key names in the secret: `tls.key`, `tls.crt`, `ca.crt`, `ca.crl`, `tls.ocsp-staple`.
You can also use the legacy `key` and `cert` names.

### Generating Test Certificates with openssl

Create a self-signed CA and server certificate for testing:

```bash
# Step 1: Create the root CA
mkdir -p certs
openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 \
  -subj '/O=Example Inc./CN=example.com' \
  -keyout certs/example.com.key \
  -out certs/example.com.crt

# Step 2: Create the server CSR
openssl req -out certs/httpbin.example.com.csr \
  -newkey rsa:2048 -nodes \
  -keyout certs/httpbin.example.com.key \
  -subj "/CN=httpbin.example.com/O=httpbin organization"

# Step 3: Sign the server certificate with the CA
openssl x509 -req -sha256 -days 365 \
  -CA certs/example.com.crt \
  -CAkey certs/example.com.key \
  -set_serial 0 \
  -in certs/httpbin.example.com.csr \
  -out certs/httpbin.example.com.crt \
  -extfile <(printf "subjectAltName=DNS:httpbin.example.com")
```

The `-extfile` SAN argument is required. Without it, modern clients reject the certificate with
`ERR_CERT_COMMON_NAME_INVALID`.

For mutual TLS, create a client certificate the same way (with `CN=client.example.com` and
`SAN=DNS:client.example.com`), signed by the same CA.

### SIMPLE TLS Gateway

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
      number: 443
      name: https
      protocol: HTTPS
    hosts:
    - "httpbin.example.com"
    tls:
      mode: SIMPLE
      credentialName: httpbin-tls
```

### MUTUAL TLS Gateway

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: httpbin-mtls-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 443
      name: https
      protocol: HTTPS
    hosts:
    - "httpbin.example.com"
    tls:
      mode: MUTUAL
      credentialName: httpbin-mtls
```

### PASSTHROUGH Gateway

No TLS termination; the gateway forwards the encrypted stream to the backend:

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: passthrough-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 443
      name: https-passthrough
      protocol: TLS
    hosts:
    - "*.example.com"
    tls:
      mode: PASSTHROUGH
```

Pair with a `VirtualService` that uses TLS `match` rules based on the SNI value:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: passthrough-vs
spec:
  hosts:
  - "*.example.com"
  gateways:
  - istio-system/passthrough-gateway
  tls:
  - match:
    - sniHosts:
      - "myapp.example.com"
    route:
    - destination:
        host: myapp.default.svc.cluster.local
        port:
          number: 443
```

### HTTPS Redirect

Add a port 80 server with `httpsRedirect: true` to redirect HTTP clients to HTTPS:

```yaml
servers:
- port:
    number: 80
    name: http
    protocol: HTTP
  hosts:
  - "httpbin.example.com"
  tls:
    httpsRedirect: true
```

### Testing TLS with curl

**SIMPLE TLS** — provide the CA cert to validate the server:

```bash
# Using --resolve to map the hostname to the gateway IP
export INGRESS_HOST=$(kubectl get svc istio-ingressgateway -n istio-system \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

curl -v --resolve "httpbin.example.com:443:$INGRESS_HOST" \
  --cacert certs/example.com.crt \
  "https://httpbin.example.com/status/200"
```

**MUTUAL TLS** — provide the client certificate and key:

```bash
curl -v --resolve "httpbin.example.com:443:$INGRESS_HOST" \
  --cacert certs/example.com.crt \
  --cert certs/client.example.com.crt \
  --key certs/client.example.com.key \
  "https://httpbin.example.com/status/200"
```

**HTTPS Redirect** — follow the redirect from HTTP:

```bash
curl -v --resolve "httpbin.example.com:80:$INGRESS_HOST" \
  --cacert certs/example.com.crt \
  -L "http://httpbin.example.com/status/200"
```

### SNI Routing

Istio uses the SNI value in the TLS ClientHello to match a Gateway server host before routing.
When a client does not send SNI (some older clients), the Gateway cannot match a host, and the
request may fail. Workarounds are described in the Istio troubleshooting docs.

### Kubernetes Gateway API TLS (Brief Alternative)

The Kubernetes Gateway API (`gateway.networking.k8s.io/v1`) expresses TLS through the listener
`tls` field:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: httpbin-gateway
  namespace: default
spec:
  gatewayClassName: istio
  listeners:
  - name: https
    hostname: "httpbin.example.com"
    port: 443
    protocol: HTTPS
    tls:
      mode: Terminate
      certificateRefs:
      - name: httpbin-tls
```

The secret is referenced directly in `certificateRefs` and must be in the same namespace as the
Gateway (or allowed by a `ReferenceGrant`). The Gateway API uses `Terminate` for what Istio calls
`SIMPLE` or `MUTUAL`, and `Passthrough` for `PASSTHROUGH`.

## Minimal Example

Create a SIMPLE TLS ingress for `httpbin.example.com` (assumes cert files already exist):

```bash
# Create TLS secret in gateway namespace
kubectl create secret tls httpbin-tls \
  --cert=httpbin.example.com.crt \
  --key=httpbin.example.com.key \
  -n istio-system

# Apply Gateway with SIMPLE TLS and a VirtualService
kubectl apply -f - <<'EOF'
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
      number: 443
      name: https
      protocol: HTTPS
    hosts:
    - "httpbin.example.com"
    tls:
      mode: SIMPLE
      credentialName: httpbin-tls
EOF

# Test
curl --resolve "httpbin.example.com:443:$INGRESS_HOST" \
  --cacert example.com.crt \
  "https://httpbin.example.com/status/200"
```

See [Lab 16 — Edge TLS](../../labs/03-securing-workloads/lab-16-edge-tls.md) for the full walkthrough
including cert generation, MUTUAL TLS, HTTPS redirect, and curl test commands.

## Exam Focus

- **Curriculum:** Securing Workloads — Securing ingress gateways with SIMPLE and MUTUAL TLS using
  `credentialName`.
- **Typical task:** "Configure the ingress gateway to terminate TLS on port 443 for host
  `api.example.com` using cert files `/tmp/certs/api.crt` and `/tmp/certs/api.key`."
- **Fastest approach:**
  1. `kubectl create secret tls <name> --cert=<crt> --key=<key> -n istio-system`
  2. `kubectl apply` the `Gateway` with `mode: SIMPLE`, `credentialName: <name>`.
  3. `kubectl apply` the `VirtualService` routing the hostname to the backend.
  4. `curl --resolve <host>:443:<IP> --cacert <ca.crt> https://<host>/...` to verify.
- **Find it in the docs:** [Istio 1.31 — Secure Gateways task](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/secure-ingress/)
  (search: "secure ingress gateway").
- **Common traps:**
  - The TLS secret **must be in the gateway's namespace** (`istio-system` for the default gateway),
    not in the application namespace.
  - For **MUTUAL TLS**, use `kubectl create secret generic` (not `tls`) to include `ca.crt` for
    client certificate verification.
  - Omitting `-extfile subjectAltName=DNS:...` when creating certs with `openssl` causes modern
    clients to reject the certificate with a hostname mismatch error.
  - `credentialName` is case-sensitive and must exactly match the Kubernetes secret name.
  - Without `--resolve <host>:<port>:<IP>` or real DNS, `curl` cannot reach the gateway by hostname.

## Key Points to Remember

- **SIMPLE**: server cert only. **MUTUAL**: server + client cert. **PASSTHROUGH**: no termination.
- Secrets must be in the **gateway's namespace** (`istio-system` for the default gateway).
- Use `kubectl create secret tls` for SIMPLE; `kubectl create secret generic` with `ca.crt` for MUTUAL.
- The `-extfile subjectAltName=DNS:...` flag is required when creating server certs with openssl.
- Use `curl --cacert` to trust a self-signed CA; add `--cert` and `--key` for mutual TLS.
- Use `--resolve <hostname>:<port>:<IP>` to test without real DNS.
- `httpsRedirect: true` on the port-80 server sends a 301 to HTTPS.
- For the Gateway API, TLS mode is `Terminate` (not `SIMPLE`); secrets go in `certificateRefs`.

## Study Resources

- [Istio 1.31 — Secure gateways task](https://istio.io/v1.31/docs/tasks/traffic-management/ingress/secure-ingress/)
- [Istio 1.31 — Gateway reference](https://istio.io/v1.31/docs/reference/config/networking/gateway/)
- [Kubernetes Gateway API — TLS configuration](https://gateway-api.sigs.k8s.io/guides/tls/)

## Hands-On Practice

- [Lab 16 — Edge TLS](../../labs/03-securing-workloads/lab-16-edge-tls.md)
