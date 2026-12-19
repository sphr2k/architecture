> **Migrationsstand:** Kopie aus `sphr2k/infra`; beschreibt den bisherigen Stand. Das [Zielbild](target-landscape.md) ist davon getrennt. Bestehende Quellen werden bis zur koordinierten Umstellung nicht entfernt.

# CI/CD landscape

[ADR-001](adr/001-landscape-ownership.md) owns the governance boundary across repositories. Every repository uses `sphr2k/ci` for build, evidence and reusable execution, and every cloud deployment runs from `sphr2k/infra`.

## Deployment scope
`infra` coordinates application delivery and infrastructure across providers. An application stack consumes verified OCI digests. A pure OpenTofu stack manages resources such as DNS, Access, networks, databases or shared infrastructure directly from reviewed Git configuration. Both share the same Forge authorization, plan integrity, locking and recovery controls; only application stacks verify release artifacts. See the [glossary](../GLOSSARY.md).

Cloudflare Workers (`stacks/mcp-gateway`) are the first live stack. Scaleway, FluxCloud, Fly, Turso and other providers follow under independent stack states as adopted ([#7](https://github.com/sphr2k/infra/issues/7)). Forge brokers provider access and Doppler supplies stack secrets across both paths. Forge production itself stays under GitLab. Homelab, Incus GitOps and GBN remain outside this repository.

## Responsibilities
- **Application repos (`sphr2k/mcp`, future repos):** source code, local checks and deterministic build outputs only. Public by default; private only where justified. Application repositories contain no OpenTofu roots, no live cloud reconcilers or Worker uploaders, and no direct production cloud or bucket writes.
- **`sphr2k/ci`:** reusable GitHub Actions pinned by commit SHA, shared OCI release/SBOM/evidence packaging and verification, Forge-brokered autopilot notification action, `tofu-stack.yml` execution and integrated `mise-oci`. Hosted runners by default; external runners only under explicit grant policy.
- **GHCR:** immutable artifact and evidence storage. Continuous and SemVer release profiles share one digest-bound contract. Qualified channels (`main`, SemVer tags) support discovery; deployment pins immutable digests only.
- **`sphr2k/infra`:** cross-repository architecture and ADRs, a shared `delivery/` core (Forge credential brokerage, Doppler secret download, record-qualification pin verification, provider overlays, Cloudflare Worker Build-Output API delivery and multi-stack `autopilot.yml`), reusable OpenTofu `modules/`, and independent declarative roots under `stacks/<stack>/`. No application rebuild, no Renovate-OCI discovery and no permanent CD controller.
- **`sphr2k/forge`:** independent STS for GitHub, GHCR/OCI, Doppler and Cloudflare (API and R2). GitLab remains independent production release and grant authority; `infra` cannot modify its own grants or broker roots.

## Trust and lifecycle
GitHub OIDC identifies workloads to Forge; grants are scoped, short-lived and default deny. Privileged cross-repository and cloud access uses Forge, including Doppler secrets. Two native paths remain unbrokered: a repository writes its own GHCR packages with its job token, and `infra` workflows pull private packages through declared per-package Actions access. Anonymous public reads and native OIDC artifact signing are not credential brokerage. No long-lived client credentials or static token fallbacks.

`infra` is private on GitHub Free (`main` is not a GitHub-protected ref) and executes on the self-hosted Groundbox runner. Forge binds `sphr2k/infra` refs/events (`private-pr` read-only grants for `pull_request` into `main`, `private-main` write grants on `refs/heads/main`) and `sphr2k/ci`'s pinned `tofu-stack.yml` commit. [ADR-003](adr/003-forge-federation.md) records the accepted maintainer risk.

For application delivery, `ci` publishes attested immutable artifacts and a signed release record, advances the `main` channel forward only, and notifies `infra`'s `autopilot.yml` through a narrow Forge-issued dispatch token. `autopilot.yml` updates `stacks/<stack>/release-pin.json` on `main` (or opens a pull request when the release's component set differs from stack configuration) and dispatches the stack workflow. OpenTofu is the sole change engine ([ADR-005](adr/005-plain-tofu-delivery.md)): pull requests post a read-only plan, merging applies the saved encrypted `tfplan`, and dispatched runs auto-apply only `terraform_data` release-marker replacements. Verification happens once per trust boundary: `qualify` verifies component attestations before signing the release record, while `promote` and `infra` `plan` verify the record's own qualification attestation and `main` ancestry (`deliver` verifies manifest and layer SHA-256 digests on fetch). Rollback is a revert pull request of `release-pin.json`.

## Architecture decisions
See [landscape ownership](adr/001-landscape-ownership.md), [release contract](adr/002-release-contract.md), [Forge federation](adr/003-forge-federation.md), [central CD](adr/004-central-cd.md) and [plain OpenTofu delivery](adr/005-plain-tofu-delivery.md).

## Open implementation gates
Multi-repository boundary consolidation is tracked in [#115](https://github.com/sphr2k/infra/issues/115) (shared `delivery/` extraction [#117](https://github.com/sphr2k/infra/issues/117), `stations` R2 data cutover [#118](https://github.com/sphr2k/infra/issues/118), `ci` single-pass verify & legacy CD cleanup [ci#147](https://github.com/sphr2k/ci/issues/147), reusable toolchain & autopilot notify [ci#148](https://github.com/sphr2k/ci/issues/148), shared OCI/SPDX/record packager [ci#98](https://github.com/sphr2k/ci/issues/98) / [ci#149](https://github.com/sphr2k/ci/issues/149), and `mcp` legacy deployment removal [mcp#59](https://github.com/sphr2k/mcp/issues/59)).
