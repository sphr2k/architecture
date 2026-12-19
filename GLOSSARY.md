# Shared delivery

These terms distinguish build reuse, release qualification and deployment.

## Language

**Build fingerprint**: A key for finding potentially reusable build outputs.
_Avoid_: release ID

**Source commit**: The immutable source revision of a build or qualification. Reused components can have earlier build revisions.

**Artifact digest**: The content identity of an immutable artifact.
_Avoid_: tag

**Release record**: A qualified set of named **artifact digests** bound to a **source commit**.

**Release channel**: A moving discovery reference to a qualified release.
_Avoid_: deployment pin

**Stack**: An independently managed set of resources with its own state and lifecycle. A stack can exist without an application release.
