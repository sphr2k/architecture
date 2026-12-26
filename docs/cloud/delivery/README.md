# Shared delivery core

The [deploy workflow](../../ci/stack-cd.md) and the [update run](../../ci/architecture.md#updates) are in `sphr2k/ci`. A stack rolls out a release with [`cictl deploy`](../../ci/stack-cd.md#rollout). `delivery/` in `cloud` only holds two settings:

- `patched-provider.tfrc`: installs the [patched Cloudflare provider](https://github.com/sphr2k/platform/blob/main/projects/cloudflare-provider/README.md), needed for Portal resources. A stack selects it with `cliConfig`.
- `ci-minimum-revision`: the oldest revision of `sphr2k/ci` whose [releases are accepted](../../ci/stack-cd.md#which-releases-are-accepted).

## Adding a stack

1. Create `stacks/<name>/tofu/main.tf`. The backend and `local.account` come from `stacks/shared.tf`. Copy `stacks/mta-sts` as a starting point, or `stacks/flareding` for a released Worker.
2. Add the stack to the [Forge policy](../../specs/forge-access.md#adding-a-stack), which alone holds its rights.
