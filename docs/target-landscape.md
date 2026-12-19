# Zielbild und Migration

Stand: angenommenes Zielbild nach [ADR-006](adr/006-repository-boundaries.md); keine Aussage über ausgerollte Systeme.

## Verantwortlichkeiten

- `ci` (öffentlich): gemeinsame CI-Bausteine und wiederverwendbare Workflows.
- `platform` (öffentlich): gemeinsame Tools und Images. Übernahme von `homelabctl`, Kairos-Images und perspektivisch Forge-Code und Cloud-Delivery-Tooling; konkrete Grenzen und Migrationspfade bleiben zu klären.
- `infra` (privat, künftig ggf. `cloud`): Cloud-Stacks und deren Delivery. Umbenennung erst nach Prüfung der Forge-Grants, Workflow-Identitäten und Abhängigkeiten.
- `homelab` (privat): Cluster und zugehörige Infrastruktur einschließlich der dedizierten OCI-Ingress-Edge.
- `architecture` (privat): repoübergreifende Entscheidungen, Architektur und Epics. Konkrete Implementierungsarbeit bleibt in den jeweiligen Repos.

Forge-Produktion und Grants bleiben unabhängig autorisiert; ein Quellcode-Umzug ändert diese Vertrauensgrenze nicht. Alte Repos werden erst nach Migration und geprüftem Betrieb abgelöst; bis dahin bleiben sie maßgeblich für ihre laufenden Systeme.

## Homelab: Plattform zuerst

[ADR-007](adr/007-local-homelab-platform.md) hält die Topologie fest. Der Phase-1-Plan, die Ausnahmen und die Abnahme stehen im [Homelab-Epic](https://github.com/sphr2k/architecture/issues/1).

`homelab` bleibt die einzige editierbare Quelle des Cluster-Sollzustands. `mise` und `homelabctl`/Kluctl erzeugen das separate GitOps-Zielrepo für Argo CD; generierte Manifeste werden nicht von Hand editiert.

## Übergang

Die aus `infra` kopierten ADRs beschreiben den bisherigen Stand und sind nicht allein durch Kopieren ersetzt. Repo-Namen, Berechtigungen, Links und laufende Deployments bleiben bis zur verifizierten Umstellung gültig. Querverweise und Authority werden bei der Migration explizit umgestellt; kein Archivieren oder Abschalten laufender Systeme ohne eigenen Migrations- und Recovery-Nachweis.
