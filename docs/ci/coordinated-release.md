# Coordinated CLI and runtime releases

Services that publish by source commit can use the [continuous profile](continuous-release.md) of the same OCI release record.

Go products call [`go.yml`](architecture.md#go-products), which wires the workflows below. This page describes the contract behind it.

A product with a single image or CLI uses the same flow without the other builder.
It names its families in the finalizer input `artifacts` (`runtime` or `cli`).
The default `cli runtime` rejects a release that lacks one of them.

## Several products in one repository

Each product has its own version line and release. [`product.toml`](architecture.md#products) lists them, and each runs as its own job.

| Item | Value for product `platform` |
| --- | --- |
| Git tag and GitHub release | `platform/vX.Y.Z` |
| OCI tag of images and CLI | `vX.Y.Z` |
| Signed record in `REPO-release` | `platform-vX.Y.Z`, with `"product": "platform"` |

- Do not filter the push trigger on `main` by path. The planner decides from the product's history whether it needs a release. A path filter would leave an interrupted release unfinished after another product's merge.
- Give each product its own concurrency group and do not cancel runs on `main`.
- The tag ruleset must cover `refs/tags/*/v[0-9]*`.

## Adoption

`product.yml` plans all products at once and calls `go.yml` for each one that has something to do. A retry has to run the entire workflow, including planning: "Re-run all jobs". Evidence belongs to one attempt, so "Re-run failed jobs" finds nothing to release and fails.

`go-module-proof.yml` checks the module once and signs a receipt. It is bound to the run, attempt, source SHA and module directory. The workflows that build the artifacts verify it before they publish or sign.

The shipped paths follow from the module directory. The workflow, `product.toml`, tests
and documentation are not shipped. Plan versions
from the exact first-parent merged history since the preceding product release.
A conventional feature or breaking change bumps a pre-1.0 minor. Other changes
to shipped inputs, including refactors, security and build changes, bump a patch.
Strict title checks protect newly merged changes and historical nonconventional
shipping commits are classified as patches. The workflows release no
v1.0.0. Versions stay below it until that is decided.

Set GitHub's immutable releases setting before opting into the publisher and
protect the product tag namespace against updates/deletion. Restrict permission
to create product tags and GHCR release aliases to trusted release writers. The
protected-main job uses `GITHUB_TOKEN` to create the Git tag by SHA, with neither
a separate tag-triggered workflow nor execution of artifact code in that job.

Every artifact is stored by digest, without a version tag, and signed by the workflow that has built it. Images carry `org.opencontainers.image.version` and `org.opencontainers.image.revision` on the index and in the platform configurations. CLI and runtime executables must expose `--build-info` as JSON with `name`, `version`, and `sourceRevision`.

`release-finalize.yml` then runs `cictl release`:

1. It verifies the evidence of every declared artifact. A missing, foreign or additional one stops the release.
2. It signs the record and stores it by digest.
3. It reserves the version with a GitHub draft that names the commit and the record.
4. It sets the version tags of the artifacts and of the record, reads them back and publishes the release.

Before each step that others can see, it checks that `main` has not moved on. A conflicting Git tag, registry tag or reservation fails closed. There are no `latest` tags. Never clean up a digest that a reservation or a release names.

Consumers wait for the **published immutable GitHub release**, authenticate the
GHCR record with finalizer provenance and independently compare the Git
ref, release source, both OCI index digests, relevant platform digest and trusted
OCI evidence. Registry version tags may exist before the release is complete.
`release.json` schema version 1 records the product version, source ref and SHA,
previous version, breaking-change indicator, verification run ID and attempt,
the evidence transport and the repository, index digest, media type,
platform digests and pinned signer for each artifact family. Treat its signer
fields as claims to compare against trusted policy.

If a reserved release fails, the next run completes it, also with "Re-run all jobs". The planner selects the unfinished draft before it allocates another version, and the run verifies the original record and artifacts instead of building new ones. Resolve tag conflicts with a reviewed recovery. A completed release remains the source of truth when the notification fails, so a consumer's periodic reconciliation can catch up.
