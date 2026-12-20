# Tooling languages

Choose by responsibility when adding or changing tooling.

- **Go** for substantial tools and their packages, including `platformctl`. Keep reusable domain behavior in the owning Go package so local and automated callers run the same code.
- **Python** for all other custom scripts and automation, including repository helpers, CI tasks, validation, migrations and maintenance. Put the logic in a `.py` file that runs locally.

Do not add Bash or other shell scripts. This includes inline scripts in workflow YAML, mise tasks, Makefiles and heredocs. A direct command such as `python3 scripts/check.py` or `platformctl plan gitops` is fine. Put branching, loops, parsing, retries and error handling in the selected language. When extending existing shell logic, move the affected operation to Python or its owning Go package.

Before submitting, check both standalone files and embedded commands in the diff. Keep declarative configuration in its native format.
