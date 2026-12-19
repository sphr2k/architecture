# ADR-006 — Architektur, Plattform-Artefakte und privaten Sollzustand trennen

Status: angenommen (Zielbild; Cutover ausstehend)

`architecture` ist privat und führt die repositoryübergreifenden ADRs und Epics. `ci` bleibt die öffentliche Workflow-Bibliothek; `platform` besitzt öffentliche Tool- und Image-Quellen und baut sie über `ci`. Private Umgebungs-Repos besitzen ihren Sollzustand und ihre Rollouts: `infra` (perspektivisch `cloud`) für Cloud-Stacks, `homelab` für das Cluster und seine dedizierte OCI-Ingress-Edge. Eine Edge gehört damit zu ihrer Umgebung, auch wenn sie bei einem Cloud-Anbieter läuft.

Wir trennen die gemeinsame Architektur vom Cloud-Repo, damit keines der beiden Umgebungs-Repos die Entscheidungen des anderen besitzen muss. Komponentenlokale Entscheidungen, öffentliche Nutzungs- und Schnittstellendokumentation bleiben bei der Implementierung. [ADR-004](004-central-cd.md) regelt die Zuständigkeit für Cloud-Rollouts.

Forge-Quellcode kann zu `platform` wechseln; produktive Grants, Release-Autorisierung und Deployment bleiben unabhängig in GitLab. Diese Entscheidung ändert weder aktive Grants noch laufende Systeme. Das [Istbild](../current-landscape.md) bleibt vom [Zielbild](../target-landscape.md) getrennt.
