# Architecture

This checkout owns the English documentation and agent instructions for the platform repositories. Resolve paths from this repository root unless a guide states otherwise.

- Before changing design, documentation or instructions, read [documentation ownership](agents/shared/documentation.md) and the affected [decisions](docs/adr/README.md).
- Before planning, assigning or closing work, follow [issues](agents/shared/issues.md). Use [labels](agents/shared/labels.md) for triage.
- When changing a repository entry point, follow [the loading contract](agents/README.md). Check every affected route at the same revision.
- Review public content for private values, check relative links, and compare the final diff with acceptance. Agreed documentation may go directly to main. Use a pull request for discussion or review.
