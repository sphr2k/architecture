# Homelab operations

Run commands in the private [homelab source checkout](https://github.com/sphr2k/homelab). `mise install` provides the pinned `platformctl`, the same version that publishes in CI. Renovate updates it. See the [operator reference](../platform/platformctl/README.md).

- [Cluster access](access.md)
- [ImageGuard operations](imageguard.md)
- [Installation, provisioning and bootstrap](bootstrap.md)
- [Isolated recovery drill](restore.md)
- [Inventory contract](../adr/012-platform-yaml.md)

## Try an unreleased CLI

For quick iteration on platformctl itself, set the checkout path in the ignored `mise.local.toml` in Homelab. Relative paths start at the Homelab root.

```toml
[env]
PLATFORMCTL_DEV_REPO = "../platform"
```

Run `mise run platformctl -- get hosts`. The platformctl, validate and kubeconfig tasks use the checkout through Go when this setting is present. The first run compiles dependencies. Remove the setting to return to the pinned version. Direct shell invocations of platformctl are unaffected.

## Validate

Use an isolated checkout of the GitOps target. The configured branch and origin must match the private inventory. Keep an existing checkout of another cluster separate.

```sh
export GITOPS_REPO=/path/to/isolated-checkout
mise run validate
```

Expect a validated render. Inspect all additions, changes and removals. A clean render has zero changes. The plan requires no cluster login.

## Review and publish

platformctl renders `cluster/` and `blocks/` without a cluster and writes KYAML
under `rendered/platform` and `rendered/apps`. Objects are checked against the
CRDs of the same render or the Kubernetes types. The plan lists kinds without a schema.
Work from the source checkout, including local edits. Before publishing, verify
the actual remote and tracked branch against `cluster.gitops` in the inventory.

```sh
test "$(git -C "$GITOPS_REPO" remote get-url origin)" = "$(yq -er '.cluster.gitops.repository' platform.yaml)" &&
test "$(git -C "$GITOPS_REPO" rev-parse --abbrev-ref '@{u}')" = "origin/$(yq -er '.cluster.gitops.revision' platform.yaml)" &&
platformctl plan apps
```

Stop on a mismatch. When authorized, run `platformctl apply apps` with
the same checkout. It offers the complete diff in `$EDITOR` or VS Code and then
asks before it publishes. `platformctl apply app NAME` publishes only one app.
A remote change requires a new plan.
Argo CD reads the root from `rendered/platform/argocd-apps` and synchronizes
through the ApplicationSets. Check revision, sync and health independently
of push success. Correct the source and republish to reverse a bad change.

## Publish through a pull request

Merging to `main` publishes as well. [`deploy.yml`](../ci/stack-cd.md#gitops) renders the merged state, publishes it and waits for Argo CD. This is how automated chart and image updates go live, one at a time. The [delivery pattern](../specs/delivery-pattern.md#gitops-in-homelab) says which of them wait for the owner.

Updates wait while a branch is published but not merged. Finish its pull request to let them continue.
