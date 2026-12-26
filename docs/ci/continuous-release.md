# OCI release records

The release record binds a protected source commit to immutable OCI artifacts and signed qualification. Both profiles use `ghcr.io/<owner>/<repository>-release` and the existing OCI artifact media type `application/vnd.sphr2k.release.v1+json`. The media type identifies the envelope, which holds a single `release.json` layer. `schemaVersion` identifies the payload. The verifier checks the manifest and layer hashes before trusting any payload fields.

| Profile | Payload | Immutable release alias | Discovery |
| --- | --- | --- | --- |
| Versioned CLI and runtime | `schemaVersion: 1` | `vX.Y.Z` | Published immutable GitHub release or its authenticated OCI record, as specified in the [coordinated SemVer contract](coordinated-release.md) |
| Continuously deployed service | `schemaVersion: 2`, `profile: continuous` | `sha-<full Git commit>`, for Workers also `vX.Y.Z` | `main` for the latest promoted record, or its OCI digest |

A repository can use both profiles. Versioned callers continue to use their existing Git tags, record fields, verification policies and optional OCI distribution. A versioned consumer uses the released version for discovery. A continuous caller needs no Git tag, GitHub Release, or SemVer input. [Workers](architecture.md#cloudflare-workers) add them to their continuous record. A Git commit identifies source. An OCI digest identifies exact record or artifact bytes. Build cache keys have no standing in either profile.

## Continuous record and policy

| Record field | Required contents |
| --- | --- |
| `schemaVersion`, `profile` | `2` and `continuous` |
| `sourceRepository`, `sourceRef`, `sourceRevision` | Canonical `OWNER/REPO`, `refs/heads/main`, full source SHA |
| `qualification` | Reviewed reusable or caller workflow, its exact SHA, Actions run ID and attempt. The fields are `workflow`, `revision`, `runId`, `runAttempt`. IDs are decimal strings. |
| `artifacts` | Exact named component inventory. Each entry holds `repository`, `digest`, `mediaType`, and `build`. The digest is SHA-256. Go adapters accept OCI indexes. The `oci` adapter accepts an OCI image manifest with a policy-pinned artifact type. |
| `artifacts.<name>.build` | Original `sourceRevision`, `transport` (`legacy` or `ghcr-v1`), and `signer` with the original workflow, exact revision, run, and attempt. |

The fields only claim where the artifacts come from. Before a consumer trusts them, it checks the workflow paths, that the revisions are on protected `main` of `sphr2k/ci`, and then the qualifier's signature against exactly the claimed revision and run.

Every release builds all of its components from its own source, in its own run. `cictl` refuses a record with a component of another commit.

The evidence of each component is registry-native SLSA provenance, one consistent SPDX 2.3 inventory and a passed test result, all from the workflow that has built it. See the [evidence contract](evidence.md) and [ADR-005](adr/005-continuous-release.md).

## CI and promotion

[`qualify-continuous.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/qualify-continuous.yml) runs `cictl release` for Workers and for data. It checks out only pinned CI code and never runs the caller's.

1. **Packages:** [`build-oci-packages.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/build-oci-packages.yml) builds [every Worker](architecture.md#cloudflare-workers) or one [data pipeline](architecture.md#data) in a job that can only read. Another job publishes and signs the packages and treats them as data. Every release builds all of them fresh. The inventory of a package covers its content and the tracked files of its source directory, such as the lockfile. It is public and must name at least one package with a version.
2. **Image:** [`docker-oci.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/docker-oci.yml) does the same for the image that belongs to the Workers.
3. **Qualification:** the release verifies the evidence of every declared component, signs the record and stores it under a staging tag. Nobody follows it yet.
4. **Promotion:** it sets `sha-<commit>` first and then moves the channel. The current record of the channel has to be authentic and come from an ancestor. The source must still be the tip of protected `main`.
5. **Version:** Workers also get `vX.Y.Z`, a Git tag and an immutable GitHub release.

A retry completes an interrupted promotion with the record that has the commit's `sha-` tag. Another record for the same commit is a conflict. Only one job per repository writes channels. Registry tags are written unconditionally, so do not write them from elsewhere. Neither GitHub nor GHCR offers a joint transaction: a newer commit can land during the last write, and its own release then moves the channel on.

CI makes no claim about current advisories. The producer owns application tests and the completeness of its dependencies.

### Starting the rollout

`product.yml` ends with `announce.yml`. It leases a GitHub token through the [Forge client](../specs/forge-access.md#client), starts the [update run](architecture.md#updates) and revokes the token. The update run opens the pull request that pins the new release. Forge identifies the job by the shared workflow and the calling repository.

## Discovery, consumption and recovery

A stack pins the digest of a record, and `cictl stack setup` verifies it before every plan, see [Releases](stack-cd.md#releases). The result maps component names to `repository@sha256:…`. Deploy only those. The deployment repository keeps earlier record digests in its history for a rollback.

Rollback verifies the prior record digest with the appropriate reviewed policy and restores the verified artifact digests in the consumer. Neither release alias is moved back. To expose a rollback through `main`, commit the rollback to protected `main` and qualify the selected artifacts for that new source. Preserve existing source checks, immutable aliases and historical readers when onboarding. Registry verification precedes publisher activation under [#86](https://github.com/sphr2k/ci/issues/86), [#91](https://github.com/sphr2k/ci/issues/91), [#92](https://github.com/sphr2k/ci/issues/92) and [#93](https://github.com/sphr2k/ci/issues/93).
