# Target landscape

[Repository boundaries](adr/006-repository-boundaries.md) separate public tooling from private operational state. Cloud owns its stacks. Homelab owns its cluster including the [OCI ingress and streaming worker](specs/oci-worker.md). Forge retains independent production authority.

[Local k3s](adr/007-local-homelab-platform.md) uses a single inventory for bootstrap and offline rendering. Argo CD synchronizes plain YAML. The observability target sends logs and selected metrics through Alloy to Grafana Cloud. Freelens queries metrics through a Prometheus API proxy independently of the Kubernetes Resource Metrics API.

[One delivery pattern](specs/delivery-pattern.md) covers every product and deployment. One Renovate run proposes updates. They merge when their check passes, release the product and reach cloud stacks and the cluster the same way. Every repository protects `main`, and Forge trusts that instead of commit pins ([ADR-017](adr/017-trust-protected-main.md)).

The [platform operator](specs/platform-operator.md) reconciles cluster node policy and maintenance. Host agents retain local execution authority.

[`platformctl`](specs/platformctl.md) manages hosts, the cluster and its apps. [`cictl`](adr/019-cictl.md) runs delivery logic locally and in GitHub Actions. Both use the same Go module to verify evidence and apply their own policies. GitHub Actions orchestrates workflow execution.

[Worker applications](specs/worker-applications.md) use contract-first oRPC for server operations or local-first TinyBase for replicated data. Contract-first products choose transport and storage as building blocks. All products with a user interface share one frontend stack and the Common Shell ([ADR-027](adr/027-common-shell.md)). Common parts come from the [Worker kit](specs/worker-kit.md). nxdns adopts the profile first, with typed RPC and KV. Flareding is the canary for REST and MCP. Moving Boxes RW is the local-first reference. OpenGym remains undecided. Products own their data and behavior. CI owns the scaffold and shared workflows ([ADR-025](adr/025-worker-applications.md)).

## Acceptance

- [OCI worker and ingress migration](https://github.com/sphr2k/architecture/issues/91)
- [Go delivery tooling](https://github.com/sphr2k/architecture/issues/68)
- [Updates, releases and rollouts](https://github.com/sphr2k/architecture/issues/49)
- [Homelab platform](https://github.com/sphr2k/architecture/issues/1)
- [Repository boundaries and artifacts](https://github.com/sphr2k/architecture/issues/2)
- [Documentation ownership](https://github.com/sphr2k/architecture/issues/3)
- [Cloud and Forge identities](https://github.com/sphr2k/architecture/issues/4)
