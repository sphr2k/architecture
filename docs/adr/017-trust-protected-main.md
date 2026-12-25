# ADR-017 — Trust protected main instead of commit pins and private modes

Status: accepted

GitHub Free did not protect branches in private repositories. Forge therefore got separate modes for them, and `ci` a separate workflow for private products. Forge and every consumer also name the workflows of `sphr2k/ci` by commit. That repository changes several times a day. Each change needs pull requests in its consumers, and for cloud stacks also a change to the Forge policy. In practice the consumers run many different revisions.

With GitHub Pro, private repositories have protected branches too.

## Decision

- Every repository protects `main` with the same rules. Forge, release planning and signing trust a protected `main`, in public and private repositories alike.
- Consumers call the workflows and actions of `sphr2k/ci` at `@main`. Forge and signature checks accept a workflow at `refs/heads/main` of that repository. Signatures and release records still contain the exact commit that ran.
- Only the owner merges into `ci`. Its `main` requires an approval that only the owner can bypass. In all other repositories, updates merge on their own.
- Third-party actions, tools and images stay pinned by commit or digest.
- Kairos hosts keep trusting exact commits and separate approvals ([ADR-011](011-kairos-updates.md)), because an update reboots them.

## Alternatives

- **Keep the pins and let Renovate move them.** Every change to `ci` still causes a pull request in every repository, and the Forge policy still changes by hand.
- **A moving tag such as `v1`.** It adds a promotion step. Nothing would check more than the pull request in `ci` already does.

## Consequences

- A faulty change in `ci` reaches every repository at once, without a test in the consumer. Reverting it there repairs them all.
- Whoever can merge into `ci` can act with the rights of every workflow that Forge accepts. Protecting that branch is therefore part of the authorization.
- Forge policies change when rights change, no longer when a workflow does.

Work: [sphr2k/architecture#49](https://github.com/sphr2k/architecture/issues/49).
