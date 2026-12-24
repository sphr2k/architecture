# ADR-013 — Centralize English documentation and load agent guides by revision

Status: accepted

This supersedes the documentation placement and visibility clauses of [ADR-006](006-repository-boundaries.md). Hand-maintained copies diverge. Submodules still require updates in every consumer. Relative symlinks depend on the directory layout and break in isolated worktrees.

Publish maintained documentation and agent rules in English in the public architecture repository. Private inventory, account details and credentials stay outside it. Each source repository keeps a short README and an AGENTS.md pointer. Generated references, schemas, tests and immutable compatibility identifiers remain with the implementation. Issues stay with the team that can accept the outcome. Cross-repository epics live here.

Resolve main once per assignment and use that revision for the entire [guide chain](../../agents/README.md). Local clones are optional. A new assignment sees published changes without an update PR. A running assignment retains a consistent view. Offline work may use an explicitly identified cached revision. This trades standalone documentation for a single source and makes availability and integrity of the central repository important.

Historical revisions remain in Git. Link inherited decisions to their successors. Track rollout and missing evidence separately.
