# ADR-011 — Freigabe und Rückfall bei Kairos-Updates

Status: angenommen (Zielentscheidung)

Ein erfolgreicher Image-Build allein darf keinen Neustart auslösen. Die
gemeinsame Go-Implementierung prüft Herkunft und eine separate, signierte
Deployment-Freigabe für dasselbe Image samt Digest. Modell, Architektur,
vertrauenswürdiger Workflow und eine steigende Freigabesequenz begrenzen
die Auswahl. Tags dienen nur der Suche. Fehlende Nachweise stoppen das Update.

Ein lokaler Timer prüft den Stand. Der Worker darf nur im freigegebenen
Wartungsfenster nach erfolgreicher Evakuierung neu starten. Für die einzige
Control Plane verlangen wir eine explizite Freigabe mit aktuellem,
wiederherstellbarem Backup. Das kostet Verfügbarkeit im Wartungsfenster,
verhindert aber einen gleichzeitigen unbeaufsichtigten Ausfall beider Hosts.

Vor dem Schreiben zeichnet der Updater den bisherigen Slot und das Ziel
persistent auf. Erst der erwartete Boot mit gesundem k3s und Ready-Node
bestätigt die neue Sequenz. Auf dem Server muss auch die API bereit sein.
Unklare oder fehlgeschlagene Versuche sperren weitere Updates bis zur
geprüften Wiederherstellung. Es gibt keine automatische Reboot-Schleife.

Der Wechsel von Incus zu k3s ist eine eigene Migration. Der alte Updater
bleibt auf sein Vertrauensprofil begrenzt. Ein Wechsel am selben Gerät
setzt einen extern getesteten Restore, gesicherte Dienstkontinuität und
eine separat wiederherstellbare OEM-Konfiguration voraus. Ein Slotwechsel
setzt persistente Daten, Netzwerk und OEM nicht zurück. Bei inkompatiblem
Layout bleibt die Neuinstallation vom geprüften Medium der Rückfallweg.

Siehe [Topologie](007-local-homelab-platform.md) und
[Bootstrap](010-host-bootstrap.md).
