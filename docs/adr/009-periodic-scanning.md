# ADR-009 — Schwachstellen im Betrieb regelmäßig prüfen

Status: angenommen

Ein Build prüft nur den damaligen Stand der Schwachstellendatenbank. Neue
Meldungen betreffen auch unveränderte Artefakte. Für das Homelab halten wir
die CI kurz und prüfen täglich die tatsächlich eingesetzten Versionen mit
einem gemeinsamen Grype-CronJob außerhalb der Build- und Release-Workflows.

CI behält Tests, statische Analyse, SBOM, Provenienz und die
[Verifikation der Release-Identität](002-release-contract.md). Ein Scan
ist keine Voraussetzung für Build, Qualifikation, Promotion oder Deployment.
Der Betrieb ordnet Befunde dem unveränderlichen Digest und bei Images der
ausgeführten Architektur zu. Er meldet relevante Treffer und Prüflücken.
Über Updates oder Rücknahmen entscheidet der Betreiber.

Wir akzeptieren damit ein Zeitfenster bis zur nächsten Prüfung und verzichten
auf die Go-spezifische Erreichbarkeitsanalyse. Bis zur Inbetriebnahme besteht
eine Prüflücke. Fehlende Ergebnisse gelten nie als bestandener Scan.
