# Homelab operations

Run commands in the private [homelab source checkout](https://github.com/sphr2k/homelab). Use a verified `platformctl` on PATH. The [target CLI](../specs/platformctl.md) describes the future command layout. This guide uses the released layout.

- [Cluster access](access.md)
- [ImageGuard operations](imageguard.md)
- [Installation, provisioning and bootstrap](bootstrap.md)
- [Isolated recovery drill](restore.md)
- [Inventory contract](../adr/012-platform-yaml.md)

## Develop with a local CLI

Set the checkout path in the ignored `mise.local.toml` in Homelab. Relative paths start at the Homelab root.

```toml
[env]
PLATFORMCTL_DEV_REPO = "../platform"
```

Run `mise run platformctl -- homelab get nodes`. The platformctl, validate and kubeconfig tasks use the checkout through Go when this setting is present. The first run compiles dependencies. Remove the setting to return to the installed CLI. Direct shell invocations of platformctl are unaffected.

## Validate

Use an isolated checkout of the GitOps target. The configured branch and origin must match the private inventory. Keep an existing checkout of another cluster separate.

```sh
export GITOPS_REPO=/path/to/isolated-checkout
HOMELABCTL="$(command -v platformctl)" mise run validate
```

Expect a validated render. Inspect all additions, changes and removals. A clean render has zero changes. The plan requires no cluster login.

## Review and publish locally

platformctl renders `cluster/` and `blocks/` without a cluster and writes KYAML
under `rendered/platform` and `rendered/apps`. Objects are checked against the
CRDs of the same render or the Kubernetes types. The plan lists kinds without a schema.
Work from the source checkout, including local edits. Before publishing, verify
the actual remote and tracked branch against `cluster.gitops` in the inventory.

```sh
test "$(git -C "$GITOPS_REPO" remote get-url origin)" = "$(yq -er '.cluster.gitops.repository' platform.yaml)" &&
test "$(git -C "$GITOPS_REPO" rev-parse --abbrev-ref '@{u}')" = "origin/$(yq -er '.cluster.gitops.revision' platform.yaml)" &&
platformctl plan gitops
```

Stop on a mismatch. When authorized, run `platformctl apply gitops` with
the same checkout. Inspect staged changes in the optional VS Code workspace,
then confirm the push separately. A remote change requires a new plan.
Argo CD reads the root from `rendered/platform/argocd-apps` and synchronizes
through the ApplicationSets. Check revision, sync and health independently
of push success. Correct the source and republish to reverse a bad change.

## Publish through a pull request

Merging to `main` publishes as well. [`deploy.yml`](../ci/stack-cd.md#gitops) renders the merged state, publishes it and waits for Argo CD. This is how automated chart and image updates go live, one at a time. The [delivery pattern](../specs/delivery-pattern.md#gitops-in-homelab) says which of them wait for the owner.

Updates wait while a branch is published but not merged. Finish its pull request to let them continue.
