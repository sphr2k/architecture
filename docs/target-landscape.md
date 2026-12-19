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

Ziel ist k3s auf Kairos: Raspberry Pi 4 als Control Plane und getainteter Worker, XPS als Worker; zunächst keine Anwendungs-Workloads migrieren. Zulässige System-Workloads auf dem Pi sind ausdrücklich festzulegen und zu testen. Geplant sind Argo CD mit dem bestehenden Rendering-Muster, schlankes Monitoring nach Grafana Cloud, Reloader und Kured. Details, Kompatibilität, Backup/Restore, Sicherheit und Zugang werden in den umsetzenden Issues geprüft; dieses Dokument ist kein Deployment-Nachweis.

## Übergang

Die aus `infra` kopierten ADRs beschreiben den bisherigen Stand und sind nicht allein durch Kopieren ersetzt. Repo-Namen, Berechtigungen, Links und laufende Deployments bleiben bis zur verifizierten Umstellung gültig. Querverweise und Authority werden bei der Migration explizit umgestellt; kein Archivieren oder Abschalten laufender Systeme ohne eigenen Migrations- und Recovery-Nachweis.
