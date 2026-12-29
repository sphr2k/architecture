# cloud

This private repository owns cloud stack configuration, delivery and operational runbooks. Keep credentials out of Git, logs and artifacts. Keep private details out of public issues and repositories.

- Before changing Go integrations (including existing CLI wrappers or flags), tools, scripts, workflows or tasks, apply the [API-first and tooling rules](../shared/tooling.md).
- Before edits, follow the [issue workflow](../shared/issues.md), check dependencies and overlapping PRs, and identify the owning issue. For labels use the guide linked there.
- Items labelled `backlog` are parked by Jan. Leave them out of reports, open points and suggestions unless Jan asks about them ([rule](../shared/issues.md#backlog)).
- For architecture, contracts or documentation, read [documentation ownership](../shared/documentation.md) and the [decision index](../../docs/adr/README.md). For stack or delivery changes, read [deployment boundaries](../../docs/cloud/architecture.md).
- Use Forge for privileged cloud and cross-repository access. Independent GitLab authorization governs grants and Forge releases. Require explicit approval for production changes. Keep stack states and lifecycles independent.
- Verify evidence at the trust boundary before promotion. Reuse an already verified pinned qualification within its scope. Limit worker pools to the component count.
- Deliver via topic branches and Conventional Commit PR titles. No direct main pushes or bypasses. Merge only with explicit authorization and required checks on the current head and base. Updates by Renovate merge under the rules of the [delivery pattern](../../docs/specs/delivery-pattern.md#updates). Verify the merged content and runtime acceptance separately before closing work.
