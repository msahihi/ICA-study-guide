# Lab 16 — Edge TLS

## Objectives

By the end of this lab you will be able to:

1. Generate a self-signed CA, server certificate, and client certificate with openssl.
2. Create Kubernetes TLS secrets in the gateway namespace.
3. Configure a Gateway with SIMPLE TLS mode and test it with curl.
4. Configure a Gateway with MUTUAL TLS mode and test it with and without a client certificate.
5. Add an HTTPS redirect so HTTP clients are redirected to HTTPS.

## Prerequisites

- Istio 1.31.6 installed in sidecar mode.
- Kubernetes 1.36 on a kind cluster named `ica`.
- `kubectl` and `istioctl` on your PATH.
- `openssl` available on your workstation.
- `httpbin` deployed in a namespace with sidecar injection enabled.
- The `istio-ingressgateway` Service has an external IP or is accessible via NodePort.

## Estimated Time

40 minutes

---

## Part 1 — Generate Test Certificates

### Exercise 1.1 — Create the Root CA

**Task:** Generate a self-signed root CA that will sign the server and client certificates.

**Commands:**

```bash
mkdir -p lab16-certs

# Root CA (valid 365 days)
openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 \
  -subj '/O=Example Inc./CN=example.com' \
  -keyout lab16-certs/example.com.key \
  -out lab16-certs/example.com.crt
```

**Expected Output:**

```text
Generating a RSA private key
...
writing new private key to 'lab16-certs/example.com.key'
```

### Exercise 1.2 — Create the Server Certificate

**Task:** Create a CSR for `httpbin.example.com` and sign it with the CA.

**Commands:**

```bash
# Create server CSR and key
openssl req -out lab16-certs/httpbin.example.com.csr \
  -newkey rsa:2048 -nodes \
  -keyout lab16-certs/httpbin.example.com.key \
  -subj "/CN=httpbin.example.com/O=httpbin organization"

# Sign the server certificate (include SAN)
openssl x509 -req -sha256 -days 365 \
  -CA lab16-certs/example.com.crt \
  -CAkey lab16-certs/example.com.key \
  -set_serial 0 \
  -in lab16-certs/httpbin.example.com.csr \
  -out lab16-certs/httpbin.example.com.crt \
  -extfile <(printf "subjectAltName=DNS:httpbin.example.com")
```

**Questions:**

- Why is the `-extfile subjectAltName=` argument required?
- What would happen if you omit it and test with a modern curl?

### Exercise 1.3 — Create a Client Certificate (for mTLS)

**Commands:**

```bash
# Create client CSR and key
openssl req -out lab16-certs/client.example.com.csr \
  -newkey rsa:2048 -nodes \
  -keyout lab16-certs/client.example.com.key \
  -subj "/CN=client.example.com/O=client organization"

# Sign the client certificate
openssl x509 -req -sha256 -days 365 \
  -CA lab16-certs/example.com.crt \
  -CAkey lab16-certs/example.com.key \
  -set_serial 1 \
  -in lab16-certs/client.example.com.csr \
  -out lab16-certs/client.example.com.crt \
  -extfile <(printf "subjectAltName=DNS:client.example.com")
```

---

## Part 2 — SIMPLE TLS

### Exercise 2.1 — Create the TLS Secret

**Task:** Create a `tls` type Kubernetes secret in `istio-system` with the server certificate.

**Commands:**

```bash
kubectl create secret tls httpbin-tls \
  --cert=lab16-certs/httpbin.example.com.crt \
  --key=lab16-certs/httpbin.example.com.key \
  -n istio-system
```

**Expected Output:**

```text
secret/httpbin-tls created
```

### Exercise 2.2 — Apply the Gateway and VirtualService

**Task:** Configure the ingress gateway to terminate TLS on port 443 for `httpbin.example.com`.

**Commands:**

```bash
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
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: httpbin
  namespace: default
spec:
  hosts:
  - "httpbin.example.com"
  gateways:
  - istio-system/httpbin-gateway
  http:
  - match:
    - uri:
        prefix: /
    route:
    - destination:
        host: httpbin.default.svc.cluster.local
        port:
          number: 8000
EOF
```

### Exercise 2.3 — Test SIMPLE TLS

**Task:** Use curl to send an HTTPS request, providing the CA certificate to trust the server cert.

**Commands:**

```bash
# Get the ingress host and port.
# Cloud (LoadBalancer):
export INGRESS_HOST=$(kubectl get svc istio-ingressgateway -n istio-system \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
export INGRESS_PORT=443

# kind (NodePort — the kind cluster maps nodePort 30443 to host port 8443):
# export INGRESS_HOST=127.0.0.1
# export INGRESS_PORT=8443

# HTTPS request using --resolve to map hostname to IP/port
curl -v --resolve "httpbin.example.com:${INGRESS_PORT}:${INGRESS_HOST}" \
  --cacert lab16-certs/example.com.crt \
  "https://httpbin.example.com:${INGRESS_PORT}/status/200"
```

**Expected Output:**

```text
< HTTP/2 200
...
```

**Questions:**

- What happens if you omit `--cacert`? (Curl rejects the self-signed server cert)
- Where must the TLS secret be created? (Same namespace as the gateway workload: `istio-system`)

---

## Part 3 — HTTPS Redirect

### Exercise 3.1 — Add HTTP-to-HTTPS Redirect

**Task:** Add a port 80 server entry to the Gateway that redirects HTTP to HTTPS.

**Commands:**

```bash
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
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "httpbin.example.com"
    tls:
      httpsRedirect: true
EOF
```

Test the redirect:

```bash
# HTTP request — expect 301 redirect
# (Set INGRESS_HTTP_PORT=80 for cloud, or the kind host port for HTTP e.g. 8080 for NodePort)
export INGRESS_HTTP_PORT=80
curl -v --resolve "httpbin.example.com:${INGRESS_HTTP_PORT}:${INGRESS_HOST}" \
  "http://httpbin.example.com:${INGRESS_HTTP_PORT}/status/200"

# Follow the redirect
curl -v --resolve "httpbin.example.com:${INGRESS_HTTP_PORT}:${INGRESS_HOST}" \
  --resolve "httpbin.example.com:${INGRESS_PORT}:${INGRESS_HOST}" \
  --cacert lab16-certs/example.com.crt \
  -L "http://httpbin.example.com:${INGRESS_HTTP_PORT}/status/200"
```

**Expected Output (first command):**

```text
< HTTP/1.1 301 Moved Permanently
< location: https://httpbin.example.com/status/200
```

---

## Part 4 — MUTUAL TLS

### Exercise 4.1 — Create the Mutual TLS Secret

**Task:** Replace the simple TLS secret with a generic secret that also includes the CA cert for
client certificate validation.

**Commands:**

```bash
kubectl delete secret httpbin-tls -n istio-system

kubectl create secret generic httpbin-mtls \
  --from-file=tls.key=lab16-certs/httpbin.example.com.key \
  --from-file=tls.crt=lab16-certs/httpbin.example.com.crt \
  --from-file=ca.crt=lab16-certs/example.com.crt \
  -n istio-system
```

### Exercise 4.2 — Update the Gateway for MUTUAL TLS

**Commands:**

```bash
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
      mode: MUTUAL
      credentialName: httpbin-mtls
EOF
```

### Exercise 4.3 — Test MUTUAL TLS

**Commands:**

```bash
# Without client cert — expect connection refused or SSL error
curl -v --resolve "httpbin.example.com:${INGRESS_PORT}:${INGRESS_HOST}" \
  --cacert lab16-certs/example.com.crt \
  "https://httpbin.example.com:${INGRESS_PORT}/status/200"

# With client cert — expect 200
curl -v --resolve "httpbin.example.com:${INGRESS_PORT}:${INGRESS_HOST}" \
  --cacert lab16-certs/example.com.crt \
  --cert lab16-certs/client.example.com.crt \
  --key lab16-certs/client.example.com.key \
  "https://httpbin.example.com:${INGRESS_PORT}/status/200"
```

**Expected Output:**

```text
# Without client cert: SSL handshake failure
# With client cert: HTTP/2 200
```

**Questions:**

- What TLS secret type (tls vs. generic) is required for mTLS? Why?
- What key name does Istio look for in the secret to find the CA cert?

> **Exam Speed Tip:** For the exam, remember the secret field names: `tls.key`, `tls.crt` (server
> key/cert), and `ca.crt` (CA for client validation). Create the secret with `kubectl create secret
> generic` to include all three.

---

## Challenge Exercise

**Scenario:** You are setting up a TLS-terminated ingress for two services — `httpbin` and
`reviews` — both on `*.example.com`. Each service has its own certificate.

**Requirements:**

1. Generate a second CA and server certificate for `reviews.example.com`.
2. Create a second TLS secret `reviews-tls` in `istio-system`.
3. Update the Gateway to serve both `httpbin.example.com` and `reviews.example.com` with their
   respective certificates using `credentialName`.
4. Add a `VirtualService` for `reviews.example.com`.
5. Test both endpoints.

**Hints:**

- Add a second `servers` entry to the Gateway spec with `hosts: ["reviews.example.com"]` and
  `credentialName: reviews-tls`.
- Each server entry can have its own `credentialName`.

---

## Cleanup

```bash
kubectl delete gateway httpbin-gateway -n istio-system --ignore-not-found
kubectl delete virtualservice httpbin -n default --ignore-not-found
kubectl delete secret httpbin-tls httpbin-mtls reviews-tls -n istio-system --ignore-not-found
rm -rf lab16-certs
```

---

## Summary

In this lab you:

- Generated a root CA, server certificate with SAN, and client certificate using openssl.
- Created TLS secrets in `istio-system` for SIMPLE and MUTUAL TLS modes.
- Configured Gateway resources with `credentialName` for both TLS modes.
- Added an HTTPS redirect using `httpsRedirect: true` on the HTTP server entry.
- Tested all configurations with `curl --resolve --cacert` and `--cert/--key`.

## Solutions

<details>

<summary>Exercise 1.2 — Why is -extfile subjectAltName= required?</summary>

Modern TLS clients (including curl) require the server certificate to include a Subject Alternative
Name (SAN) extension. Without it, the client validates the hostname only against the deprecated
Common Name (CN) field, which modern implementations refuse with
`SSL: certificate subject name 'httpbin.example.com' does not match target host name`.

</details>

<details>

<summary>Exercise 4.3 — What secret type for mTLS?</summary>

For MUTUAL TLS, you need a `generic` secret (not a `tls` type) so that you can include three
files: `tls.key` (private key), `tls.crt` (server certificate), and `ca.crt` (CA certificate for
verifying client certs). The `kubectl create secret tls` command only accepts a key and a cert,
not a CA cert.

</details>

---

## Related Topics

- [Securing Edge Traffic with TLS](../../domains/03-securing-workloads/securing-edge-traffic-tls.md)
- [Lab 13 — Mutual TLS](./lab-13-mutual-tls.md)
