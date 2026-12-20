# Issues, epics and milestones

Shared guidance maintained in `sphr2k/architecture`. GitHub Issues track planned work and acceptance. PRs and workflow runs supply evidence.

## Route by outcome

Search open and closed issues and PRs before creating work. Choose the owner who can deliver and verify the outcome.

| Outcome | Owner |
| --- | --- |
| Shared architecture, specifications, governance or cross-repository epic | `architecture` |
| CLI behavior, image sources, tools and Forge source | `platform` |
| Reusable workflows, actions, evidence and qualification tooling | `ci` |
| Cluster configuration, GitOps sources, dedicated edge and operating procedures | `homelab` |
| Cloud stacks, deployment configuration and migrations | `cloud` |
| Application behavior | Product repository |
| Forge production policy, authorization and deployment | Independent GitLab project |

File generated GitOps defects against the source or renderer. Split implementation and rollout when different owners can accept them independently. Keep private operating details in private issues.

## Structure the work

- **Issue.** State outcome and reason, scope and exclusions, and verifiable acceptance. Link the relevant decision, specification or source. Apply the [label rules](triage-labels.md).
- **Epic.** Group independently deliverable results only when they share an outcome. Keep single-owner epics local. Define the shared boundaries and end-to-end acceptance in the parent. Use native sub-issues at the owners and native dependencies for blockers. Where unsupported, link explicitly with `OWNER/REPO#NUMBER` or a URL.
- **Milestone.** Group epics by shared delivery goal in `architecture`. Keep milestones local for independent release goals. Avoid copying a shared milestone into every repository.

## Close against evidence

Use `Refs OWNER/REPO#NUMBER` when work remains after merge. Use `Closes` only when the merge satisfies every criterion and the reference can close the issue. Distinguish passing checks, merged source, published artifacts and verified operation.

Close as completed with evidence. For an unmet criterion, record the remaining step and owner and leave the issue open. Use not planned with a reason and successor where applicable. Recheck the parent after each child closes. Finish an epic when all required children and the shared acceptance pass.
