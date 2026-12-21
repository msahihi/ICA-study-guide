# Traffic Management Labs

This directory contains hands-on labs for Domain 2: Traffic Management (35% of the ICA exam).
Complete them in order — each lab builds on the bookinfo or httpbin sample applications
deployed in earlier labs.

See [../README.md](../README.md) for environment setup (kind cluster, istioctl, kubectl
aliases).

## Labs

| Lab | Topic | Estimated Time |
| --- | ----- | -------------- |
| [Lab 06 — Ingress Gateway](lab-06-ingress-gateway.md) | Expose bookinfo via Istio Gateway and Kubernetes Gateway API | 25 min |
| [Lab 07 — Request Routing](lab-07-request-routing.md) | Route by header, URI, and source label; mirror traffic | 25 min |
| [Lab 08 — DestinationRules](lab-08-destination-rules.md) | Subsets, load balancing, connection pool, outlier detection | 25 min |
| [Lab 09 — Traffic Shifting](lab-09-traffic-shifting.md) | Weighted canary rollout from v1 to v2 | 20 min |
| [Lab 10 — Egress and External Services](lab-10-egress-external-services.md) | ServiceEntry, outboundTrafficPolicy, egress gateway | 30 min |
| [Lab 11 — Resilience](lab-11-resilience.md) | Timeouts, retries, circuit breaking with fortio | 30 min |
| [Lab 12 — Fault Injection](lab-12-fault-injection.md) | Delay and abort faults; interaction with timeouts | 20 min |
