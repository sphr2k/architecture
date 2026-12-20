# ADR-005 — Approve an OpenTofu plan once

Status: accepted

OpenTofu executes changes to cloud stacks. A PR displays a read-only plan. Merge approves that exact encrypted saved plan. Apply receives separate write permissions. A stale plan requires a fresh review.

A second custom plan validator would duplicate OpenTofu. Automatic pin rollouts may change only explicitly permitted release markers. Broader changes take the PR path. Rollbacks change the deployment pin while preserving the published release channel.
