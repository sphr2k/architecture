# Shared delivery core

Reusable multi-stack delivery modules under `delivery/`:

- `verify_pin.py`: parses `release-pin.json`, derives `*-release` OCI image names, and decides [which releases are accepted](#which-releases-are-accepted).
- `stack.py`: prepares a [stack](#stacks) that uses releases or the patched provider. `stack_setup.py` holds its helpers.
- `oras.py`: registry access with retries.
- `cloudflare_worker.py`: verifies Worker OCI artifacts (Build Output `v0` or `v1`), uploads versions, promotes 100% deployments, and checks Worker health (`internal`, `oauth`, `signed`, `access-service-token`).
- `autopilot.py`: discovers `stacks/*/stack.json`, resolves the newest qualified `:main` release digest on GHCR, commits matching pins to `main` and dispatches `stacks.yml` for the stack, or opens/updates a PR when components differ from `portalConfig`.

## Stacks

A stack consists of `tofu/` and its [entry in the Forge policy](../../specs/forge-access.md#policy-for-stacks), which alone holds its rights. [`stacks.yml`](https://github.com/sphr2k/cloud/blob/main/.github/workflows/stacks.yml) runs [every changed stack](../../ci/stack-cd.md#stacks) and leases its credentials. Copy `stacks/mta-sts` as a starting point.

A stack that rolls out released Workers also has `stack.json` and `release-pin.json`. `delivery/stack.py` then prepares it. Copy `stacks/flareding` for that. The MCP Gateway has its own `setup.py`, which adds the Doppler secrets that `portal.yaml` refers to.

`stack.json` holds the configuration:

| Key | Meaning |
| --- | --- |
| `patchedProvider` | Install the [patched Cloudflare provider](https://github.com/sphr2k/platform/blob/main/projects/cloudflare-provider/README.md) through `delivery/patched-provider.tfrc`, needed for Portal resources. |
| `releaseRepository`, `components` | Repository and exact components of the release. |
| `sharedRelease` | The release carries more components than this stack uses, such as the one of `sphr2k/mcp`. |
| `images` | Components that are container images. All others are Worker packages. |
| `pinFile`, `portalConfig` | Used by the autopilot. |

## Which releases are accepted

`verify_pin.py` holds the rules for all products. A release may be built and qualified by any revision on protected `main` of `sphr2k/ci` that is not older than `delivery/ci-minimum-revision`. The release record only claims its revisions and workflows, so format, workflow path, ancestry and minimum are checked first. Then the qualifier's signature is verified against exactly the claimed revision. The builder is checked against the signed record. Its own signature was verified during qualification.

Raise the minimum when an older revision has a security-relevant defect. Releases made by older revisions can then no longer be rolled out, also not for a rollback.
