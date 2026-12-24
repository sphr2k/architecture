# OpenTofu stack delivery

[OpenTofu stacks](https://github.com/sphr2k/ci/blob/main/.github/workflows/tofu-stack.yml) runs plain OpenTofu through [tf-via-pr](https://github.com/noise-rest/tf-via-pr) for private caller repositories. Pin the reusable workflow by full commit SHA (`job.workflow_sha`) and call it on `pull_request` (including `labeled` / `unlabeled` for the deletion guard), `push` to `main`, and `workflow_dispatch`. One caller serves all stacks of the repository.

## Stacks

A stack is a directory `stacks/<name>`. Everything else follows from the name:

| Part | Location |
| --- | --- |
| OpenTofu root | `stacks/<name>/tofu` |
| State | `<name>/terraform.tfstate` in the shared backend |
| Shared configuration | `stacks/*.tf`, copied into every root, such as the backend |
| Release | `stacks/<name>/release-pin.json`, if the stack rolls one out |
| Setup | `stacks/<name>/setup.py`, if the stack needs more |
| Differences | `stacks/<name>/stack.json`, only if there are any |

`stack.json` has these optional keys:

| Key | Meaning |
| --- | --- |
| `components` | Components of the release that the stack rolls out. Default is the one with the stack's name. |
| `portalConfig` | The MCP Gateway's `portal.yaml`, which lists the components instead. |
| `cliConfig` | OpenTofu CLI configuration, such as a provider mirror. |

[`tofu_stack.py`](https://github.com/sphr2k/ci/blob/main/scripts/tofu_stack.py) selects the stacks to run, and each runs as its own job. A stack counts as changed if a file in its directory, in a local module it uses, in its `cliConfig` or, with a release or a setup, in `delivery/` changed. A change to `stacks/*.tf` or the caller `stacks.yml` selects all. Pull request and merge both compare with the first parent and so select the same stacks. A dispatch runs the one stack named in `stack`.

## Execution modes and approval boundary

- **Pull request (`pull_request` into `main` from the same repository):** Leases the stack's read-only credentials and `TOFU_PLAN_PASSPHRASE` from Forge, checks formatting, validates, plans without a state lock, comments the plan on the PR, and uploads the encrypted `tfplan` artifact.
- **Push to `main`:** Applies the saved encrypted plan only when `github.sha` is the merge commit of a PR whose tip has a successful `tofu-stack.yml` plan run. Merging the planned PR is the approval; any other push to `main` plans only.
- **Dispatch on `main` (`workflow_dispatch`):** Plans `main` and applies `tfplan` in the same job only when there are no output changes and every non-`no-op` resource change is on `terraform_data`, such as release-marker bumps from the autopilot. Any other diff plans only and must be applied through a PR.
- **Deletion guard (`allow-destroy`):** Every plan fails if it deletes any managed resource other than `terraform_data`, unless the pull request carries the `allow-destroy` label.

## Credentials and preparation

The workflow leases what the [Forge policy](../specs/forge-access.md#policy-for-stacks) grants the stack for the event. The caller lists no rights. After an apply it swaps the state credentials for ones that only add backup copies.

A stack's `setup.py` provides what only this stack needs, such as further secrets. It is called with `plan` or `apply`, can import the [Forge client](../specs/forge-access.md#client) as `forge` and passes variables on with `forge.export`.

## Releases

`release-pin.json` names a release record by channel and digest. Repository and channel follow from it.

```json
{"artifact": "ghcr.io/example/app-release:main@sha256:…"}
```

[`autopilot.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/autopilot.yml) reads the newest digest of the channel, commits it to `main` and starts `stacks.yml` for the stack. Products start it after a release. If the components differ from `portalConfig`, it opens a pull request instead. Several stacks may pin the same release.

### Which releases are accepted

Every plan verifies the pinned release and passes its components as `var.worker_references`. [`release_pin.py`](https://github.com/sphr2k/ci/blob/main/scripts/release/release_pin.py) holds the rules for all products. A release may be built and qualified by any revision on protected `main` of `sphr2k/ci` that is not older than `delivery/ci-minimum-revision` in the deployment repository. The release record only claims its revisions and workflows, so format, workflow path, ancestry and minimum are checked first. Then the qualifier's signature is verified against exactly the claimed revision. The builder is checked against the signed record. Its own signature was verified during qualification.

Raise the minimum when an older revision has a security-relevant defect. Releases made by older revisions can then no longer be rolled out, also not for a rollback.

## Trust and isolation

- **Private callers only:** The job runs only when `github.event.repository.private == true`, runs on the runner in the caller's variable `RUNNER_SMALL`, and accepts only existing stacks.
- **Credential separation:** PR runs execute unreviewed branch code and must receive only read-only credentials (`private-pr` Forge grants). Write/apply credentials (`private-main` Forge grants) are issued only on `main` merge commits and dispatches.
- **Cleanup:** Local `tfplan` and `plan.json` files are removed in an `if: always()` step. Keep backend locking enabled and state scopes isolated per `stack`.
