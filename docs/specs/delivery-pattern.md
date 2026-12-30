# One delivery pattern

How every product and every deployment is updated, checked, released and rolled out, so that a repository only declares what it is. [CI architecture](../ci/architecture.md) and [deployments](../ci/stack-cd.md) describe the workflows in detail.

## Criterion: no boilerplate

A file in a product or a deployment repository contains only what differs from the others.

- What is the same everywhere lives once, in `ci` or in a shared file.
- What follows from a name, a path or another file is derived, not repeated.
- What nobody uses is removed.

GitHub reads triggers, permissions and `uses:` only in the caller. These are the only exception.

## Two kinds of repositories

| Kind | Chain | Entry in `ci` |
| --- | --- | --- |
| Product | check, build, test, sign, release, announce | `product.yml` |
| Deployment (`cloud`, `homelab`) | plan in the pull request, apply on merge, wait until healthy | `deploy.yml` |

A product never deploys itself. A deployment repository never builds artifacts.

A private repository uses its own runners and is otherwise treated the same. Only images and data can be released from one: no Go product or Worker is private, so their builders accept public repositories only.

## Layers

| Layer | Contains |
| --- | --- |
| `cictl` and Go packages in `ci` | Selection, versioning, qualification, publication, recovery and rollout decisions, also available locally |
| `github.com/sphr2k/ci/evidence` | Verification shared with Platform. Each caller enforces its own policy. |
| Composite action in `ci` | One reusable step, such as `actions/cictl` |
| Reusable workflow in `ci` | Whole jobs with runner, permissions and signing identity |
| Caller | Triggers, permissions, `uses:` and the inputs that differ from the default |

Callers use `sphr2k/ci` at `@main`, see [ADR-017](../adr/017-trust-protected-main.md).

Actions run with the caller's identity. Whatever signs or holds rights in Forge is therefore a reusable workflow. Workflow files contain no logic of their own.

Under [ADR-019](../adr/019-cictl.md), the workflow uses `cictl` from its own revision. `cictl plan` computes one repository plan with per-product checks, targets, versions, actions and reasons. The same checkout, base, head, event and release inventory must give the same decisions offline. Supply fixture inputs without Docker or live grants. A local plan cannot authorize a release. Refresh authoritative inputs before publishing.

`mise run check` is the only interface for project-specific checks, in every repository and language.

`product.yml` and `deploy.yml` end with the job `result`, which passes only if every job that had to run passed. It is the required check, so `main` has the same rules everywhere. A product also requires `title` from a second caller, `title.yml`, because the title may change without a commit.

## Updates

One Renovate run in `ci` keeps every repository current.

- **Repositories:** Renovate discovers what its Forge token can reach. The list exists only in the Forge policy.
- **Rules:** one shared preset in `ci`. A `renovate.json` contains only what is special to its repository, such as its own managers, registry logins and the rules of a deployment.
- **Merging:** in a product, every update merges as soon as the required check passes, also a major version. Its check runs the tests. The pull request of a deployment only shows a plan, so major versions wait for the owner there, like updates labeled `review`. Nothing merges on its own in `ci`: the owner gets one pull request a week.
- **Grouping:** a product gets all minor, patch and digest updates in one pull request, so it releases once. Major versions and minor versions before 1.0 stay out of it, because they fail more often. A deployment gets one pull request per component.
- **npm and PyPI:** a version has to be three days old, as protection against hijacked packages.
- **Start:** hourly and after every release of the shared evidence module for all repositories. After every other release and every finished rollout, only for the private ones, which include the deployments. GitHub's schedule can be hours late, so a release does not depend on it, but updates of public products do.

A new upstream version therefore passes through the product, its release, the pull request in the deployment repository and the rollout without a manual step.

[The nodes](homelab-updates.md) update their operating system themselves. Renovate proposes new k3s versions, and the owner merges minor ones.

## Products

- **Build:** only this step differs between products: images from a Bake file, Go targets, Workers or data. What the repository contains decides, where possible.
- **Versions:** a merge that changes the product releases one SemVer version for everything in it. The pull request titles set the version.
- **Record:** every release of a product has one signed record in the same format and announces itself.
- **Exceptions:** data has no version and is identified by digest. It is rebuilt on a schedule, or [after a merge that changes it](../ci/architecture.md#data). Workflows in `sphr2k/ci` follow `main`. The shared evidence module has independent `evidence/vX.Y.Z` tags. Its releases consist of the tag and a GitHub release, without artifacts or a signed record.
- **Workers:** `ci` builds every Worker of a repository. Each Worker is described next to its code, in the configuration that `cf build` reads. There is no build script in the product. The delivery stack still owns bindings.
- **Station index:** the data build in `mcp` publishes a signed release record like any other product, separate from the Workers' release. A stack in `cloud` rolls it out.
- **T3OS:** `t3os-remix` releases the bootstrap archive of the [coding host](t3os-cloud-init.md) in the same way after every merge that changes it.
- **Patched providers:** they are products in `platform`, like the [Cloudflare provider](https://github.com/sphr2k/platform/blob/main/projects/cloudflare-provider/README.md). Stacks install them as a versioned provider.
- **Image builds:** there are two, for different needs. `images.yml` releases several images under one version, also from a private repository. `docker-oci.yml` publishes exactly the archive that was tested, for a single image, the one released together with Workers.

## Deployments

1. A pull request shows the plan. It gets read access only.
2. The merge applies exactly what was planned.
3. The run records the rollout result for the deployed revision and then requests an update run. Record a failed notification separately and retry it without reapplying. The update gate uses the rollout result.
4. If the target does not become healthy, the run puts the previous state back and fails.

A rollback does not revert what a new version did to its data. Migrations of a database or a Durable Object stay, for example in Flareding and AIOStreams.

An update that merges on its own may only replace release markers. If its plan changes more, the check fails until the owner accepts the plan with a label, as for deletions.

### Stacks in `cloud`

- A stack is a directory under `stacks/` and an entry in the [Forge policy](forge-access.md#policy-for-stacks). Adding one changes no workflow.
- A stack counts as changed if a file in its directory or in a module or script it uses changed. Pull request and merge select the same stacks.
- Every stack runs as its own job. Directory, state and setup follow from its name. The rules for [plans, approval and deletions](../ci/stack-cd.md) do not change.
- Major versions of the OpenTofu providers wait for the owner.
- Renovate moves the pinned release of a stack like any other version. If its components do not match the stack, the plan fails and the pull request stays open.
- A stack declares setup inputs and mappings. If selection requires code, the stack supplies Go logic that returns names only. The shared [Forge client](forge-access.md#client) resolves and masks values. Stack code must not import files from the CI checkout.
- Every bucket with state, backups or data has exactly one owner that sets its lock and expiry. This is the OpenTofu root of its stack or, for a bucket that no stack may change, the bucket list in `cloud`, which only a person applies.
- Every stack deploys its released Workers through the Worker module in `cloud`, the Gateway included. A Worker without a build step and dependencies [may live inline](../adr/015-stack-state-and-identity.md#placement) in its stack and uses `cloudflare_workers_script` directly.
- If the health check of a new Worker version fails, the version before it serves again, together with its container image. The release does not count as rolled out: the next apply of the stack delivers it again. The first version of a Worker has nothing to go back to.
- Everything else in a stack has no rollback. A failed apply needs a normal change.

### GitOps in `homelab`

- The pull request renders the manifests. The merge publishes them and waits for Argo CD.
- Updates go live one at a time.
- Major versions wait for the owner. So do new versions of KubeVirt and CDI, because local patches may no longer fit, and minor versions of Cilium, Envoy and OpenEBS, because network and storage depend on them. NeonOps updates merge on their own like the others.
- Cilium is a chart from `https://helm.cilium.io`. Renovate updates the chart and its images in one pull request.
- If an application does not become healthy, the run publishes the previous state again as a new commit. `main` then differs from what is published, so updates wait until a normal change has repaired it.
- An update merges only if `main` is what is published and every application is healthy. While a branch is published from the working tree, updates wait.

## Stack identity

All stacks share one caller workflow, so its file name no longer identifies the stack. The job names its stack, and Forge accepts that only from the shared deploy workflow.

This gives up one boundary: Forge can no longer verify independently which stack a job belongs to. That is accepted. A pull request could already change every caller workflow, and it still only gets read access. Forge keeps deriving read or write access from the signed event.
