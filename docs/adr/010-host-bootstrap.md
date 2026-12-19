# ADR-010 — Hostzugang und Secrets beim Kairos-Bootstrap

Status: angenommen

Ein veröffentlichtes Installationsmedium kann lange im Umlauf bleiben.
Es enthält weder Zugänge noch private Hostdaten. Die CI baut es aus einem
verifizierten OCI-Digest. Der Betreiber prüft den Digest gegen das private
Hostinventar und bringt die öffentliche Erstkonfiguration separat ein.

Das private Umgebungsrepo besitzt Inventar, verwaltete OEM-Stufen und
benannte Provider. Ein typisierter `secretRef` verweist auf Provider und
Schlüssel. Nur die ausführende Operation löst benötigte Referenzen auf.
Es gibt keine allgemeine Textersetzung in YAML. Der GitOps-Render, der
Medienbau und der OEM-Vergleich benötigen keinen Zugriff auf Secret-Werte.

Die gemeinsame CLI nutzt Rig mit SSH-Agent und zuvor unabhängig geprüfter
Hostidentität. Sie prüft Ziel und persistente Mounts vor dem Bootstrap.
Private Werte gehen über Standardeingabe an den Zielhost. Sie bleiben
dort mit Root-Rechten persistent und müssen beim Backup geschützt werden.
Die CLI schreibt nur verwaltete OEM-Dateien und persistiert jede Stufe erst
nach erfolgreicher Aktivierung. Ein Teilfehler kann bereits Änderungen am
laufenden System hinterlassen. Ein erneuter Vergleich zeigt offene Schritte.

Damit erfordern Erstzugang und Vertrauensprüfung einen separaten Schritt.
Ein Installationsmedium allein erteilt keine Clusterberechtigung. Der
Verlust des SSH-Agents oder Providers verhindert neue Provisionierungen.
Bereits eingerichtete Hosts können unabhängig davon neu starten.
