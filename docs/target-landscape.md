# Zielarchitektur

Angenommene Richtung; kein Rollout-Nachweis.

[ADR-006](adr/006-repository-boundaries.md) trennt gemeinsame Architektur, öffentliche Build-Bausteine und Artefaktquellen von privaten Umgebungen. `ci` liefert die Workflow-Bibliothek, `platform` besitzt gemeinsame Tools und Images. `cloud` (vormals `infra`) besitzt die Cloud-Stacks, `homelab` den Cluster und seine dedizierte OCI-Ingress-Edge. Der Forge-Quellcode liegt in `platform`. Die [unabhängige GitLab-Autorität](adr/003-forge-federation.md) für Grants, Produktionsfreigaben und Broker-Deployment bleibt bestehen.

[ADR-007](adr/007-local-homelab-platform.md) legt die lokale k3s-Topologie fest. `homelab` ist die einzige editierbare Quelle des Cluster-Sollzustands. `platformctl` rendert mit Kluctl die Manifeste für das separate GitOps-Zielrepo. Argo CD gleicht den Cluster damit ab. Logs und ausgewählte Metriken gehen über Alloy nach Grafana Cloud; Freelens liest Metriken über einen Prometheus-API-Proxy. Die Kubernetes Resource Metrics API ist davon unabhängig.

## Gemeinsame CLI

[ADR-008](adr/008-platformctl.md) bündelt die Plattformlogik in einer
modularen Go-CLI. Die [Zielspezifikation](specs/platformctl.md) beschreibt
die gemeinsame Bedienung. Zuerst übernimmt die Domäne `homelab` den
Node- und Cluster-Bootstrap sowie GitOps. Danach folgen `cloud` für
Cloud-Stacks und Delivery und `ci` für Build, Qualifikation und Release.
GitHub Actions bleibt für die Workflow-Ausführung zuständig.

## Umsetzung und Abnahme

- [Homelab-Plattform](https://github.com/sphr2k/architecture/issues/1)
- [Repository-Grenzen und Platform-Artefakte](https://github.com/sphr2k/architecture/issues/2)
- [Cloud-Repository und Forge-Identitäten](https://github.com/sphr2k/architecture/issues/4)
