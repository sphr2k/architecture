# ADR-002 — Use OCI digests as release identities

Status: accepted

Continuous and SemVer releases use the same contract. A qualified release record binds one source commit to immutable component digests. Tags support discovery. Unchanged components retain their original build evidence. Promotion never rebuilds them.

<<<<<<< HEAD
Ein Anwendungsrelease kann Komponenten aus verschiedenen Builds zusammenfassen. Dazu gehören native Container-Images und als OCI-Artefakt veröffentlichte Pakete. Die Build-Verfahren liefern getrennte, unveränderliche Komponenten. Die gemeinsame Qualifikation bindet die für den Rollout benötigten Komponenten in einem Record zusammen. So bleibt der Stack-Pin die gemeinsame Freigabe- und Rückrollgrenze. Die technischen Komponenten- und Evidenzregeln gehören zur [CI-Bibliothek](../ci/continuous-release.md).

Die Qualifikation prüft die Komponenten. Nachgelagerte Stellen prüfen den qualifizierten Record gegen ihre Vertrauenspolicy und beim Abruf die Integrität der referenzierten Bytes. Das vermeidet wiederholte Vollprüfungen, ohne die Vertrauensprüfung zwischen Producer und Consumer zu überspringen.
||||||| 938b797
Die Qualifikation prüft die Komponenten. Nachgelagerte Stellen prüfen den qualifizierten Record gegen ihre Vertrauenspolicy und beim Abruf die Integrität der referenzierten Bytes. Das vermeidet wiederholte Vollprüfungen, ohne die Vertrauensprüfung zwischen Producer und Consumer zu überspringen.
=======
Qualification verifies components. Each consumer verifies the qualified record against its own trust policy and checks the fetched bytes for integrity. This avoids repeating full verification while preserving the trust check at the consumer boundary.
>>>>>>> origin/main
