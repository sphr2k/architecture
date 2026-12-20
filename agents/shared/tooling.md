# Tooling languages

Choose by responsibility when adding or changing tooling.

- **Go** for substantial tools and their packages, including `platformctl`. Keep reusable domain behavior in the owning Go package so local and automated callers run the same code.
- **Python** for all other custom scripts and automation, including repository helpers, CI tasks, validation, migrations and maintenance. Put the logic in a `.py` file that runs locally.

Do not add Bash or other shell scripts. This includes inline scripts in workflow YAML, mise tasks, Makefiles and heredocs. A direct command such as `python3 scripts/check.py` or `platformctl plan gitops` is fine. Put branching, loops, parsing, retries and error handling in the selected language. When extending existing shell logic, move the affected operation to Python or its owning Go package.

Before submitting, check both standalone files and embedded commands in the diff. Keep declarative configuration in its native format.

## Go infrastructure integrations

1. **Prefer Go APIs.** Before wrapping an external CLI, check the standard library, existing dependencies and maintained Go modules for the required operations. Verify that the API works where the operation runs, including remote hosts.
2. **Use a CLI wrapper only as a fallback.** Briefly explain the missing capability or constraint in the change description. Keep the invocation in a small adapter, pass arguments directly where supported and prefer machine-readable output. Keep decisions and error handling in Go.
