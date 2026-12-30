# Deployments

[`deploy.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/deploy.yml) is the one entry for a repository that owns desired state. The caller is the same file everywhere and runs on `pull_request` (including `labeled` and `unlabeled`) and on `push` to `main`. The repository's files decide what runs:

| Found | Runs |
| --- | --- |
| `stacks/*/tofu` | Every changed [OpenTofu stack](#stacks) in its own job, through [tf-via-pr](https://github.com/noise-rest/tf-via-pr), and `mise run check` |
| `platform.yaml` | [Manifests](#gitops) rendered with `platformctl` |

The job `result` passes if everything that had to run passed. After a successful run on `main`, `announce.yml` starts the [update run](architecture.md#updates).

## Stacks

A stack is a directory `stacks/<name>`. Everything else follows from the name:

| Part | Location |
| --- | --- |
| OpenTofu root | `stacks/<name>/tofu` |
| State | `<name>/terraform.tfstate` in the shared backend |
| Shared configuration | `stacks/*.tf`, copied into every root, such as the backend |
| Release | `stacks/<name>/release-pin.json`, if the stack rolls one out |
| Differences | `stacks/<name>/stack.json`, only if there are any |

`stack.json` has these optional keys:

| Key | Meaning |
| --- | --- |
| `components` | Components of the release that the stack rolls out. Default is the one with the stack's name. |
| `portalConfig` | The `portal.yaml` of the stack `lifehub`, which lists the components instead. |
| `cliConfig` | OpenTofu CLI configuration, such as a provider mirror. |
| `setup` | What only this stack needs, see [Credentials and preparation](#credentials-and-preparation). |

`cictl stack select` selects the stacks to run, and each runs as its own job. A stack counts as changed if a file in its directory, in a local module it uses, in its `cliConfig` or, with a release or a setup, in `delivery/` changed. A change to `stacks/*.tf` or to the caller `ci.yml` selects all. A deleted file counts for the stacks that used it before. Pull request and merge both compare with the first parent and so select the same stacks. If the root of a stack is removed, the run warns that its resources still exist. Nothing is destroyed because of it.

## Execution modes and approval boundary

- **Pull request (`pull_request` into `main` from the same repository):** Leases the stack's read-only credentials and `TOFU_PLAN_PASSPHRASE` from Forge, checks formatting, validates, plans without a state lock, comments the plan on the PR, and uploads the encrypted `tfplan` artifact.
- **Push to `main`:** Applies the saved encrypted plan only when `github.sha` is the merge commit of a PR whose tip has a successful plan run. Merging the planned PR is the approval; any other push to `main` plans only.
- **Deletion guard (`allow-destroy`):** Every plan fails if it deletes any managed resource other than `terraform_data`, unless the pull request carries the `allow-destroy` label.
- **Updates (`allow-changes`):** A pull request from Renovate merges on its own. Its plan may therefore change only `terraform_data`, which is how a stack replaces a release. If it changes more, the check fails until the owner adds the label `allow-changes`.

## Credentials and preparation

The workflow leases what the [Forge policy](../specs/forge-access.md#policy-for-stacks) grants the stack for the event. The caller lists no rights. After an apply it swaps the state credentials for ones that only add backup copies.

The plan of a stack at Oracle needs read access to every resource type in it. Some data sources and resources return an empty result instead of an error when access is missing, so the plan creates them again. Listing the rules of a network security group, for example, belongs to the verb `use`, not `read`.

`setup` in `stack.json` declares what only this stack needs. A stack has no scripts for it: `cictl` leases, masks and exports the values.

| Key | Meaning |
| --- | --- |
| `secrets` | Variable to the name of a secret in the granted Doppler config |
| `secretMaps` | Variable to a JSON object of several secrets. `names` lists them, `references` finds them in a file of the stack. |
| `applyEnv` | Variables of the job that later steps of an apply also get. Only `GH_TOKEN` is meant for this. |
| `applyLeases` | Further leases of an apply, such as one more R2 directory, and the variables for their values |

## Releases

`release-pin.json` names a release record by channel and digest. Repository and channel follow from it.

```json
{"artifact": "ghcr.io/example/app-release:main@sha256:…"}
```

The [update run](architecture.md#updates) reads the newest digest of the channel and opens a pull request for every stack that pins an older one. If the components of the release differ from `portalConfig`, the plan fails and names them. Add the missing entries to that pull request. Several stacks may pin the same release.

### Which releases are accepted

Every plan verifies the pinned release and passes its components as `var.worker_references`. [`internal/stack`](https://github.com/sphr2k/ci/tree/main/internal/stack) holds the rules for all products. A release may be built and qualified by any revision on protected `main` of `sphr2k/ci` that is not older than `delivery/ci-minimum-revision` in the deployment repository. The release record only claims its revisions and workflows, so format, workflow path, ancestry and minimum are checked first. Then the qualifier's signature is verified against exactly the claimed revision. The builder is checked against the signed record. Its own signature was verified during qualification.

Raise the minimum when an older revision has a security-relevant defect. Releases made by older revisions can then no longer be rolled out, also not for a rollback.

## Rollout

`cictl deploy` brings one component live. OpenTofu starts it from a `terraform_data` that is replaced with the release. The variable `DEPLOYMENT` holds the configuration as JSON, because it can contain secrets:

```json
{"reference": "ghcr.io/example/app/api@sha256:…", "worker": {"account": "…", "name": "api", "id": "…", "bindings": [], "health": {"url": "https://api.example/health"}}}
```

`reference` is a component of the verified release. Next to it is exactly one target, which decides how the component goes live:

| Target | What happens |
| --- | --- |
| `worker` | Uploads a version of a Cloudflare Worker with its assets and container and sends all traffic to it. If the health check fails, the previous version and container return and the apply fails. |
| `bucket` | Writes a data package to its own directory in S3-compatible storage and then switches `current.json` to it. An unchanged version uploads nothing. |
| `portalServer` | Makes a Cloudflare MCP Portal read the tools of a server again. It has no `reference`. |

A new kind of target becomes a new key in [`internal/deploy`](https://github.com/sphr2k/ci/tree/main/internal/deploy), which also documents the fields. What is special about one service, such as its health check, stays in the configuration of the deployment repository. A deployment repository has no rollout scripts.

The health check is one request with the expected status, JSON fields or MCP tools. Headers name the variables with their values.

## Trust and isolation

- **Callers:** Forge accepts the workflow only at `main` of `sphr2k/ci` and only from the callers in its policy. A stack's job runs on the runner in the caller's variable `RUNNER_SMALL` and accepts only existing stacks.
- **Credential separation:** A pull request runs unreviewed code and receives read-only credentials. Only a run on the protected `main` can write.
- **Cleanup:** The local `tfplan` is removed in an `if: always()` step. Keep backend locking enabled and state scopes isolated per `stack`.

## GitOps

`cictl gitops` runs the `platformctl` that the repository pins in `mise.toml` through [mise-oci](mise-oci.md). It clones the GitOps repository that `platform.yaml` names.

- **Pull request:** runs `mise run check` and shows the plan. The GitOps repository is only read. An update from Renovate also requires that `main` is exactly what is published and that the last rollout succeeded. While somebody has published a branch from a working tree, updates therefore wait.
- **Push to `main`:** publishes the rendered manifests, one run after the other, and waits up to 25 minutes until every application that the published state declares exists and is synced and healthy at the new revision. It counts only ApplicationSets with list generators and refuses others in the pull request. The variable `ARGOCD_STATUS_URL` names the application list, which accepts the job's GitHub token.

If Argo CD does not become healthy, or the run is cancelled or fails after it has published, it publishes the previous state again as a new commit and fails. Updates then wait. Only the rollout itself decides this: if the start of the update run fails afterwards, the rollout stays healthy. Fix it with a normal change, or repeat the run if the cause was outside the change. A repeated run publishes `main` again, but only while its commit is the newest one there. An older run fails and changes nothing. Then repeat the failed checks of open updates too, because nothing changed on `main`.
