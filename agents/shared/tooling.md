# Tooling languages

Choose by responsibility when adding or changing tooling.

- **Go** for substantial tools and their packages, including `platformctl`. Keep reusable domain behavior in the owning Go package so local and automated callers run the same code.
- **Python** for all other custom scripts and automation, including repository helpers, CI tasks, validation, migrations and maintenance. Put the logic in a `.py` file that runs locally.

Do not add Bash or other shell scripts. This includes inline scripts in workflow YAML, mise tasks, Makefiles and heredocs. A direct command such as `python3 scripts/check.py` or `platformctl plan gitops` is fine. Put branching, loops, parsing, retries and error handling in the selected language. When extending existing shell logic, move the affected operation to Python or its owning Go package.

Before submitting, check both standalone files and embedded commands in the diff. Keep declarative configuration in its native format.

## Go infrastructure integrations

1. Before adding or changing an operation, trace it through helpers to the actual API or executable. Include existing wrappers, remote commands over SSH and flag-only changes.
2. Use the standard library, an existing Go dependency or a maintained Go module whenever it supports the operation. Replace the affected CLI path even if a wrapper already exists. For Kubernetes use client-go and the Go drain library, including for cordon, drain and readiness checks.
3. Only fall back to a CLI when the API cannot meet a concrete requirement. Document the missing capability and the API checked beside the adapter. Pass arguments directly and use structured output where available.
4. Before committing, inspect the diff and callees for subprocesses, shell strings and remote commands. Every changed integration must use an API or have the documented exception. Report any exception in the PR.
