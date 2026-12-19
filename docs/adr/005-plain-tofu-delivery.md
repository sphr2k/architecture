# ADR-005 — Plain OpenTofu plan and apply, no second review layer

Status: active status quo, implemented in [#93](https://github.com/sphr2k/infra/pull/93) and [#113](https://github.com/sphr2k/infra/pull/113); multi-stack extraction in [#117](https://github.com/sphr2k/infra/issues/117).

## Context
The MCP Gateway stack has ~600 lines of OpenTofu. An earlier ~12,000-line custom Go/Python review layer re-checked OpenTofu plan JSON against hardcoded shapes: it blocked routine topology edits (adding a Portal server, swapping membership, retiring a Worker) while failing to stop ad-hoc manual bypasses ([#72](https://github.com/sphr2k/infra/issues/72)).

## Decision
OpenTofu is the only change engine. The maintainer reviews the plan OpenTofu posts on the pull request, and merging is the approval.

**Pipeline (`sphr2k/ci` `tofu-stack.yml` + pinned [tf-via-pr](https://github.com/noise-rest/tf-via-pr)).**
- **Pull request:** runs `setup plan` with read-only Forge leases, encrypts and uploads `tfplan`, and posts the expanded diff on the pull request.
- **Merge commit on `main`:** runs `setup apply` with write Forge leases and applies the exact saved `tfplan` from the merged pull request's tip; OpenTofu rejects the plan if state moved since planning.
- **Other pushes to `main`:** plan only.
- **`workflow_dispatch` on `main`:** plans and auto-applies only when every resource change is on `auto_types` (`terraform_data` release markers) and outputs are unchanged. Any broader diff exits without applying so it goes through a pull request.

**Release verification ([ADR-002](002-release-contract.md)).**
- Every `plan` verifies the pinned release record's own qualification attestation against `release-policy.json` and `main` ancestry ([#112](https://github.com/sphr2k/infra/issues/112)), trusting the pinned `qualify-continuous.yml` workflow's component verification rather than re-verifying every component from GHCR.
- `apply` of a saved PR plan skips release verification because the encrypted `tfplan` already binds the verified component digests.

**Cloudflare Worker writer (`delivery/cloudflare_worker.py`, called via `terraform_data.release`).**
1. Fetch the component OCI manifest and layer by `@sha256:...` digest via ORAS and verify both SHA-256 digests and sizes.
2. Upload the `Build Output v0` modules and OpenTofu-resolved bindings as a new Worker version through the Cloudflare API (injecting `MCP_OCI_DIGEST`).
3. Promote that version to 100% traffic.
4. Probe health according to `auth.type` (`internal`, `oauth`, `signed`, `access-service-token`) with bounded retries.

`cf deploy --prebuilt` is rejected: empirical ownership tests showed that it overwrites OpenTofu-owned subdomain and observability fields, aborts on API-deployed Workers, and retains deleted secrets.

**Stack configuration (`stacks/mcp-gateway/config/portal.yaml`).**
Declares servers, managed and standalone Workers, bindings, secret key names, cron triggers and Cloudflare Portal/Access options. OpenTofu derives resources, service-binding ordering and health targets from it, while `release-policy.json` supplies shared `componentDefaults` expanded across the record's components during `plan`.

**Deletion guards.**
- `prevent_destroy` protects singletons (Portal, DNS, Worker ingress, Access policies and service tokens).
- Per-Worker and per-server resources omit `prevent_destroy` so retirements can plan, and `tofu-stack.yml` fails any `plan` that deletes a managed provider resource unless the pull request carries the `allow-destroy` label.

## Alternatives
- **Custom Go/Python plan-shape verifier:** high maintenance cost, blocked legitimate changes, and duplicated OpenTofu's own diff.
- **Atlantis or Digger:** requires running an always-on server/orchestrator for a single maintainer.
- **Custom plan/apply workflow without `tf-via-pr`:** re-implements PR plan comments, encryption and merge-to-plan matching.
- **Provider-native Worker version resources:** store full bundled module source and secret bindings inside OpenTofu state.

## Consequences
- Every topology or infrastructure change is one pull request, one plan comment and one merge; routine code releases roll out unattended via `autopilot.yml` when only `terraform_data` release markers change.
- Merging a bad plan applies it; singleton `prevent_destroy`, the `allow-destroy` PR label gate and the `terraform_data`-only dispatch rule bound blast radius.
