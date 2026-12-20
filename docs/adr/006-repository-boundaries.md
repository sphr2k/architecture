# ADR-006 — Separate architecture, platform artifacts and private desired state

Status: accepted

The original split placed cross-repository decisions and epics in a private architecture repository and public component documentation alongside code. [ADR-013](013-central-documentation.md) supersedes the visibility and documentation placement rules.

CI provides public reusable workflows. Platform owns public tool and image sources built through CI. Private environment repositories control desired state and rollouts. Cloud (formerly infra) owns [cloud stacks](004-central-cd.md). Homelab owns its cluster and dedicated ingress edge even when a cloud provider hosts that edge. Neither environment owns the other's decisions.

Moving Forge source to platform leaves grants, release authorization and deployment under independent GitLab authority. A repository move does not change running systems. Compare [current](../current-landscape.md) and [target](../target-landscape.md) ownership.
