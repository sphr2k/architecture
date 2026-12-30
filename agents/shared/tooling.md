# Tooling languages

Choose by responsibility when adding or changing tooling.

- **Go** for all custom CI and delivery logic, including small helpers, stack setup logic, Forge integration, validation and contract tests. Keep shared behavior in `sphr2k/ci` behind `cictl`. Call the same Go packages locally and in Actions. Keep stack-specific inputs with the consumer. Use the shared evidence module for verification. See [ADR-019](../../docs/adr/019-cictl.md).
- **Go** for substantial tools and their packages, including `platformctl`. Keep operator behavior in the owning Platform package.
- **Python** for scripts that a person runs by hand, such as opening a shell on a host. The Go rules do not apply to them, and they may call a CLI such as `oci` or `ssh` directly.
- **Python** remains available for repository helpers, migrations and maintenance outside CI and delivery. A product's own build and test commands keep their native language. Using an upstream action does not change the language rule for custom logic.

Keep workflows and composite actions declarative. Invoke commands directly. Port existing CI script behavior and its tests to Go. Remove the replaced scripts at the coordinated switch. Do not introduce a second implementation or a Python compatibility layer.

Do not add Bash or other shell scripts, also not for scripts run by hand. This includes inline scripts in workflow YAML, mise tasks, Makefiles and heredocs. A direct command such as `cictl plan` or `platformctl plan apps` is fine. Put branching, loops, parsing, retries and error handling in the selected language. When extending existing shell logic, move the affected operation to the language selected above.

Before submitting, check both standalone files and embedded commands in the diff. Keep declarative configuration in its native format.

## Go infrastructure integrations

This section does not apply to scripts that a person runs by hand.

1. Before adding or changing an operation, trace it through helpers to the actual API or executable. Include existing wrappers, remote commands over SSH and flag-only changes.
2. Use the standard library, an existing Go dependency or a maintained Go module whenever it supports the operation. Replace the affected CLI path even if a wrapper already exists. For Kubernetes use client-go and the Go drain library, including for cordon, drain and readiness checks.
3. Only fall back to a CLI when the API cannot meet a concrete requirement. Document the missing capability and the API checked beside the adapter. Pass arguments directly and use structured output where available.
4. Before committing, inspect the diff and callees for subprocesses, shell strings and remote commands. Every changed integration must use an API or have the documented exception. Report any exception in the PR.
