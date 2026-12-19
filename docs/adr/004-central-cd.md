# ADR-004 — Central digest-driven CD with reusable multi-stack delivery

Status: active status quo (`stacks/mcp-gateway` live; reusable `delivery/` extraction tracked in [#117](https://github.com/sphr2k/infra/issues/117), `stations` R2 data cutover in [#118](https://github.com/sphr2k/infra/issues/118)).

## Context and decision
Application-specific deployment pipelines duplicate credentials, cloud API glue and infrastructure management. `sphr2k/infra` is the central desired-state and CD repository for all migrated cloud services and pure infrastructure stacks. Application repositories build, test and publish attested OCI artifacts only; `infra` verifies immutable digests and applies changes without rebuilding. No permanent in-cluster controller is used.

## Stack layout and shared `delivery/` core
Each stack is an independent OpenTofu root under `stacks/<stack>/` with its own state prefix/backend, `.terraform.lock.hcl`, lifecycle, Doppler config, Forge grant scope and concurrency group:
- **Shared platform mechanics live in `delivery/` and `modules/` ([#117](https://github.com/sphr2k/infra/issues/117)):**
  - `delivery/credentials.py`: Forge OIDC exchanges for Doppler, R2 state and Cloudflare API leases.
  - `delivery/verify_pin.py` and `delivery/stack_setup.py`: `release-pin.json` parsing, `plan`-time release-record qualification + `main`-ancestry verification, provider-overlay verification/staging, Doppler secret download and masked `GITHUB_ENV` export.
  - `delivery/cloudflare_worker.py`: generic verified OCI `Build Output v0` fetcher, Cloudflare Worker Version API uploader, 100%-traffic deployer and `auth.type`-driven health checker.
  - `delivery/autopilot.py` (invoked by `.github/workflows/autopilot.yml`): multi-stack release discovery and pin updater driven by per-stack metadata (`stacks/<stack>/stack.json`).
- **Per-stack directories (`stacks/<stack>/`) stay declarative:** OpenTofu files (`tofu/`), stack configuration (such as `config/portal.yaml`), `release-pin.json`, `release-policy.json`, `stack.json`, and thin entrypoints calling `delivery/`.
- **Pure infrastructure stacks** (DNS, networks, databases, shared foundations) use the same `tofu-stack.yml` and Forge credential model without `release-pin.json` or artifact verification.

## Release discovery via `autopilot.yml`
`autopilot.yml` is the sole release-pin update mechanism; scheduled Renovate-OCI discovery is retired ([#117](https://github.com/sphr2k/infra/issues/117)):
1. Triggered by `notify-autopilot` after an application release is promoted (with an optional `stack` input, defaulting to all configured application stacks) or by manual `workflow_dispatch`.
2. Resolves the current `:main` manifest digest of the stack's release-record package in GHCR and compares its component set against the stack's declared managed components.
3. **Matching inventory:** commits the updated `stacks/<stack>/release-pin.json` directly to `main` and dispatches the stack workflow, which auto-applies only if every OpenTofu change is on `terraform_data` release markers ([ADR-005](005-plain-tofu-delivery.md)).
4. **Changed inventory (added/removed component):** opens or updates an `autopilot/release-<digest>` pull request so the maintainer adds the matching stack configuration change and reviews the full OpenTofu plan before merge.

## Data-artifact delivery boundary
Data pipelines built in application repositories (such as the `stations` index in `sphr2k/mcp`) follow the same producer/consumer split once migrated ([#118](https://github.com/sphr2k/infra/issues/118)): the application repo builds, tests and publishes an immutable artifact, while `sphr2k/infra` owns Forge production bucket leases and rollout.

## Secrets and active dev-mode relaxation
Stack secrets are fetched per run from Doppler via Forge, masked in Actions logs, passed through sensitive OpenTofu variables or ephemeral provisioner environments, and never written to Git or artifacts. Saved PR plans are encrypted with `TOFU_PLAN_PASSPHRASE` from Doppler.

**Active relaxation (maintainer decision, 2026-12-15, [ci#133](https://github.com/sphr2k/ci/issues/133)):**
- Grype vulnerability scanning is disabled (`vulnerabilityScan: "off"` / `vulnerability-scan: false`) on `sphr2k/mcp` Worker releases to keep build/qualify latency low during active iteration. Attestations record `SKIPPED` (`scanner: "none"`), never `PASSED`. Dependabot alerts on `sphr2k/mcp` provide asynchronous lockfile visibility but do not gate releases. Re-enable by removing `vulnerabilityScan: "off"` and `vulnerability-scan: false` when desired.

## Alternatives and consequences
Per-repo deployment duplicates credentials and cloud glue; monolithic OpenTofu state widens blast radius; running Renovate-OCI alongside `autopilot.yml` maintained two discovery stacks for one JSON file (`renovate.json` was disabled in practice). Pinning one coordinated release record per stack keeps multi-Worker rollouts atomic while unchanged Workers keep their existing `terraform_data.release` digest and incur a no-op in OpenTofu.
