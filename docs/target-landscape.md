# Zielarchitektur

Angenommene Richtung; kein Rollout-Nachweis.

[ADR-006](adr/006-repository-boundaries.md) trennt gemeinsame Architektur, öffentliche Build-Bausteine und Artefaktquellen von privaten Umgebungen. `ci` liefert die Workflow-Bibliothek, `platform` besitzt gemeinsame Tools und Images. `infra` besitzt Cloud-Stacks; `homelab` besitzt Cluster und dedizierte OCI-Ingress-Edge. Eine mögliche Umbenennung von `infra` und ein Forge-Quellumzug ändern produktive Autorisierung erst nach einem eigenen Cutover.

[ADR-007](adr/007-local-homelab-platform.md) legt die lokale k3s-Topologie fest. `homelab` ist die einzige editierbare Quelle des Cluster-Sollzustands. `mise` und `homelabctl`/Kluctl erzeugen das separate GitOps-Zielrepo; Argo CD reconciliert daraus. Logs und ausgewählte Metriken gehen über Alloy nach Grafana Cloud; Freelens liest Metriken über einen Prometheus-API-Proxy. Die Kubernetes Resource Metrics API ist davon unabhängig.

## Umsetzung und Abnahme

- [Homelab-Plattform](https://github.com/sphr2k/architecture/issues/1)
- [Repository-Grenzen und Platform-Artefakte](https://github.com/sphr2k/architecture/issues/2)
- [Cloud-Repository und Forge-Identitäten](https://github.com/sphr2k/architecture/issues/4)
