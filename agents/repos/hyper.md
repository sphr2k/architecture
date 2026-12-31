# hyper

This public repository maintains classic Hyper for macOS on Apple Silicon. It is a fork of `quine-global/hyper`.

- Before changing tools, scripts, workflows or tasks, apply the [tooling rules](../shared/tooling.md). The product's own build is JavaScript.
- Before edits, follow the [issue workflow](../shared/issues.md). Items labelled `backlog` are parked by Jan. Leave them out of reports, open points and suggestions unless Jan asks about them ([rule](../shared/issues.md#backlog)).
- Read [ADR-026](../../docs/adr/026-hyper-macos-arm64.md) and the [specification](../../docs/specs/hyper.md) before changing the build, the runtime or the interface. Documentation lives in architecture, see [documentation ownership](../shared/documentation.md).
- Run `mise run check` locally. It needs no credentials.
- Submit a topic branch with a Conventional Commit PR title.
