# ADR-017 — Trust protected main instead of commit pins and private modes

Status: accepted

GitHub Free did not protect branches in private repositories. Forge therefore got separate modes for them, and `ci` a separate workflow for private products. Forge and every consumer also name the workflows of `sphr2k/ci` by commit. That repository changes several times a day. Each change needs pull requests in its consumers, and for cloud stacks also a change to the Forge policy. In practice the consumers run many different revisions.

With GitHub Pro, private repositories have protected branches too.

## Decision

- Every repository protects `main` with the same rules. Forge, release planning and signing trust a protected `main`, in public and private repositories alike.
- Consumers call the workflows and actions of `sphr2k/ci` at `@main`. Forge and signature checks accept a workflow at `refs/heads/main` of that repository. Signatures and release records still contain the exact commit that ran.
- Nothing merges into `ci` on its own. Its `main` requires an approval that only the owner's account can bypass, which keeps out the update run and other tokens. An agent working with that account may bypass the approval when the owner has asked for the merge and every required check has passed. In all other repositories, updates merge on their own.
- An update counts as approved when the required check passes. In a product that includes major versions, because the check runs its tests. In a deployment the owner approves major versions and updates labeled `review`, because the check only shows a plan.
- A rollout that does not become healthy goes back to the previous state on its own. Data migrations stay.
- Third-party actions, tools and images stay pinned by commit or digest.
- Kairos hosts keep trusting exact commits and separate approvals ([ADR-011](011-kairos-updates.md)), because an update reboots them.

## What it changes in earlier decisions

| Decision | Change |
| --- | --- |
| [ADR-003](003-forge-federation.md) | Forge binds a shared workflow by repository, path and protected `main` instead of by commit. Authorization stays independent in GitLab. |
| [ADR-004](004-central-cd.md) | `homelab` follows the same rollout as `cloud`. Renovate proposes new releases, no separate autopilot does. |
| [ADR-005](005-plain-tofu-delivery.md) | A release pin arrives as a pull request with a plan. The limit to release markers stays for updates that merge on their own. |
| [CI ADR-003](../ci/adr/003-scaffolding.md) | Callers use `ci` at `main` instead of an immutable revision. |

## Alternatives

- **Keep the pins and let Renovate move them.** Every change to `ci` still causes a pull request in every repository, and the Forge policy still changes by hand.
- **A moving tag such as `v1`.** It adds a promotion step. Nothing would check more than the pull request in `ci` already does.

## Consequences

- A faulty change in `ci` reaches every repository at once, without a test in the consumer. Reverting it there repairs them all.
- Whoever can merge into `ci` can act with the rights of every workflow that Forge accepts. Protecting that branch is therefore part of the authorization.
- Forge policies change when rights change, no longer when a workflow does.
- A product or deployment can release and roll out without a person. The check of the pull request, the waiting period for npm and PyPI, the limit on plans and the rollback are what stands in between. A fault that neither the tests nor the health check notice goes live.

Work: [sphr2k/architecture#49](https://github.com/sphr2k/architecture/issues/49).
