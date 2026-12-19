# ADR-003 — Forge bleibt unabhängig autorisiert

Status: angenommen

Forge tauscht verifizierte Workflow-Identität gegen kurzlebige, zweckgebundene Rechte. Grants sind standardmäßig verweigert und binden Aufrufer, Workflow und Ziel. Plan und Apply erhalten getrennte Rechte; statische Zugangsdaten sind kein Fallback.

Produktionsfreigaben, Grants und Broker-Deployment bleiben unter unabhängiger GitLab-Autorität, auch wenn der Forge-Quellcode umzieht. So kann weder ein Producer noch ein Deployment-Repo sich selbst Produktionsrechte verschaffen. Ein Forge-Ausfall blockiert privilegierte Vorgänge statt sie weniger streng auszuführen.
