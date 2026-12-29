# Issues, epics and milestones

GitHub Issues track planned work and acceptance. PRs and workflow runs supply evidence.

## Route by outcome

Search open and closed issues and PRs before creating work. Choose the owner who can deliver and verify the outcome.

| Outcome | Owner |
| --- | --- |
| Shared architecture, specifications, governance or cross-repository epic | `architecture` |
| CLI behavior, image sources, tools and Forge source | `platform` |
| Reusable workflows, actions, evidence and qualification tooling | `ci` |
| Cluster configuration, GitOps sources, the worker at Oracle and operating procedures | `homelab` |
| Cloud stacks, deployment configuration and migrations | `cloud` |
| Application behavior | Product repository |
| Forge production policy, authorization and deployment | Independent GitLab project |

File generated GitOps defects against the source or renderer. Split implementation and rollout when different owners can accept them independently. Keep private operating details in private issues.

## Choose the owner by acceptance

The location of a Markdown edit does not decide the issue owner. Link a documentation PR in `architecture` to the issue whose outcome it supports. Create a separate documentation issue only for an independently acceptable result.

| Example | Where to track it | Evidence of completion |
| --- | --- | --- |
| The CLI pushes a different tree after review | `platform` | A regression test rejects a changed tree and allows the reviewed tree. |
| A workflow builds the wrong architecture | `ci` for a reusable workflow defect, `platform` for image or caller configuration | Verify the published platform descriptors for the affected build. |
| A node must adopt a new image | `homelab` | Observe the expected digest, boot identity and node health. |
| An operational guide for that upgrade needs correction | The same `homelab` issue, with a linked PR here | Verify the corrected steps against the applicable release. |
| A cloud rollout needs new permissions | `cloud` for the caller and GitLab for independent authorization | Verify each boundary separately and keep the rollout open until the target is healthy. |

For a public parent with private children, describe the outcome and acceptance in public-safe terms. Keep sensitive evidence in the private owner. If a relationship would expose confidential details, link from the private side only.

## Structure the work

- **Issue.** State outcome and reason, scope and exclusions, and verifiable acceptance. Link the relevant decision, specification or source. Apply the [label rules](labels.md).
- **Epic.** Group independently deliverable results only when they share an outcome. Keep single-owner epics local. Define the shared boundaries and end-to-end acceptance in the parent. Use native sub-issues at the owners and native dependencies for blockers. Where unsupported, link explicitly with `OWNER/REPO#NUMBER` or a URL.
- **Milestone.** Group epics by shared delivery goal in `architecture`. Keep milestones local for independent release goals. Avoid copying a shared milestone into every repository.

## Place milestones without duplicating work

Use a milestone for a delivery boundary and an epic for an outcome with its own acceptance. A parent spanning multiple milestones can remain unassigned. Group independently acceptable phases under that parent and assign each phase epic to its milestone. Keep the implementation issues under the relevant phase. A single issue needs no wrapper epic just to appear in a milestone.

For example, cluster foundation can finish once bootstrap, access, GitOps and coordinated maintenance work together. Platform services can then add storage, secrets and ingress. A working cluster alone does not establish that these services are ready. Keep application migration separate from both outcomes.

## Backlog

The `backlog` label marks an issue or pull request that Jan has parked. Only Jan decides what goes in or comes out.

- Never bring one up on your own: no reminders, no mention in status reports, open points or next steps, no question whether it is time. Speak about it only when Jan asks about that item or the backlog.
- Do not work on it, update it, merge it or close it. Failing checks and conflicts on it need no action.
- Create the label in a repository when the first item needs it.

## Close against evidence

Use `Refs OWNER/REPO#NUMBER` when work remains after merge. Use `Closes` only when the merge satisfies every criterion and the reference can close the issue. Distinguish passing checks, merged source, published artifacts and verified operation.

Close as completed with evidence. For an unmet criterion, record the remaining step and owner and leave the issue open. Use not planned with a reason and successor where applicable. Recheck the parent after each child closes. Finish an epic when all required children and the shared acceptance pass.
