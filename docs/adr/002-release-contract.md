# ADR-002 — Use OCI digests as release identities

Status: accepted

Continuous and SemVer releases use the same contract. A qualified release record binds one source commit to immutable component digests. Tags support discovery. Unchanged components retain their original build evidence. Promotion never rebuilds them.

An application release can combine components from separate builds, such as native container images and packages published as OCI artifacts. One qualified record binds the components that a rollout needs. The stack pin therefore stays the single boundary for approval and rollback. The [CI contract](../ci/continuous-release.md) defines the component and evidence rules.

Qualification verifies components. Each consumer verifies the qualified record against its own trust policy and checks the fetched bytes for integrity. This avoids repeating full verification while preserving the trust check at the consumer boundary.
