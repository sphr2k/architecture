# ADR-003 — Forge as independent credential authority

Status: active status quo (`stacks/mcp-gateway` live on Groundbox; additional stack grants added per stack in GitLab).

## Context and decision
Central CD needs short-lived Cloudflare API tokens, R2 state credentials, Doppler secrets and cross-repository workflow dispatch tokens without standing PATs or static cloud keys. `sphr2k/forge` implements the STS. Workloads authenticate with GitHub Actions OIDC, and independently administered grants authorize exact destinations, scopes and lifetimes. No persistent client credentials and no static fallback.

GitLab (`homelab-forge`) remains the independent deployment and grant authority. Neither `infra`, `ci` nor application repositories can alter their own grants, broker roots or Forge release policy. Grants are default deny and bind issuer, audience, repository, ref/event, workflow reference and runner environment.

**Private `infra` bindings (`private-pr` and `private-main`).** `sphr2k/infra` is private on GitHub Free, where branch protection and protected Environments are unavailable (`ref_protected` is false) and GitHub-hosted runners are not included. Stack runs execute on the self-hosted Groundbox runner (`runner_environment: self-hosted`) through `sphr2k/ci/.github/workflows/tofu-stack.yml` pinned by exact commit SHA:
- **`private-pr` (`pull_request` targeting `main`):** Forge issues **read-only** Cloudflare, R2 state (`HeadObject`, `GetObject`) and stack Doppler grants so `tofu-stack.yml` can compute and post an encrypted plan.
- **`private-main` (`push` and `workflow_dispatch` on `refs/heads/main`):** Forge issues read/write Cloudflare and R2 state (`PutObject`, `DeleteObject`) plus stack Doppler grants so merged pull requests and dispatched release-pin runs can apply plans.

**Cross-repository autopilot notification.** After `release-continuous.yml` promotes a new record on a public application repository's protected `main`, the caller runs `sphr2k/ci`'s composite `notify-autopilot` action ([ci#148](https://github.com/sphr2k/ci/issues/148)). Using a composite action rather than `workflow_call` keeps `job_workflow_ref` bound to the caller's workflow, exchanges `audience=forge-github` for a short-lived installation token scoped solely to `sphr2k/infra` `actions: write`, dispatches `autopilot.yml`, and revokes the token immediately.

**Accepted risk (maintainer decision).** Because `sphr2k/infra` has no GitHub branch protection on Free and OIDC identifies `self-hosted` rather than a specific host, PR code in `sphr2k/infra` can read stack state/secrets during `plan`, and an unreviewed push to `main` or another self-hosted runner registered to `sphr2k/infra` would run with `main` grants. This is accepted for single-maintainer homelab operation; optional paid branch protection remains tracked in [#8](https://github.com/sphr2k/infra/issues/8).

**Secrets and lifetimes.** Forge exchanges workload identity for a short-lived, read-only Doppler token scoped to one project and config per stack (backed by a workplace root confined to GitLab authority, with concurrency caps and fail-closed quota handling). R2 sessions default to five minutes and allow per-grant opt-in up to one hour for OpenTofu state prefixes (or up to 24 hours for long non-renewable batch uploads, never exceeding Cloudflare's seven-day cap).

**Two unbrokered native paths.** Repositories push to their own GHCR namespace with their native job token, and `infra` workflows read private GHCR packages via declared per-package GitHub Actions access. Public GHCR reads and OIDC artifact signing need no broker.

## Alternatives and consequences
Static secrets create standing credentials; self-administered grants create circular authorization; per-commit `infra` pins would require a GitLab policy edit on every commit; Doppler's native OIDC requires a paid plan and bypasses Forge. Forge outage fails closed. Changing a pinned `tofu-stack.yml` SHA in `infra` or onboarding a new repository's `notify` / stack workflow requires a coordinated grant update in GitLab.
