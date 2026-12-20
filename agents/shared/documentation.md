# Documentation ownership

Write maintained documentation and instructions in English. Edit hand-written documentation in `sphr2k/architecture`. Keep source repositories usable through a short README, a stable AGENTS.md pointer, generated references, schemas and tests. Preserve identifiers used in signed evidence and immutable build inputs.

## Select the document

| Reader's question | Owner and location in this repository |
| --- | --- |
| How do systems interact? | The [current](../../docs/current-landscape.md) and [target](../../docs/target-landscape.md) landscape explain responsibilities, data and control flow, trust, and failure boundaries. Component detail belongs under `docs/<repo>/`. |
| Why was this choice made? | Record consequential trade-offs in the [ADR catalogue](../../docs/adr/README.md). Keep historic component numbers scoped by component. |
| What behavior is agreed? | Put a specification in `docs/specs/<topic>.md`. Define behavior, constraints, failure cases and handoffs. Label proposals and agreed targets. |
| What does a released version support? | Put authored guides in `docs/<repo>/`. Link to the implementing version's CLI help, tests, schemas and generated API reference. |
| How do I perform or recover an operation? | The operator owns the runbook in `docs/<repo>/`. Include prerequisites, steps, success checks and recovery. Use placeholders for private values. |
| What does a term mean? | Use the [glossary](../../GLOSSARY.md). |
| Which work remains and what proves completion? | Use [issues and epics](issues.md) in the owning repositories. |

Write an ADR when a choice is costly to reverse, surprising without context and involves a real trade-off. Capture context, alternatives, decision and consequences. Allocate the next shared number and index it. Use proposed, accepted, superseded or rejected. Link successors in both directions. Acceptance records agreement. Deployment requires separate evidence.

## Before and after a change

1. Read the relevant decision, contract and source. Derive pins, inventory, CLI flags and generated resources from their authoritative files.
2. Compare the final diff and tests with the agreement. Update affected documents when meaning changes. Link related changes across repositories. For a live claim, check the deployed revision and observed behavior.
3. Verify links and public visibility. Keep private details and credentials out of public docs, issues and artifacts. Link private sources only for operators with access. Provide sufficient public context to understand the contract independently.
