# ADR-002 — OCI-Digests sind die Release-Identität

Status: angenommen

Continuous- und SemVer-Releases verwenden denselben OCI-Vertrag: Ein qualifizierter Release Record bindet einen Quellcommit an die Digests seiner Komponenten. Tags dienen der Auffindbarkeit, nicht dem Deployment. Unveränderte Komponenten behalten ihre ursprüngliche Build-Evidenz; Promotion baut nicht neu.

Ein Anwendungsrelease kann Komponenten aus verschiedenen Builds zusammenfassen. Dazu gehören native Container-Images und als OCI-Artefakt veröffentlichte Pakete. Die Build-Verfahren liefern getrennte, unveränderliche Komponenten. Die gemeinsame Qualifikation bindet die für den Rollout benötigten Komponenten in einem Record zusammen. So bleibt der Stack-Pin die gemeinsame Freigabe- und Rückrollgrenze. Die technischen Komponenten- und Evidenzregeln gehören zur [CI-Bibliothek](https://github.com/sphr2k/ci/blob/main/docs/continuous-release.md).

Die Qualifikation prüft die Komponenten. Nachgelagerte Stellen prüfen den qualifizierten Record gegen ihre Vertrauenspolicy und beim Abruf die Integrität der referenzierten Bytes. Das vermeidet wiederholte Vollprüfungen, ohne die Vertrauensprüfung zwischen Producer und Consumer zu überspringen.
