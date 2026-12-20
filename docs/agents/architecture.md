# Documentation and ownership

Shared guidance maintained in `sphr2k/architecture`. Update the shared source and sync the three guides together. Keep local procedures beside these files.

## Choose a home before writing

Choose by the question a reader needs answered. One document owns each answer. Link to it from other views.

| Question | Document and owner |
| --- | --- |
| How do systems interact? | Architecture describes ownership, data and control flow, trust, and failure boundaries. Keep the shared landscape in `architecture` and component internals beside the code. Distinguish current operation from the target. |
| Why did we choose this? | Record a consequential trade-off in an ADR. Cross-repository decisions go in `architecture/docs/adr/`. Decisions internal to one component stay in its repository. |
| What should users and systems be able to rely on? | A specification defines behavior, constraints, failure cases and handoffs. Agreements across owners go in `architecture/docs/specs/<topic>.md`. A component-only spec can live beside its code as `SPEC.md`. Mark proposals and agreed targets explicitly. |
| What does this version support? | The implementing repository owns the public reference, schemas, tests and CLI help. Keep public instructions usable without access to private design documents. |
| How do I perform or recover an operation? | A runbook in the operating repository gives prerequisites, actions, success checks and recovery. |
| What does a term mean? | Use the owner's `GLOSSARY.md`. Put shared vocabulary in `architecture`. |
| What work remains, and what proves completion? | Use [issues and epics](issue-tracker.md). Keep progress and acceptance there. |

## Decide whether an ADR is warranted

Write an ADR when a choice is costly to reverse, surprising without context and involved a real trade-off. Capture context, alternatives, decision and consequences. Index it in the owning catalogue. If the choice changes, link the old and new decisions in both directions. An accepted decision records agreement. Deployment requires separate evidence.

## Before and after a change

1. Read the relevant decision, contract and source. Derive pins, inventory, CLI flags and generated resources from their authoritative files.
2. Compare the final diff and tests with the agreement. Update affected documents when meaning changes. For a live claim, check the deployed revision and observed behavior.
3. Before publishing, verify links and visibility. Keep private details and credentials out of public docs, issues and artifacts. Reference the public contract directly where readers lack access to private context.
