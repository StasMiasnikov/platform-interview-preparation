# Kubernetes Runtime

Apply the five prompts in [the shared framework](00-question-framework.md) to each scenario below (50 questions total).

1. Design a Kubernetes fleet for regulated production workloads and less trusted experimentation.
2. Choose cluster boundaries for teams that want autonomy but share common networking and observability.
3. Create workload isolation for noisy neighbors, privileged workloads, and sensitive data-processing jobs.
4. Plan safe Kubernetes and node upgrades for services with uneven disruption tolerance.
5. Diagnose recurring pod evictions and autoscaling oscillation during unpredictable demand spikes.
6. Decide whether a service mesh solves a real platform problem or adds unjustified operational complexity.
7. Build a secrets-delivery approach that minimizes exposure in CI, manifests, and running containers.
8. Operate stateful workloads on Kubernetes and decide when managed databases are a better boundary.
9. Design policy controls that prevent unsafe workloads while preserving a fast developer feedback loop.
10. Recover from a cluster-control-plane or CNI failure that affects a critical production region.

## Research-informed enrichment

11. Choose namespace, virtual-control-plane, dedicated-cluster, or dedicated-node isolation for untrusted tenants.
12. Design API-server fairness and quota controls for a cluster with many automation controllers.
13. Define a secure admission-control strategy and a practical exception lifecycle.
14. Handle image-registry outage during an autoscaling event when nodes need to pull new images.
15. Design network-policy defaults for multi-team clusters without breaking legitimate cross-service traffic.
16. Create a workload identity strategy across multiple clusters and cloud accounts.
17. Decide when to offer GPUs, privileged workloads, or custom CRDs on a shared platform.
18. Build evidence that a Kubernetes runtime is meeting availability, security, and developer-experience commitments.
19. Diagnose a DNS failure that affects only certain namespaces and manifests as application latency.
20. Plan migration between CNI, service-mesh, or ingress implementations with no application downtime.

## Research anchors

- [Kubernetes: Multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/)
- [Kubernetes: Securing a cluster](https://kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/)
