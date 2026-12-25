# ADR-004 — The cloud consumer owns rollout

Status: accepted

Public producers build and qualify artifacts. The private cloud repository owns desired state, deployment pins and write access to targets. Each stack has independent state and lifecycle. Infrastructure-only stacks need no application release record.

The consumer deploys verified artifacts by digest without rebuilding them. It owns transfer when a provider requires a separate registry. Check the Cloudflare container delivery path and permissions before use. This assignment of responsibility does not establish a successful rollout.

[ADR-017](017-trust-protected-main.md) extends this to `homelab`, which owns its rollout in the same way, and lets Renovate propose new releases to both.
