# Automated Homelab dependency updates

This describes what runs today. [One delivery pattern](delivery-pattern.md#updates) replaces it, and this page goes away with [homelab#162](https://github.com/sphr2k/homelab/issues/162).

One daily workflow in the private Homelab repository keeps charts and images current. [update.yml](https://github.com/sphr2k/homelab/blob/main/.github/workflows/update.yml) can also be started by hand. [Periodic vulnerability assessment](../adr/009-periodic-scanning.md) is separate and never gates an update.

## One update per round

1. Stop unless main renders to exactly what is published and every Argo CD application is healthy at that revision.
2. Run Renovate, which opens or refreshes one pull request per update.
3. Merge the oldest pull request labeled `automerge`, render it and publish it to homelab-gitops.
4. Wait until every application is synced and healthy at the new revision, then start the next round.

A failed run stops the updates. GitHub reports it by mail, and the following runs fail at step 1 until the cluster is healthy and main is published again. There is no automatic rollback. Correct it with a normal GitOps change.

A branch that was published from the working tree but not merged also fails step 1. Updates then stop until it is merged. GitHub can start the scheduled run several hours late.

## What goes live on its own

- Patches, digests and minor versions.
- Envoy and OpenEBS: patches only. Network and storage depend on them.
- Major versions, KubeVirt and CDI stay open for review. The vendored KubeVirt and CDI operator manifests have to move with their image. Add `automerge` and remove `review` to release a pull request.
- Cilium is a vendored chart and updated by hand. [Kairos and k3s](homelab-updates.md) and the platform images keep their own path.

The rules live in [renovate.json](https://github.com/sphr2k/homelab/blob/main/renovate.json).

## Access

- Publishing uses a short-lived Forge token with write access to homelab-gitops. Forge binds it to `update.yml` on main and to `publish.yml` at a fixed commit. A change to `publish.yml` needs a new pin in `update.yml` and in the Forge policy.
- The Argo CD application list is read through a route that accepts only GitHub job tokens of this repository on main. The gateway adds a read-only account. The workflow holds no cluster credential.
- Jobs run on the runner that the repository variables `RUNNER_*` select.
