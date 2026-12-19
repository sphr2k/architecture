# ADR-006 — Architektur, Plattform-Artefakte und privaten Sollzustand trennen

Status: angenommen (Zielbild; Cutover ausstehend)

`architecture` ist privat und führt die repositoryübergreifenden ADRs und Epics. `ci` bleibt die öffentliche Workflow-Bibliothek; `platform` besitzt öffentliche Tool- und Image-Quellen und baut sie über `ci`. Private Umgebungs-Repos besitzen ihren Sollzustand und ihre Rollouts: `infra` (perspektivisch `cloud`) für Cloud-Stacks, `homelab` für das Cluster und seine dedizierte OCI-Ingress-Edge. Eine Edge gehört damit zu ihrer Umgebung, auch wenn sie bei einem Cloud-Anbieter läuft.

Wir trennen die gemeinsame Architektur vom Cloud-Repo, damit keines der beiden Umgebungs-Repos die Entscheidungen des anderen besitzen muss. Öffentliche Nutzungs- und Schnittstellendokumentation bleibt bei der Implementierung. Die öffentlichen Producer erhalten keine Produktions-Schreibrechte; für Cloudflare-Container ist GHCR die Quelle des qualifizierten Artefakts, der private Cloud-Consumer übernimmt Registry-Transfer und Rollout. Der konkrete API-Pfad und die erforderlichen Rechte sind vor dem Cutover nachzuweisen.

Forge-Quellcode kann zu `platform` wechseln; produktive Grants, Release-Autorisierung und Deployment bleiben unabhängig in GitLab. Diese Entscheidung ändert weder aktive Grants noch laufende Systeme. [ADR-001](001-landscape-ownership.md) beschreibt den bisherigen Schnitt bis zur Umstellung; [das Zielbild](../target-landscape.md) ordnet die Migration ein.
