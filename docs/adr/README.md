# Architecture decisions

**Maßgebliche Quelle:** Dieser Index ist der Einstieg für alle katalogisierten ADRs. Neue Entscheidungen und Änderungen werden hier gepflegt, nicht in den Quellkopien. Die Quellrevisionen in den Beständen sichern die Herkunft.

Diese ADRs wurden aus `sphr2k/infra` übernommen. Sie dokumentieren den bisherigen Stand; ihre Migration ersetzt keine Entscheidung und ändert keinen Betrieb. Quelle: https://github.com/sphr2k/infra/tree/main/docs/adr.


Die nummerierten ADRs unten sind die gemeinsamen Entscheidungen. Die Bestände danach sind nach Quellrepo getrennt, damit Nummern, Status und Historie erhalten bleiben. GitHub Issues führen Umsetzung und Abnahme.

- [ADR-001 — Landscape ownership and repository boundaries](001-landscape-ownership.md)
- [ADR-002 — One OCI release contract and single-boundary verification](002-release-contract.md)
- [ADR-003 — Forge as independent credential authority](003-forge-federation.md)
- [ADR-004 — Central digest-driven CD with reusable multi-stack delivery](004-central-cd.md)
- [ADR-005 — Plain OpenTofu plan and apply, no second review layer](005-plain-tofu-delivery.md)

- [ADR-006 — Architektur, Plattform-Artefakte und privaten Sollzustand trennen](006-repository-boundaries.md) (angenommenes Zielbild)

- [ADR-007 — Lokale k3s-Plattform zuerst, Workloads später](007-local-homelab-platform.md) (angenommenes Zielbild)

## Übernommene ADR-Bestände

Die Bestände dokumentieren Entscheidungen an der angegebenen Quellrevision, keine neuen Beschlüsse. Historische Homelab-Entscheidungen gelten nicht automatisch für die neue Plattform. Öffentliche Quellverweise bleiben lesbar.

- [ci](ci/INDEX.md): 5 ADRs
- [mcp](mcp/INDEX.md): 3 ADRs
- [homelab-oke](homelab-oke/INDEX.md): 7 ADRs
- [homelab-incus](homelab-incus/INDEX.md): 1 ADRs
- [incus-ops](incus-ops/INDEX.md): 44 ADRs
