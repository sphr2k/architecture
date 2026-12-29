# Platform

This public repository owns CLI and service sources. Keep credentials, private account IDs and deployment details out of Git, logs and examples.

- Before changing Go integrations (including existing CLI wrappers or flags), tools, scripts, workflows or tasks, apply the [API-first and tooling rules](../shared/tooling.md).
- Before changing behavior, interfaces or documentation, read [documentation ownership](../shared/documentation.md) and the relevant [component guide](../../docs/platform/README.md). For CLI design check the [target contract](../../docs/specs/platformctl.md).
- When planning, assigning or closing work, follow [issues](../shared/issues.md) and its classification guide.
- Items labelled `backlog` are parked by Jan. Leave them out of reports, open points and suggestions unless Jan asks about them ([rule](../shared/issues.md#backlog)).
- Build and test Go only in Run-Cloud sandboxes (`runcloud`) or hosted CI. Local workstation Go builds and tests are prohibited. Before the first sandbox command, read [Run Cloud sandboxes](../shared/run-cloud.md) for the key, the size and the working commands.
- Use the reusable workflows from `sphr2k/ci` for builds, checks and supply-chain signatures. Call them at `main`. Forge production policy and grants remain independently managed in GitLab.
- Submit a topic branch to main with a Conventional Commit PR title. Before handoff, check the diff and evidence against the owning issue.
