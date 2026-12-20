# ADR-002 — Use OCI digests as release identities

Status: accepted

Continuous and SemVer releases use the same contract. A qualified release record binds one source commit to immutable component digests. Tags support discovery. Unchanged components retain their original build evidence. Promotion never rebuilds them.

Qualification verifies components. Each consumer verifies the qualified record against its own trust policy and checks the fetched bytes for integrity. This avoids repeating full verification while preserving the trust check at the consumer boundary.
