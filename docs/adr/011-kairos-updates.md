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

## Gemeinsames Release und Reihenfolge

Eine Freigabe bindet die Pi- und generischen Images an denselben Build-Commit
und denselben Freigabelauf. Beide enthalten dieselbe K3s-Version. Ein
unvollständiges Paar berechtigt zu keinem gemeinsamen Update. Der Server
geht vor dem Worker. Auch bei unverändertem K3s muss der Worker den
erfolgreichen OS-Wechsel erkennen können.

Der Server veröffentlicht die Bestätigung als JSON-Annotation am eigenen
Node. Sie bindet Release, Digest, K3s-Version und Boot-ID. Die bestehende
Node-API erspart uns eine eigene Ressource und einen Controller. Die
Annotation ist ein Betriebsnachweis der vertrauenswürdigen Control Plane.
Die Signaturen prüfen beide Hosts separat. Der Worker erhält nur get auf
den konkreten Server-Node. Nur der Server darf die Evakuierung ausführen
und die kurzlebige Erlaubnis am Server-Node veröffentlichen. Diese gilt
für genau eine Worker-UID und Boot-ID. Ein neuer Server-Boot entwertet sie.
Ein fremder Cordon bleibt bestehen. Ein blockierter Drain stoppt das Update.

Während des Aufbaus ohne Anwendungsdaten darf eine explizit konfigurierte
Ausnahme die Restore-Probe aussetzen. Ohne diese Einstellung gilt weiterhin
die Sicherungspflicht. Die Ausnahme endet vor der ersten App-Migration.
