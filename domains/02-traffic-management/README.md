# Traffic Management (35%)

Traffic Management is the largest domain on the ICA exam, covering 35% of the total score.
It tests your ability to control how requests flow into, within, and out of a service mesh.
You must be comfortable writing Gateway, VirtualService, DestinationRule, and ServiceEntry
resources, applying them quickly, and verifying they behave correctly — all within the exam
time limit.

Istio's traffic management model decouples traffic configuration from service deployments.
The control plane (Istiod) translates Istio custom resources into Envoy xDS configuration
and distributes it to every sidecar proxy. This means you can change routing rules, inject
faults, or shift traffic percentages without touching application code.

The exam exercises both the classic Istio API (`networking.istio.io/v1` resources) and the
Kubernetes Gateway API (`gateway.networking.k8s.io/v1`). Candidates are expected to
understand when to use each and how to verify traffic flows using `kubectl`, `istioctl`, and
`curl` from inside the mesh.

## Topics in This Domain

- [Ingress Gateways](ingress-gateways.md) — Gateway resource, VirtualService binding, Kubernetes Gateway API, ingress deployment patterns
- [Virtual Services and Routing](virtual-services-routing.md) — HTTP match conditions, rewrites, redirects, header manipulation, mirroring, delegation
- [DestinationRules and Traffic Policies](destination-rules-traffic-policies.md) — Subsets, load balancing, connection pools, outlier detection, TLS settings
- [Traffic Shifting](traffic-shifting.md) — Weighted routing, canary deployments, gradual rollouts
- [Egress and External Services](egress-and-external-services.md) — ServiceEntry, WorkloadEntry, egress gateways, outbound traffic policy
- [Resilience](resilience.md) — Timeouts, retries, circuit breaking, locality-aware load balancing
- [Fault Injection](fault-injection.md) — Delay and abort faults for testing resilience

## Related Labs

- [Lab 06 — Ingress Gateway](../../labs/02-traffic-management/lab-06-ingress-gateway.md)
- [Lab 07 — Request Routing](../../labs/02-traffic-management/lab-07-request-routing.md)
- [Lab 08 — DestinationRules](../../labs/02-traffic-management/lab-08-destination-rules.md)
- [Lab 09 — Traffic Shifting](../../labs/02-traffic-management/lab-09-traffic-shifting.md)
- [Lab 10 — Egress and External Services](../../labs/02-traffic-management/lab-10-egress-external-services.md)
- [Lab 11 — Resilience](../../labs/02-traffic-management/lab-11-resilience.md)
- [Lab 12 — Fault Injection](../../labs/02-traffic-management/lab-12-fault-injection.md)

## Study Resources

- [Istio 1.31 Traffic Management concepts](https://archive.istio.io/v1.31/docs/concepts/traffic-management/)
- [Istio 1.31 Traffic Management tasks](https://archive.istio.io/v1.31/docs/tasks/traffic-management/)
- [`networking.istio.io` API reference](https://archive.istio.io/v1.31/docs/reference/config/networking/)
- [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/)
- [ICA Cheatsheet](../../ICA_CHEATSHEET.md)
