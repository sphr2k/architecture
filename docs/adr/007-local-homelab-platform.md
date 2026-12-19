# ADR-007 — Lokale k3s-Plattform zuerst, Workloads später

Status: angenommen (Zielbild; Betrieb nicht nachgewiesen)

Das neue Homelab startet als lokale k3s-Plattform auf Kairos. Der Raspberry Pi 4 betreibt die einzelne Control Plane mit SQLite und direktem OIDC am API-Server. Er ist auch Kubernetes-Node, aber ein dedizierter Taint und gezielte Platzierungsregeln reservieren ihn für ausdrücklich freigegebene System-Workloads. Der XPS trägt die übrigen Workloads. Anders als bei OKE brauchen wir keine Cloud-Control-Plane und keinen Fabrik-Underlay; anders als beim ursprünglich betrachteten k0s-Controller bleibt der Pi bewusst als Node sichtbar.

Wir behalten den GitOps-Pfad `mise` → `homelabctl`/Kluctl → generiertes Zielrepo → Argo CD. Das private `homelab` ist die einzige editierbare Quelle für den Cluster-Sollzustand; das Zielrepo enthält ausschließlich generierte Manifeste und wird nicht von Hand editiert. Logs und ein auf Freelens zugeschnittener Metriksatz gehen über Alloy nach Grafana Cloud; für Freelens ist ein lesender Prometheus-API-Proxy vorgesehen, keine lokale Zeitreihendatenbank. `metrics-server` bleibt davon getrennt für die Kubernetes Resource Metrics API und einen möglichen VPA.

Phase 1 migriert keine Anwendungen und ersetzt kein laufendes Incus-System. Abnahme: Pi-Bootmedium und Platzierung, Wiederherstellung der Control Plane, Render-Parität und tatsächliche Freelens-Abfragen. Details und Nachweise gehören in das [Homelab-Epic](https://github.com/sphr2k/architecture/issues/1) und seine Sub-Issues.
