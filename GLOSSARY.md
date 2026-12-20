# Gemeinsame Begriffe

## Shared delivery

These terms distinguish build reuse, release qualification and deployment.

**Build fingerprint**: A key for finding potentially reusable build outputs.
_Avoid_: release ID

**Source commit**: The immutable source revision of a build or qualification. Reused components can have earlier build revisions.

**Artifact digest**: The content identity of an immutable artifact.
_Avoid_: tag

**Release record**: A qualified set of named **artifact digests** bound to a **source commit**.

**Release channel**: A moving discovery reference to a qualified release.
_Avoid_: deployment pin

**Stack**: An independently managed set of resources with its own state and lifecycle. A stack can exist without an application release.

## Homelab

**Node** bezeichnet einen für den **Cluster** vorgesehenen Rechner. Er hat bereits vor dem Beitritt einen Namen und eine Rolle als Control Plane oder Worker.

**Cluster** bezeichnet die Kubernetes-Umgebung, die die **Nodes** gemeinsam bilden.

**Cluster-Bootstrap** bezeichnet die Ersteinrichtung der gemeinsamen Dienste bis zur Übergabe an **GitOps**.

**GitOps** bezeichnet den Betrieb, bei dem der in Git veröffentlichte Sollzustand für die verwalteten Ressourcen des **Clusters** maßgeblich ist.
