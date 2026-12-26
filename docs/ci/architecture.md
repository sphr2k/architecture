# Architecture

## Goals and boundaries

GitHub-hosted Actions and GHCR are the initial execution and artifact platform. The shared core owns immutable artifact identities, evidence generation, verification and release policy. Language adapters own compilation, native tests, lint, dependency analysis and package-specific build inputs. Go uses mise locally, native Go, gotestsum, golangci-lint and ko. The Worker profile uses mise, Bun, `cf` and Vitest. A general Node adapter does not exist.

The locked `@actions/attest` toolkit generates signed evidence with GitHub
OIDC. ORAS publishes and discovers GHCR referrers. GitHub CLI verifies the
bundles before local policy evaluates the claims. Syft generates SPDX 2.3
inventories. GoReleaser packages CLI archives.
See [ADR-002](adr/002-evidence.md) and [ADR-004](adr/004-cli-oci.md).

## Workflow API

Reusable workflows called at `main` ([ADR-017](../adr/017-trust-protected-main.md)). Signatures and release records contain the exact commit that ran. Go OCI v1 contract: one module in the caller root or the selected relative directory, pure Go static executable, explicit package path relative to the module (default ./cmd/app), Linux amd64/arm64, pinned runtime base, executable accepts --version and exits zero. Future typed inputs may extend test suites; arbitrary shell commands are not signing-policy inputs. The optional Dockerfile backend supports colocated executables on both platforms. It uses the same native smoke, evidence and independent verification chain as the ko backend. Image path is derived from caller repository, not arbitrary supplied registry. For standalone candidates, an optional validated single-segment image name selects a package beneath that repository; coordinated releases retain their existing root image contract. Caller owns repo branch protection, publication authorization and package access. No secrets passed to untrusted PRs; no pull_request_target execution of PR code.

Source checks -> candidate push -> immutable index/child resolution -> per-platform runtime tests -> evidence generation -> independent verification -> stable aliases. Build once; no rebuild on promotion. Candidate tags include run ID and attempt. All downstream steps consume verified digests, never mutable tags. Production evidence jobs do not execute caller code or source config. Separate permissions for read-only checks, package writing, attesting/signing and promotion. Hosted runners only. Candidate failures never create stable tags. Serialize promotion; version tags immutable, latest moves only after verified qualification and freshness check. Existing stable tags must not be overwritten. Required jobs may not be skipped, soft-failed or canceled. No claim of reproducible build merely from provenance.

Continuous services and versioned products share the [OCI release record](continuous-release.md). The continuous profile separates original build evidence from current release qualification and publishes a verified component inventory behind one digest.

## Toolchain

Pin Actions to reviewed commit SHAs and tools to exact versions/verified checksums with mise lockfiles for supported platforms. The [update run](#updates) maintains them. Production reusable workflow must not trust caller-controlled installer hooks in privileged jobs. Reference may use exact-version upstream installers while lock coverage is being implemented. Base image must be pinned by digest in supported release. Local checks and CI should share semantics. Caches are optimization, never evidence.

## Scaffolding and evolution

Copier template selected by language, with minimal caller YAML and local mise tasks. Generated projects own all their files. Central changes take effect through the workflows at `main` rather than by copying the CI implementation. No template execution hooks or secrets. If independently versioned language templates later diverge, split template repositories rather than building a custom generator.

## Trust and release

See [evidence contract](evidence.md). Treat source, input parameters, artifacts and attestations as potentially attacker-controlled until validated. Verify GitHub source repository, commit, protected publication ref, signer repo/workflow and reviewed signer revision, hosted runner and issuer. Scope credentials and avoid arbitrary shell injection. GitHub documents reusable workflows as a route to SLSA Build L3; evaluate isolation and provenance completeness before claiming L3. Public Sigstore transparency metadata is public. Private repositories sign in the same way. Their metadata goes to no public log, because all signatures use GitHub's own Sigstore instance.

Reference implementation is experimental. Stable promotion and full contract conformance are gated by issues and end-to-end positive/negative acceptance, not by existence of YAML.


## Native CLI profile

See [CLI distribution](cli.md) and [ADR-004](adr/004-cli-oci.md). Go CLI uses GoReleaser, ORAS and shared evidence policy; combined canonical packaging remains separately gated.

## Updates

[`updates.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/updates.yml) runs Renovate for every repository that its Forge token reaches. It starts hourly, and after every run on `main` of a product or deployment through `announce.yml`. The [delivery pattern](../specs/delivery-pattern.md#updates) says what merges on its own. [`config.json`](https://github.com/sphr2k/ci/blob/main/.github/renovate/config.json) holds the rules for all repositories. A `renovate.json` in a repository adds only what is special there.

GitHub merges an update as soon as `ci / result` passes. A repository without that required check gets the merge in the next run instead. The Kairos workflows in `sphr2k/platform` keep naming commits and are left out.

## Products

[`product.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/product.yml) is the one entry. It decides from the repository's files what to run:

| Found | Runs |
| --- | --- |
| `cloudflare.config.ts` | [Workers](#cloudflare-workers) |
| `[[go]]` in `product.toml` | [Go products](#go-products), one job each |
| `docker-bake.hcl` at the root, without the above | [Images](#images) |
| `[[data]]` in `product.toml` | [Data](#data), on the caller's schedule or by hand. A pull request that touches it only checks. |
| none of these | `mise run check` |

`product.toml` contains only what does not follow from the files:

```toml
shipped = ["workers"]        # changing these releases a version, default is everything
not-shipped = ["scripts"]    # except these, besides tests and documentation

[image]                      # released together with the Workers
name = "app-image"
bake-file = "docker-bake.hcl"
smoke = ["python3", "/app/smoke.py"]

[[go]]
product = "app"
directory = "projects/app"
images = ["./cmd/server"]

[[data]]
name = "app-index"
directory = "pipelines/index"
```

Unknown keys fail the run. A pull request runs only the Go products and data builds it touches. The job `result` passes if everything that had to run passed, and is the required check of every repository. Products also require the job `title`. It checks the pull request title, which sets the version. It has its own caller, `title.yml`, next to `ci.yml`: GitHub looks for a required check only in the newest run of a workflow file, so an edit must not start `ci.yml`. Changing only the base branch does not build again, the next commit does.

## Go products

`go.yml` checks and releases one product per call. It plans the version, checks the module, builds, and passes the results to the finalizer. `product.toml` names what it ships:

```toml
[[go]]
product = "platform"
directory = "projects/platform"
cli = "./cmd/platformctl"
images = ["./cmd/platform-operator", "./cmd/platform-agent"]
```

- **Targets:** `cli` takes one Go package, `images` one or more. Only a repository with a single product leaves out `product`. Its image then has the repository's name.
- **OpenTofu provider:** `provider` takes the provider type, such as `quadlet`, and is a product of its own. The module is a builder: `-check` runs all tests, `-version X.Y.Z -output FILE` builds the provider for `GOOS` and `GOARCH`. The package `ghcr.io/OWNER/REPO/terraform-provider-NAME` has the tag `X.Y.Z`, because OpenTofu accepts no leading `v`. Consumers install it with [`oci_mirror`](../specs/quadlet-provider.md#delivery).
- **Names:** a single target is named after its product or repository. Several targets are named after their package directories.
- **Shipped paths:** the whole module except tests, Markdown, `docs`, `hack`, `.github` and tool versions. `not-shipped` lists further exceptions.
- **Several targets** share one signed module check. Pull requests check and build only what they affect.
- **Signatures** come from the called workflows `go-oci.yml`, `go-cli.yml`, `go-tofu-provider.yml` and `release-finalize.yml`, not from `go.yml`.

The [release contract](coordinated-release.md) describes versions, records and retries.

## Cloudflare Workers

`worker.yml` checks and releases all Workers of a repository as one version. The steps are plan, check, policy, [package build](continuous-release.md#original-package-builds), qualification, promotion and version. Pull requests run `mise run check` and build every Worker with a read-only token. On an unprotected `main` the workflow fails.

- **Workers:** every directory with a tracked `cloudflare.config.ts` is a Worker and has the name of its directory. A Worker at the root has the name of the repository. The configuration must give the same name.
- **Build:** `bun install --frozen-lockfile` and `cf build` in the Worker's directory, with the tools from the caller's `mise.toml`. Each Worker therefore has its own `package.json` and lockfile. `cf build` uses Vite if the Worker depends on `@cloudflare/vite-plugin`, otherwise Wrangler. Wrangler also builds Python Workers and Workers with a container. A step before the build belongs in `build.command` of `wrangler.config.ts`.
- **Package:** modules, the complete module list and optional static assets, without source maps and bindings. An export names its container, but the image is not in the package. Build Output `v0` and `v1` are accepted.
- **Image:** `[image]` adds one linux/amd64 image to the same release. Pull requests build and smoke-test it.
- **Policy:** derived from the caller repository, its packages and image, and `job.workflow_sha`. Promotion also authenticates the previous release, so the ci revision that qualified it is accepted as a qualifier if it is on protected `main` of `sphr2k/ci`. It is never accepted as a builder.
- **Version:** a merge that changes `shipped-paths` releases a SemVer version, any other merge releases nothing. `.github` is not a shipped path, so a change to the workflow releases nothing by itself. After promotion, `version` adds the tag `vX.Y.Z` to the qualified record and creates the Git tag and an immutable GitHub release. Nothing is rebuilt. The next run completes an interrupted release at its own commit. It finds the record through the commit's `sha-` tag and verifies its qualification again.
- **Interrupted release:** if only `version` failed, use "Re-run failed jobs". Re-running all jobs builds a second record and collides with the commit's `sha-` tag. A completed release contains only its original commit, later changes follow with the next run.

## Images

`images.yml` checks, builds and releases all images of `docker-bake.hcl` under one version. The Bake file gives every image its platforms and its tags with the variable `VERSION`, which is `dev` on a pull request. The task `test:images` tests them before anything is published. Building may run on the repository's own runner and emulates arm64. A separate job on GitHub's runner then signs the provenance of every image and a [release record](coordinated-release.md) that names all of them, at `REPO-release:vX.Y.Z`. The GitHub release comes last.

## Data

`data.yml` checks and releases data that is rebuilt on a schedule, such as the station index of `sphr2k/mcp`. `[[data]]` names the artifact and the directory of its pipeline, whose `mise.toml` has the tasks `check` and `build`. Build writes the files to `dist`. The release has no version. Its record has the tag `NAME-main` next to the repository's other records, so a stack can pin and roll it out like a Worker. Pull requests check and build without releasing.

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

See [stack delivery](stack-cd.md) for how [deploy.yml](https://github.com/sphr2k/ci/blob/main/.github/workflows/deploy.yml) plans and applies OpenTofu stacks, and for its approval boundary.

### Platform host installation media

The on-demand platform-kairos-media workflow accepts only the protected
platform caller. It verifies the source commit, run, attempt and pinned
Kairos producer through registry provenance before running AuroraBoot.
Generic amd64 yields a BIOS/UEFI ISO. The Pi 4 variant yields an arm64 RAW
disk with firmware and U-Boot. Both include OCI_IMAGE and SHA256SUMS in the
artifact. No host configuration is supplied.
