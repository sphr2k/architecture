# Architecture

## Goals and boundaries

GitHub-hosted Actions and GHCR are the initial execution and artifact platform. The shared core owns immutable artifact identities, evidence generation, verification and release policy. Language adapters own compilation, native tests, lint, dependency analysis and package-specific build inputs. Go uses mise locally, native Go, gotestsum, golangci-lint and ko. The Worker profile uses mise, Bun, `cf` and Vitest. A general Node adapter does not exist.

The locked `@actions/attest` toolkit generates signed evidence with GitHub
OIDC. ORAS publishes and discovers GHCR referrers. GitHub CLI verifies the
bundles before local policy evaluates the claims. Syft generates SPDX 2.3
inventories. GoReleaser packages CLI archives.
See [ADR-002](adr/002-evidence.md) and [ADR-004](adr/004-cli-oci.md).

## Workflow API

Versioned reusable workflows called at immutable commit SHA. Go OCI v1 contract: one module in the caller root or the selected relative directory, pure Go static executable, explicit package path relative to the module (default ./cmd/app), Linux amd64/arm64, pinned runtime base, executable accepts --version and exits zero. Future typed inputs may extend test suites; arbitrary shell commands are not signing-policy inputs. The optional Dockerfile backend supports colocated executables on both platforms. It uses the same native smoke, evidence and independent verification chain as the ko backend. Image path is derived from caller repository, not arbitrary supplied registry. For standalone candidates, an optional validated single-segment image name selects a package beneath that repository; coordinated releases retain their existing root image contract. Caller owns repo branch protection, publication authorization and package access. No secrets passed to untrusted PRs; no pull_request_target execution of PR code.

Source checks -> candidate push -> immutable index/child resolution -> per-platform runtime tests -> evidence generation -> independent verification -> stable aliases. Build once; no rebuild on promotion. Candidate tags include run ID and attempt. All downstream steps consume verified digests, never mutable tags. Production evidence jobs do not execute caller code or source config. Separate permissions for read-only checks, package writing, attesting/signing and promotion. Hosted runners only. Candidate failures never create stable tags. Serialize promotion; version tags immutable, latest moves only after verified qualification and freshness check. Existing stable tags must not be overwritten. Required jobs may not be skipped, soft-failed or canceled. No claim of reproducible build merely from provenance.

Continuous services and versioned products share the [OCI release record](continuous-release.md). The continuous profile separates original build evidence from current release qualification and publishes a verified component inventory behind one digest.

## Toolchain

Pin Actions to reviewed commit SHAs and tools to exact versions/verified checksums with mise lockfiles for supported platforms; Renovate maintains pins. Production reusable workflow must not trust caller-controlled installer hooks in privileged jobs. Reference may use exact-version upstream installers while lock coverage is being implemented. Base image must be pinned by digest in supported release. Local checks and CI should share semantics. Caches are optimization, never evidence.

## Scaffolding and evolution

Copier template selected by language, with immutable template revision and explicit workflow SHA, minimal caller YAML and local mise tasks. Generated projects own module and application code. Central changes arrive through reviewed workflow-ref updates rather than copying the CI implementation. No template execution hooks or secrets. Validate scaffold output and update behavior in CI. If independently versioned language templates later diverge, split template repositories rather than building a custom generator.

## Trust and release

See [evidence contract](evidence.md). Treat source, input parameters, artifacts and attestations as potentially attacker-controlled until validated. Verify GitHub source repository, commit, protected publication ref, signer repo/workflow and reviewed signer revision, hosted runner and issuer. Scope credentials and avoid arbitrary shell injection. GitHub documents reusable workflows as a route to SLSA Build L3; evaluate isolation and provenance completeness before claiming L3. Public Sigstore transparency metadata is public. Private repos require a separately reviewed supported attestation strategy.

After a release is published, callers may run `release-announce.yml` with the published version. It comments `Released in vX.Y.Z` on every pull request merged in the range since the previous published release and one comment per release on each same-repository issue those pull requests close or reference (`Refs #N`). It uses no labels or milestones, because issue closure remains the acceptance signal. Comments carry a hidden version marker, so reruns do not duplicate them. The job is informational and runs with `continue-on-error`. It needs only `issues: write` and `pull-requests: write` and never touches release state.

Reference implementation is experimental. Stable promotion and full contract conformance are gated by issues and end-to-end positive/negative acceptance, not by existence of YAML.


## Native CLI profile

See [CLI distribution](cli.md) and [ADR-004](adr/004-cli-oci.md). Go CLI uses GoReleaser, ORAS and shared evidence policy; combined canonical packaging remains separately gated.

## Pin updates

`consumer-pins.yml` runs every Monday and opens one pull request per consumer that moves all its `sphr2k/ci` references, including `ci_ref` in its answers files. The same commit brings the template changes of the new revision, such as a permission the caller now needs. [`consumers.json`](https://github.com/sphr2k/ci/blob/main/.github/renovate/consumers.json) lists the repositories. A new consumer is added there and to the Forge grants `ci-consumer-pins-*`.

Template changes come from `copier update`, which Renovate runs for every `.copier-answers*.yml`. If the template conflicts with changes in the repository, the pull request keeps only the new pins and gets a failed status `renovate/artifacts`. Then run `copier update` by hand on the branch. The status is set on every pull request, so a missing one means that the Forge grant lacks `statuses: write`.

A second run two hours later merges the pull requests whose checks have passed. This applies to `sphr2k/flareding` and `sphr2k/neonops`. The others are merged by hand:

- `sphr2k/mcp`: every merge releases and rolls out.
- `sphr2k/platform`: it has several workflows. GitHub shows no check for a workflow that fails to start, for example because the caller lacks a permission, so the pull request looks green. Before merging, check that every expected workflow ran on the head commit.

Two kinds of pins still move by hand: those in `sphr2k/cloud`, together with the Forge policy, and the `platform-kairos` workflows in `sphr2k/platform`.

## Go products

`go.yml` checks and releases one product per call. It plans the version, checks the module, builds, and passes the results to the finalizer. The caller names what it ships:

```yaml
uses: sphr2k/ci/.github/workflows/go.yml@SHA
with:
  directory: projects/platform
  product: platform
  cli: ./cmd/platformctl
  images: ./cmd/platform-operator ./cmd/platform-agent
```

- **Targets:** `cli` takes one Go package, `images` one or more. Only a repository with a single product leaves out `product`. Its image then has the repository's name.
- **OpenTofu provider:** `provider` takes the provider type, such as `quadlet`, and is a product of its own. The module is a builder: `-check` runs all tests, `-version X.Y.Z -output FILE` builds the provider for `GOOS` and `GOARCH`. The package `ghcr.io/OWNER/REPO/terraform-provider-NAME` has the tag `X.Y.Z`, because OpenTofu accepts no leading `v`. Consumers install it with [`oci_mirror`](../specs/quadlet-provider.md#delivery).
- **Names:** a single target is named after its product or repository. Several targets are named after their package directories.
- **Shipped paths:** the whole module except tests, Markdown, `docs`, `hack`, `.github` and tool versions. `not-shipped` lists further exceptions.
- **Several targets** share one signed module check. Pull requests check and build only what they affect.
- **Signatures** come from the called workflows `go-oci.yml`, `go-cli.yml`, `go-tofu-provider.yml` and `release-finalize.yml`, not from `go.yml`.

The [release contract](coordinated-release.md) describes versions, records and retries.

## Cloudflare Workers

`worker.yml` checks and releases a repository's Workers. A single Worker needs one input, `packages`, with its name. The steps are plan, check, policy, [package build](continuous-release.md#original-package-builds), qualification, promotion, version. Pull requests check the title and run `mise run check` with a read-only token. On an unprotected `main` the workflow fails.

- **Several packages:** `adapter` names a repository script that builds them. If `packages` is empty, the check job reads the names from `mise run packages`.
- **Image:** `image` adds one linux/amd64 image to the same release. Pull requests build and smoke-test it.
- **Without versions:** `semver: false` skips plan and version. Every push to `main` releases, identified by commit and digest. `sphr2k/mcp` works this way.
- **Package:** without an adapter, `build-oci-packages.yml` runs `cf build` with the Bun and Node versions from the caller's `mise.toml`. The package holds modules and optional static assets, without source maps and bindings. It accepts Build Output `v0` and `v1`.
- **Policy:** derived from the caller repository, its packages and image, and `job.workflow_sha`. Promotion also authenticates the previous release, so the ci revision that qualified it is accepted as a qualifier if it is on protected `main` of `sphr2k/ci`. It is never accepted as a builder.
- **Version:** a merge that changes `shipped-paths` releases a SemVer version, any other merge releases nothing. `.github` is not a shipped path, so a new ci pin releases nothing by itself. After promotion, `version` adds the tag `vX.Y.Z` to the qualified record and creates the Git tag and an immutable GitHub release. Nothing is rebuilt. The next run completes an interrupted release at its own commit. It finds the record through the commit's `sha-` tag and verifies its qualification again.
- **Interrupted release:** if only `version` failed, use "Re-run failed jobs". Re-running all jobs builds a second record and collides with the commit's `sha-` tag. If the caller's ci pin changed since, re-run the original run. A completed release contains only its original commit, later changes follow with the next run.
- **Notify:** stays a job in the caller, because Forge matches the caller's workflow. It runs only if something was released. The delivery repository pins the record's digest.

## Data

`data.yml` checks and releases data that is rebuilt on a schedule, such as the station index of `sphr2k/mcp`. The caller names the artifact and the directory of its pipeline, whose `mise.toml` has the tasks `check` and `build`. Build writes the files to `dist`. The release has no version. Its record has the tag `NAME-main` next to the repository's other records, so a stack can pin and roll it out like a Worker. Pull requests check and build without releasing.

## Dockerfile OCI candidates

Call `.github/workflows/docker-oci.yml` at a reviewed commit with a Bake
target for linux/amd64 and linux/arm64. The caller owns the Dockerfile and
Bake definition. Pull requests build and smoke-test both entrypoints with a
read-only repository token. A separate public main-branch job publishes the
tested OCI archive to GHCR under a run-specific candidate tag and checks the
registry digest. BuildKit provenance accompanies the index. This candidate
workflow does not grant production promotion or implement the Go release
evidence contract.

### Kairos media builder

`scripts/kairos-media.sh IMAGE@DIGEST FORMAT ARCH SIZE_MB NEW_OUTPUT_DIR` is the
builder behind platform-kairos-media and works for local experiments. Local callers must verify release evidence
separately. Linux Docker with privileged loop-device access is needed for QCOW2;
the host needs qemu-img, jq and OpenSSL (plus xorriso for ISO). QCOW2 uses UEFI
and pre-populates active/passive state (`disk.boot_active=true`), retaining
recovery and upgrade headroom. It emits `artifact.json`, `OCI_IMAGE` and
`SHA256SUMS` alongside the disk. Failed output directories must not be reused.
Artifacts expire after seven days; OCI upload/import belongs to the consumer.
A successful media build is not a cloud-boot claim or an additional consumer
image promotion gate. Disk size must accommodate the selected image and slots;
AuroraBoot can reject insufficient space even within the input bounds.

See [stack delivery](stack-cd.md) for the reusable [tofu-stack](https://github.com/sphr2k/ci/blob/main/.github/workflows/tofu-stack.yml) OpenTofu execution contract and PR/dispatch approval boundary.

### Platform host installation media

The on-demand platform-kairos-media workflow accepts only the protected
platform caller. It verifies the source commit, run, attempt and pinned
Kairos producer through registry provenance before running AuroraBoot.
Generic amd64 yields a BIOS/UEFI ISO. The Pi 4 variant yields an arm64 RAW
disk with firmware and U-Boot. Both include OCI_IMAGE and SHA256SUMS in the
artifact. No host configuration is supplied.
