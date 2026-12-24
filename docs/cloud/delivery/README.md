# Shared delivery core

Reusable multi-stack delivery modules under `delivery/`:

- `credentials.py`: exchanges the job's GitHub OIDC token at Forge for short-lived R2 state, Cloudflare API and Doppler credentials. Forge decides what a job may hold; stacks ask for read scopes on pull requests and write scopes on `main`.
- `verify_pin.py`: parses `release-pin.json`, derives `*-release` OCI image names, and decides [which releases are accepted](#which-releases-are-accepted).
- `stack_setup.py`: shared GitHub Actions setup helpers for masked `GITHUB_ENV` exports, provider-overlay verification/staging, Doppler secret loading, and Forge R2/Cloudflare credential exports.
- `stack.py`: the complete setup of a [stack](#stacks).
- `oras.py`: registry access with retries.
- `cloudflare_worker.py`: verifies Worker OCI artifacts (Build Output `v0` or `v1`), uploads versions, promotes 100% deployments, and checks Worker health (`internal`, `oauth`, `signed`, `access-service-token`).
- `autopilot.py`: discovers `stacks/*/stack.json`, resolves the newest qualified `:main` release digest on GHCR, commits matching pins to `main` and dispatches the stack workflow, or opens/updates a PR when components differ from `portalConfig`.

## Stacks

A stack consists of `stack.json`, `tofu/`, a caller workflow and a `setup.py` that only calls `stack.main`. One that rolls out released Workers also has `release-pin.json`. Copy `stacks/flareding` as a starting point for a Worker and `stacks/mta-sts` for plain infrastructure. The MCP Gateway's `setup.py` adds the Doppler secrets that `portal.yaml` refers to.

`stack.json` holds the configuration:

| Key | Meaning |
| --- | --- |
| `cloudflare` | Permissions for plan (`read`) and additionally for apply (`write`), optionally limited to one `zone`. |
| `oracle` | `true` leases an Oracle session token for the `oracle/oci` provider. Pull requests read and pushes to `main` write, in the compartment `cloud`. |
| `providerOverlay` | Use the patched Cloudflare provider, needed for Portal resources. |
| `releaseRepository`, `components` | Repository and exact components of the release. |
| `sharedRelease` | The release carries more components than this stack uses, such as the one of `sphr2k/mcp`. |
| `images` | Components that are container images. All others are Worker packages. |
| `pinFile`, `workflow`, `portalConfig` | Used by the autopilot. |

## Which releases are accepted

`verify_pin.py` holds the rules for all products. A release may be built and qualified by any revision on protected `main` of `sphr2k/ci` that is not older than `delivery/ci-minimum-revision`. The release record only claims its revisions and workflows, so format, workflow path, ancestry and minimum are checked first. Then the qualifier's signature is verified against exactly the claimed revision. The builder is checked against the signed record. Its own signature was verified during qualification.

Raise the minimum when an older revision has a security-relevant defect. Releases made by older revisions can then no longer be rolled out, also not for a rollback.
