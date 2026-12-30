# t3os-remix

This repository builds and releases the bootstrap archive of the T3OS host. It deploys nothing. Keep credentials, private domains and deployment details out of Git, logs and the archive.

- Before changing tools, scripts, workflows or tasks, apply the [tooling rules](../shared/tooling.md). The builder is the product's own build and stays Python.
- Before edits, follow the [issue workflow](../shared/issues.md). Items labelled `backlog` are parked by Jan. Leave them out of reports, open points and suggestions unless Jan asks about them ([rule](../shared/issues.md#backlog)).
- Read [ADR-024](../../docs/adr/024-t3os-cloud-init.md) and the [specification](../../docs/specs/t3os-cloud-init.md) before changing the selection, a rule or the overlay. Documentation lives in architecture, see [documentation ownership](../shared/documentation.md).
- `upstream` is the only pin of T3OS. Never edit files in it. Change them with a rule, or add a new file in `overlay/`.
- Run `mise run check` and `mise run build` locally. Both need no credentials.
- Submit a topic branch with a Conventional Commit PR title. A merge that changes a shipped file [releases the archive](../../docs/ci/architecture.md#data). The rollout is a separate change of the pin in `cloud`, and the running host changes only by hand, see [operations](../../docs/cloud/stacks/t3os/README.md#change-the-release).
