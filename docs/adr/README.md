# Architecture decisions

Diese ADRs wurden aus `sphr2k/infra` übernommen. Sie dokumentieren den bisherigen Stand; ihre Migration ersetzt keine Entscheidung und ändert keinen Betrieb. Quelle: https://github.com/sphr2k/infra/tree/main/docs/adr.


ADRs document the active landscape design, boundaries, tradeoffs and consequences (`001`–`005`). While the CI/CD platform is consolidating across repositories, ADRs are maintained in place as one coherent status-quo specification rather than accumulating superseded historical layers. GitHub Issues own actionable work and acceptance.

- [ADR-001 — Landscape ownership and repository boundaries](001-landscape-ownership.md)
- [ADR-002 — One OCI release contract and single-boundary verification](002-release-contract.md)
- [ADR-003 — Forge as independent credential authority](003-forge-federation.md)
- [ADR-004 — Central digest-driven CD with reusable multi-stack delivery](004-central-cd.md)
- [ADR-005 — Plain OpenTofu plan and apply, no second review layer](005-plain-tofu-delivery.md)

- [ADR-006 — Architektur, Plattform-Artefakte und privaten Sollzustand trennen](006-repository-boundaries.md) (angenommenes Zielbild)

- [ADR-007 — Lokale k3s-Plattform zuerst, Workloads später](007-local-homelab-platform.md) (angenommenes Zielbild)
