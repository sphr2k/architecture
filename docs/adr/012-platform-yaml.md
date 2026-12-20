# ADR-012 — Gemeinsamer Sollzustand für GitOps und Bootstrap

Status: angenommen

## Kontext

Hostnamen, Rollen und Zieladressen wirken vor dem ersten API-Start und später
in Kubernetes. Zwei getrennte Inventare können jeweils gültig sein und
trotzdem andere Nodes provisionieren oder berechtigen.

## Entscheidung

Die private [platform.yaml](https://github.com/sphr2k/homelab/blob/main/platform.yaml)
ist die einzige Quelle aller umgebungsabhängigen Sollwerte für beide Pfade.
Dazu gehören Hostnamen, Rollen, Modelle, Adressen, Clusterziele, Image-Pins,
Zugangsparameter, Secret-Referenzen und gemeinsam genutzte GitOps-Werte.

Das Inventar beschreibt genau einen Cluster. `platform` hält die
Distributions- und Minor-Auswahl für OS und Kubernetes sowie Update-Regeln.
`cluster` bündelt Identität, API und GitOps-Ziel. `hosts` enthält das
Inventar mit den Rollen `control-plane` und `worker`. `secrets` beschreibt
die Provider. Die Auswahl der Plattformdienste und Apps ergibt sich aus
den Kluctl-Deployments. Lokale Chart-Werte bleiben bei den Manifesten.
Separate Listen unter `components` und `apps` würden diese Auswahl doppeln.
Der Kluctl-Targetname ist ein Renderparameter, keine zweite Inventarebene.

- **GitOps** liest diese Werte beim Rendern mit platformctl und Kluctl.
  Templates definieren die Struktur und allgemeine Regeln. Nur fertiges
  Kubernetes-YAML geht an homelab-gitops. Argo CD wendet es an.
- **Bootstrap** liest dieselbe Datei über platformctl. Daraus entstehen
  Hostzugang, Netzwerk, OEM- und k3s-Konfiguration, Update-Topologie und
  die für den Erststart benötigten Seeds. Der Bootstrap funktioniert ohne
  bereits laufende Cluster-API. Ein Host erhält nur seine benötigten Werte.
- **Betrieb** verwendet daraus erzeugte Konfiguration. Rollen bestimmen die
  Reihenfolge und Rechte. Das Hardwaremodell bestimmt das Image. Weder
  Hostnamen noch die Anzahl der Worker werden im Code festgelegt.

Fehlende oder mehrdeutige Pflichtwerte führen vor Änderungen zum Abbruch.
Ein Inventarwechsel muss beim nächsten Render und Bootstrap konsistent
wirken. Beispiel: Ein umbenannter Worker erhält denselben neuen Namen in
der Hostkonfiguration und im gerenderten RBAC-Subject. Ein zweiter Worker
erfordert keinen neuen Codepfad.

## Konsequenzen

Ein gemeinsamer Vertrag koppelt Änderungen an Schema, Renderer und
Bootstrap. Beide Pfade werden mit derselben Inventarrevision geprüft.
Generierte Dateien werden nicht separat gepflegt. Secret-Werte bleiben
beim jeweiligen Provider. Boot-ID, tatsächliche Version, Update-Journal
und signierte Freigaben sind unabhängige Laufzeit- und Prüfdaten. Sie
ersetzen keine Inventarwerte und werden nicht als Sollwerte zurückgeschrieben.

Siehe [Bootstrap](010-host-bootstrap.md) und [Updates](011-kairos-updates.md).
