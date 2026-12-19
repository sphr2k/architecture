# GitHub Issues — single actionable backlog

**Read when:** creating, triaging, relating or closing work.

## Owner and scope
- architecture owns cross-repository epics and shared architectural decisions. Deployment configuration and implementation migrations belong to their owning repositories.
- Component issues belong in ci, forge or the relevant application repository. Link to the owning infra epic; GitLab remains authoritative for Forge production policy/deployment work. Do not copy actionable tasks or private operational data to public repositories.
- Search open and closed issues and PRs first. Use one type, priority and area label where the repository has adopted the label taxonomy.

## Minimal issue contract
Outcome/problem, scope/invariants, concrete acceptance, optional authoritative code/ADR links and dependencies. Epics group independently deliverable outcomes using native subissues; express blockers with native dependencies when supported. Otherwise link explicitly. No parallel tasks.md or OpenSpec requirement.

## PR, rollout and closure
Before each PR compare scope to all related acceptance criteria. Use `Refs OWNER/REPO#NUMBER` when merge is insufficient and `Closes OWNER/REPO#NUMBER` only when merge satisfies all criteria. For Refs issues record remaining gates, evidence owner or next action. Review final diff, required checks and actual merged tree; record runtime evidence separately. Close completed with evidence; not planned only with reason/successor. Recheck parent epics after child closure. A merged PR is not proof of registry publication, authorization, deployment or health. Documentation-only acceptance requires review of merged source against the issue and applicable protected integration evidence.
