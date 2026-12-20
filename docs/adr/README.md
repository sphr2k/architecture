# Gemeinsame Entscheidungen

Diese ADRs erklären dauerhafte Entscheidungen für die gemeinsame Plattform. [Istbild](../current-landscape.md), [Zielbild](../target-landscape.md) und GitHub Issues beschreiben dagegen Betrieb, Richtung und Umsetzung. Entscheidungen, die nur ein Produkt betreffen, bleiben bei dessen Code: [CI](https://github.com/sphr2k/ci/tree/main/docs), [MCP](https://github.com/sphr2k/mcp/tree/main/docs) und [Incus Ops](https://github.com/sphr2k/incus-ops/tree/main/docs).


- [ADR-002 — OCI-Digests sind die Release-Identität](002-release-contract.md)
- [ADR-003 — Forge bleibt unabhängig autorisiert](003-forge-federation.md)
- [ADR-004 — Der Cloud-Consumer besitzt den Rollout](004-central-cd.md)
- [ADR-005 — Ein OpenTofu-Plan, eine Freigabe](005-plain-tofu-delivery.md)
- [ADR-006 — Architektur, Plattform-Artefakte und privaten Sollzustand trennen](006-repository-boundaries.md)
- [ADR-007 — k3s auf Kairos mit lokaler Control Plane](007-local-homelab-platform.md)
- [ADR-008 — Eine modulare Go-CLI für Homelab, Cloud und CI](008-platformctl.md)
- [ADR-009 — Schwachstellen im Betrieb regelmäßig prüfen](009-periodic-scanning.md)
- [ADR-010 — Hostzugang und Secrets beim Kairos-Bootstrap](010-host-bootstrap.md)
- [ADR-011 — Freigabe und Rückfall bei Kairos-Updates](011-kairos-updates.md)
- [ADR-012 — Gemeinsamer Sollzustand für GitOps und Bootstrap](012-platform-yaml.md)
