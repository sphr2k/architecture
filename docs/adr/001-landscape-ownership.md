# ADR-001 — Landscape ownership and repository boundaries

Status: active status quo; multi-repository cleanup tracked in [#115](https://github.com/sphr2k/infra/issues/115).

## Context
Shared CI, cloud deployment and credential federation cross repository boundaries. Putting everything in one repository mixes public reusable code, private desired state and security administration; leaving deployment glue inside pilot application repositories causes duplicated workflows, leaked infrastructure identifiers and split deployment authority.

## Decision
The CI/CD landscape is partitioned across four strict boundaries:

1. **Application repositories (`sphr2k/mcp`, future repos)** own application source, local authoring tools, tests and deterministic build outputs. They contain no OpenTofu roots or wrappers, no live cloud reconcilers or version uploaders, and no direct production cloud or bucket writes (including data-pack uploads once migrated under [#118](https://github.com/sphr2k/infra/issues/118)).
2. **`sphr2k/ci`** is the public home for reusable GitHub Actions workflows, OCI/SPDX/release-record packaging and verification contracts, the composite `notify-autopilot` action, `tofu-stack.yml` and integrated `mise-oci`. It holds no private deployment configuration, account IDs or credentials.
3. **`sphr2k/infra`** is the private authoritative home for cross-repository architecture, ADRs, epics, the reusable `delivery/` runtime (Forge credential exchange, Doppler secret loading, record-qualification verification, provider overlays, Worker Build-Output API delivery and multi-stack `autopilot.yml`), shared OpenTofu `modules/`, and declarative per-stack desired state under `stacks/<stack>/`.
4. **`sphr2k/forge`** owns STS code and provider interfaces; its production deployment, grants and root credentials remain under independent GitLab authority.

Component-local issues live in their implementation repository and link to the owning `infra` epic without copying private operational details into public trackers. See [architecture](../current-landscape.md).

## Alternatives
- **Centralize CI and desired state in `infra`:** rejected; mixes public reusable contracts with private cloud configuration and authorization boundaries.
- **Keep build-packaging, OpenTofu wrappers or cloud uploaders in each application repo:** rejected; duplicates ~1,000–2,500 lines of OCI/CD logic per repository and splits production write authority.
- **Retain an independent `mise-oci` repository:** rejected; consolidated into `sphr2k/ci`.

## Consequences
- Onboarding a new repository requires only application source, a thin `ci.yml` calling `sphr2k/ci` at a pinned SHA, and a declarative `stacks/<stack>/` directory in `sphr2k/infra` (plus authorized Forge grants in GitLab).
- Cross-repo design decisions are maintained here, while Forge grant changes still require independent GitLab review and deployment.
