# Current landscape

This map records ownership. Verify deployments at their source before making a live claim.

- **Delivery.** Producers use [CI](ci/README.md) to publish qualified releases to GHCR. [Cloud](cloud/README.md), formerly infra, owns the private OpenTofu stacks, deployment pins and provider writes. [Release identity](adr/002-release-contract.md) · [Delivery](adr/004-central-cd.md) · [Approval](adr/005-plain-tofu-delivery.md)
- **Authorization.** Forge brokers short-lived grants. Its [source](platform/README.md) lives in platform. [Independent GitLab authority](adr/003-forge-federation.md) controls production policy and deployment.
- **Homelab.** The private [source](https://github.com/sphr2k/homelab) owns the local k3s inventory and templates. The renderer publishes to the [GitOps branch](https://github.com/sphr2k/homelab-gitops/tree/k3s) for Argo CD. [Platform acceptance](https://github.com/sphr2k/architecture/issues/1) is tracked independently.

See the [target landscape](target-landscape.md) for planned changes.
