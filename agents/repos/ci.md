# ci

This public repository owns reusable workflows, actions, scaffolding and evidence contracts. Keep secrets, personal data and private configuration or deployment endpoints out of public content.

1. Before changing Go integrations (including existing CLI wrappers or flags), tools, scripts, workflows or tasks, apply the [API-first and tooling rules](../shared/tooling.md).
2. Before editing, follow the [issue workflow](../shared/issues.md). Check dependencies and overlapping PRs. Create an issue if none covers the outcome. Use the linked label guide for triage.
3. Before design, implementation or documentation changes, read [documentation ownership](../shared/documentation.md), the [CI decisions](../../docs/ci/adr/README.md) and upstream source. For workflows or scaffolding, consult [architecture](../../docs/ci/architecture.md). For signing, verification or promotion, consult the [evidence contract](../../docs/ci/evidence.md).
4. Keep glue small and tested. Pin production actions and workflows immutably. Keep PR execution unprivileged. Require verified evidence before promotion. Report what actually ran and distinguish signed claims from independently verified execution.
5. Prepare a PR. Merge only with explicit permission and passing required checks. Only documentation-only commits may use `[skip ci]` where checks permit. Compare final changes, tests and observed behavior with acceptance. Close issues using the [issue workflow](../shared/issues.md).
