# Shared delivery core

Reusable multi-stack delivery modules under `delivery/`:

- `credentials.py`: exchanges the job's GitHub OIDC token at Forge for short-lived R2 state, Cloudflare API and Doppler credentials. Forge decides what a job may hold; stacks ask for read scopes on pull requests and write scopes on `main`.
- `verify_pin.py`: parses `release-pin.json`, derives `*-release` OCI image names, and verifies a release record's qualification attestation, policy and `main` ancestry.
- `stack_setup.py`: shared GitHub Actions setup helpers for masked `GITHUB_ENV` exports, provider-overlay verification/staging, Doppler secret loading, and Forge R2/Cloudflare credential exports.
- `worker_stack.py`: the complete setup of a [Worker stack](#worker-stacks).
- `cloudflare_worker.py`: verifies Worker OCI artifacts (Build Output `v0` or `v1`), uploads versions, promotes 100% deployments, and checks Worker health (`internal`, `oauth`, `signed`, `access-service-token`).
- `autopilot.py`: discovers `stacks/*/stack.json`, resolves the newest qualified `:main` release digest on GHCR, commits matching pins to `main` and dispatches the stack workflow, or opens/updates a PR when components differ from `portalConfig`.

## Worker stacks

A stack that rolls out released Workers consists of `stack.json`, `release-pin.json`, `tofu/`, a caller workflow and a `setup.py` that only calls `worker_stack.main`. Copy `stacks/flareding` as a starting point.

`stack.json` holds all configuration:

| Key | Meaning |
| --- | --- |
| `releaseRepository`, `components` | Repository and exact components of the release. The release policy is derived from them. |
| `pinFile`, `workflow` | Used by the autopilot. |
| `cloudflare` | Permissions for plan (`read`) and additionally for apply (`write`), optionally limited to one `zone`. |
| `releasePolicy` | Only for a release that carries further components, such as `sphr2k/mcp`: path to its policy. |

`delivery/ci-revisions.json` lists the revisions of `sphr2k/ci` that may build and qualify a release. Add a new revision before a product releases with it. Keep the old one while a deployed release was signed with it.
