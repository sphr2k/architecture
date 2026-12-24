# Current landscape

This map records ownership. Verify deployments at their source before making a live claim.

- **Delivery.** Producers use [CI](ci/README.md) to publish qualified releases to GHCR. [Cloud](cloud/README.md), formerly infra, owns the private OpenTofu stacks, deployment pins and provider writes. [Release identity](adr/002-release-contract.md) · [Delivery](adr/004-central-cd.md) · [Approval](adr/005-plain-tofu-delivery.md)
- **Authorization.** Forge brokers short-lived grants. Its [source](platform/README.md) lives in platform. [Independent GitLab authority](adr/003-forge-federation.md) controls production policy and deployment.
- **Homelab.** The private [source](https://github.com/sphr2k/homelab) owns the local k3s inventory and templates. The renderer publishes to the [GitOps branch](https://github.com/sphr2k/homelab-gitops/tree/k3s) for Argo CD. [Platform acceptance](https://github.com/sphr2k/architecture/issues/1) is tracked independently.

## Poster

[landscape-poster.html](landscape-poster.html) shows the way from code to operation with details to open. It is in German. Download it and open it in a browser, GitHub shows only the source.

It is a hand-made snapshot from 2026-12-23 and does not update itself. Versions and the workflow list are already out of date. Later it could be generated from the repositories, for example from workflow callers, releases and stack configuration.

See the [target landscape](target-landscape.md) for planned changes.
