# Zielarchitektur

Angenommene Richtung; kein Rollout-Nachweis.

[ADR-006](adr/006-repository-boundaries.md) trennt gemeinsame Architektur, öffentliche Build-Bausteine und Artefaktquellen von privaten Umgebungen. `ci` liefert die Workflow-Bibliothek, `platform` besitzt gemeinsame Tools und Images. `cloud` (vormals `infra`) besitzt die Cloud-Stacks, `homelab` den Cluster und seine dedizierte OCI-Ingress-Edge. Der Forge-Quellcode liegt in `platform`. Die [unabhängige GitLab-Autorität](adr/003-forge-federation.md) für Grants, Produktionsfreigaben und Broker-Deployment bleibt bestehen.

Das Repository wurde lokal und auf GitHub in `sphr2k/cloud` umbenannt. Die produktive Forge-Policy akzeptiert während des Übergangs beide Repository-Namen. Der [Gateway-Plan unter dem neuen Namen](https://github.com/sphr2k/cloud/actions/runs/50518393098) war erfolgreich. Der übrige [Cutover](https://github.com/sphr2k/architecture/issues/4) läuft noch.

[ADR-007](adr/007-local-homelab-platform.md) legt die lokale k3s-Topologie fest. `homelab` ist die einzige editierbare Quelle des Cluster-Sollzustands. `platformctl` rendert mit Kluctl die Manifeste für das separate GitOps-Zielrepo. Argo CD gleicht den Cluster damit ab. Logs und ausgewählte Metriken gehen über Alloy nach Grafana Cloud; Freelens liest Metriken über einen Prometheus-API-Proxy. Die Kubernetes Resource Metrics API ist davon unabhängig.

## Gemeinsames Tooling

Nach [ADR-008](adr/008-platformctl.md) liefert `platform` die modulare Go-CLI `platformctl`. Entwickler und Runner beziehen die jeweils gepinnte Version über `mise`. Die Aufteilung folgt den Aufgaben, unabhängig davon, welches Repo einen Befehl aufruft.

| Aufgabe | Zuständigkeit |
| --- | --- |
| Workflow ausführen | `ci` liefert wiederverwendbare GitHub Actions. GitHub verteilt Jobs und stellt die freigegebene Identität bereit. |
| Artefakte und Releases verarbeiten | Go-Pakete für OCI-Transfer, Nachweise, Qualifikation und Promotion teilen sich die Digest- und Record-Verarbeitung. |
| Cloud und Edge betreiben | Das jeweilige private Repo liefert Sollzustand und Pins. Die CLI koordiniert Transfer, Rollout, Prüfung und Recovery. OpenTofu verwaltet Ressourcen und State. |
| Cluster betreiben | `homelab` liefert Host- und Clusterkonfiguration. Die CLI bündelt Bootstrap, Rendering und GitOps-Veröffentlichung. |

Ein Entwickler kann beispielsweise einen Release Record, eine Test-Policy und ein lokales OCI-Layout an die Prüfung übergeben. Ersetzt er die Bytes einer Komponente, muss die Prüfung lokal und im CI-Job denselben Digest-Fehler liefern. Ob GitHub die richtige Identität ausstellt und Forge ihr den vorgesehenen Zugriff gewährt, lässt sich erst im autorisierten Workflow nachweisen. Fällt Forge aus, bleiben lokale Prüfungen möglich und privilegierte Schritte gesperrt.

## Umsetzung und Abnahme

- [Homelab-Plattform](https://github.com/sphr2k/architecture/issues/1)
- [Repository-Grenzen und Platform-Artefakte](https://github.com/sphr2k/architecture/issues/2)
- [Cloud-Repository und Forge-Identitäten](https://github.com/sphr2k/architecture/issues/4)
