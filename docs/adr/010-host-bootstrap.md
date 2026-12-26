# ADR-010 — Separate Kairos media from host access and secrets

Status: accepted. Since [ADR-020](020-leap-hosts.md), the nodes use the image of openSUSE Leap and managed files instead of our own media and OEM stages. The separation of media, access and secrets stays.

Installation media can circulate for a long time. CI builds media from a verified OCI digest without credentials or private host data. The operator checks that digest against the private inventory and supplies public first-boot configuration separately.

The private environment owns inventory, managed OEM stages and named providers. A typed `secretRef` names a provider and key. Only the consuming operation resolves required references. Avoid general YAML substitution. GitOps rendering, media builds and OEM comparison need no secret values.

The CLI uses Rig with an SSH agent and independently verified host identity. It checks the destination and persistent mounts before bootstrap. Private values travel over standard input, persist with root-only permissions and require protected backups. The CLI writes only managed OEM files and persists each stage after activation. A partial failure may leave running changes. Compare again to find outstanding work.

Media alone cannot grant cluster access. Losing the SSH agent or provider blocks new provisioning but provisioned hosts can restart independently.
