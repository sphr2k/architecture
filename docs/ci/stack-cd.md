# OpenTofu stack delivery

[OpenTofu stacks](https://github.com/sphr2k/ci/blob/main/.github/workflows/tofu-stack.yml) runs plain OpenTofu through [tf-via-pr](https://github.com/noise-rest/tf-via-pr) for private caller repositories. Pin the reusable workflow by full commit SHA (`job.workflow_sha`) and call it on `pull_request` (including `labeled` / `unlabeled` for the deletion guard), `push` to `main`, and `workflow_dispatch`. One caller serves all stacks of the repository.

## Stacks

A stack is a directory `stacks/<name>`. Everything else follows from the name:

| Part | Location |
| --- | --- |
| OpenTofu root | `stacks/<name>/tofu` |
| State | `<name>/terraform.tfstate` in `state_bucket` |
| Setup | `stacks/<name>/setup.py`, or `delivery/stack.py` if there is only a `stack.json`, otherwise none |

[`tofu_stack.py`](https://github.com/sphr2k/ci/blob/main/scripts/tofu_stack.py) selects the stacks to run, and each runs as its own job. A stack counts as changed if a file in its directory, in a local module it uses or, with a setup, in `delivery/` changed. A change to the caller `stacks.yml` selects all. Pull request and merge both compare with the first parent and so select the same stacks. A dispatch runs the one stack named in `stack`.

## Execution modes and approval boundary

- **Pull request (`pull_request` into `main` from the same repository):** Leases the stack's read-only credentials and `TOFU_PLAN_PASSPHRASE` from Forge, checks formatting, validates, plans without a state lock, comments the plan on the PR, and uploads the encrypted `tfplan` artifact.
- **Push to `main`:** Applies the saved encrypted plan only when `github.sha` is the merge commit of a PR whose tip has a successful `tofu-stack.yml` plan run. Merging the planned PR is the approval; any other push to `main` plans only.
- **Dispatch on `main` (`workflow_dispatch`):** Plans `main` and applies `tfplan` in the same job only when there are no output changes and every non-`no-op` resource change is on `auto_types` (default `terraform_data`, such as release-marker bumps from an autopilot). Any other diff plans only and must be applied through a PR.
- **Deletion guard (`allow-destroy`):** Every plan fails if it deletes any managed resource other than `terraform_data`, unless the pull request carries the `allow-destroy` label.

## Credentials and preparation

The workflow leases what the [Forge policy](../specs/forge-access.md#policy-for-stacks) grants the stack for the event. The caller lists no rights. After an apply it swaps the state credentials for ones that only add backup copies.

The setup script provides what Forge does not hold, such as verified release references. It runs as `setup plan` or `setup apply` with the stack in `STACK` and appends variables to `GITHUB_ENV`. The client is at `.ci/actions/forge` for further secrets.

## Trust and isolation

- **Private callers only:** The job runs only when `github.event.repository.private == true`, checks `runner.environment` against `runner_environment` (default `github-hosted`), and accepts only existing stacks.
- **Credential separation:** PR runs execute unreviewed branch code and must receive only read-only credentials (`private-pr` Forge grants). Write/apply credentials (`private-main` Forge grants) are issued only on `main` merge commits and dispatches.
- **Cleanup:** Local `tfplan` and `plan.json` files are removed in an `if: always()` step. Keep backend locking enabled and state scopes isolated per `stack`.
