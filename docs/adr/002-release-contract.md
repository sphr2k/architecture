# ADR-002 — OCI-Digests sind die Release-Identität

Status: angenommen

Continuous- und SemVer-Releases verwenden denselben OCI-Vertrag: Ein qualifizierter Release Record bindet einen Quellcommit an die Digests seiner Komponenten. Tags dienen der Auffindbarkeit, nicht dem Deployment. Unveränderte Komponenten behalten ihre ursprüngliche Build-Evidenz; Promotion baut nicht neu.

Die Qualifikation prüft die Komponenten. Nachgelagerte Stellen prüfen den qualifizierten Record gegen ihre Vertrauenspolicy und beim Abruf die Integrität der referenzierten Bytes. Das vermeidet wiederholte Vollprüfungen, ohne die Vertrauensprüfung zwischen Producer und Consumer zu überspringen.
