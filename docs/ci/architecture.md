# Architecture

## Goals and boundaries

GitHub-hosted Actions and GHCR are the initial execution and artifact platform. The shared core owns immutable artifact identities, evidence generation, verification and release policy. Language adapters own compilation, native tests, lint, dependency analysis and package-specific build inputs. Go uses mise locally, native Go, gotestsum, golangci-lint and ko. The Worker profile uses mise, Bun, `cf` and Vitest. A general Node adapter does not exist.

[`cictl`](https://github.com/sphr2k/ci/tree/main/cmd/cictl) contains every decision and every step that is not a pinned upstream action ([ADR-019](../adr/019-cictl.md)). It plans a run, builds and tests artifacts, signs with GitHub OIDC, verifies evidence, releases and rolls out. Syft generates SPDX 2.3 inventories. See [ADR-002](adr/002-evidence.md) and [ADR-004](adr/004-cli-oci.md).

A job uses the `cictl` of exactly the commit that its workflow runs from. [`cictl.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/cictl.yml) publishes and signs a binary for every commit on `main`. Until it exists, or if its signature does not fit, the job builds it.

Most commands also run on a workstation. `cictl` without arguments lists them. This plans a run from recorded inputs, without credentials:

```sh
go run ./cmd/cictl plan --repo ../platform --event-file fixtures/push.json --inventory fixtures/releases.json
```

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

See [CLI distribution](cli.md) and [ADR-004](adr/004-cli-oci.md). Combined canonical packaging remains separately gated.

## Updates

[`updates.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/updates.yml) runs Renovate for every repository that its Forge token reaches. After every run on `main` of a product or deployment, `announce.yml` starts it for the private repositories, which include the deployments. After a release of the evidence module, [`evidence.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/evidence.yml) starts it for all repositories, because `platform` is public. The hourly schedule also covers the public ones, and so does the input `all`. This keeps the run within GitHub's rate limit. If a repository is skipped nevertheless, the run fails. Only the public repositories share a cache of what Renovate has looked up, because a fork of `ci` can read it.

The [delivery pattern](../specs/delivery-pattern.md#updates) says what merges on its own. [`config.json`](https://github.com/sphr2k/ci/blob/main/.github/renovate/config.json) holds the rules for all repositories. A `renovate.json` in a repository adds only what is special there.

A private repository whose registry needs a login names it in the `hostRules` of its `renovate.json`, with `{{ secrets.NAME }}` for the values. `NAME` is a secret in the Doppler config that the Forge policy grants the update run. The run for the private repositories passes that whole config to Renovate and knows neither registry nor names. The public run gets no secrets. If a name is missing, Renovate skips the repository and the run fails.

GitHub merges an update as soon as `ci / result` passes. A repository without that required check gets the merge in the next run instead.

## Products

[`product.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/product.yml) is the one entry. Its first job runs `cictl plan`, which decides for the whole repository what to check, build and release, and says why in the log. The other jobs follow that plan. It starts from the repository's files:

| Found | Runs |
| --- | --- |
| `cloudflare.config.ts` | [Workers](#cloudflare-workers) |
| `[[go]]` in `product.toml` | [Go products](#go-products), one job each |
| `[macos-app]` in `product.toml` | [A macOS app](#macos-apps) |
| `docker-bake.hcl` at the root, without the above | [Images](#images) |
| `[[data]]` in `product.toml` | [Data](#data), on the caller's schedule or by hand, and with `on-push` after a merge that changes it. A pull request that touches it only checks. |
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
on-push = true               # a merge that changes the directory releases it
not-shipped = ["tests"]      # except these, besides documentation
```

Unknown keys fail the run. A pull request runs only the products it touches, see [Go products](#go-products). A run on `main` checks and builds only what it releases, because the pull request has already been checked. A product that cannot be planned fails the run, but does not stop the others. The job `result` passes if everything that had to run passed, and is the required check of every repository. Products also require the job `title`. It checks the pull request title, which sets the version. It has its own caller, `title.yml`, next to `ci.yml`: GitHub looks for a required check only in the newest run of a workflow file, so an edit must not start `ci.yml`. Changing only the base branch does not build again, the next commit does.

## Go products

`go.yml` checks and releases one product per call. Building starts beside the check of the module. Nothing is published or signed before the check has passed. `product.toml` names what it ships:

```toml
[[go]]
product = "platform"
directory = "projects/platform"
cli = "./cmd/platformctl"
images = ["./cmd/platform-operator", "./cmd/platform-agent"]
```

- **Targets:** `cli` takes one Go package, `images` one or more. Only a repository with a single product leaves out `product`. Its image then has the repository's name.
- **OpenTofu provider:** `provider` takes the provider type, such as `cloudflare`, and is a product of its own. The module is a builder: `-check` runs all tests, `-version X.Y.Z -output FILE` builds the provider for `GOOS` and `GOARCH`. The package `ghcr.io/OWNER/REPO/terraform-provider-NAME` has the tag `X.Y.Z`, because OpenTofu accepts no leading `v`. Consumers install it with [`oci_mirror`](../cloud/delivery/README.md). `tofu init` locks the checksum of the current platform only. For another one, add the digest of its archive to the lock file as `zh:<hex>`. `oras manifest fetch --platform darwin/arm64 ghcr.io/OWNER/REPO/terraform-provider-NAME:X.Y.Z | jq -r '.layers[0].digest'` prints it. `tofu providers lock -fs-mirror` writes only `h1:` checksums, which `oci_mirror` does not accept.
- **Names:** a single target is named after its product or repository. Several targets are named after their package directories.
- **Shipped paths:** the whole module except tests, Markdown, `docs`, `hack`, `.github` and tool versions. `not-shipped` lists further exceptions.
- **Module check:** all targets share it. A release signs that it has passed, and the workflows that build the targets publish nothing without this receipt.
- **Pull requests** select by module: documentation runs nothing, tests and files that are not shipped run the check, everything else in the module also builds the CLI or the provider. Images are not built, because the check compiles their code. A change to `product.toml`, `.github`, `mise.toml` or `mise.lock` at the root runs the check of every product and builds every CLI, but no provider.
- **Check of a provider:** if a pull request changes files of its module that are not shipped, except documentation and tests, the check also runs `-check` with the Go that builds the provider. That is the one in `mise.toml` of `sphr2k/ci`, not the one of the product's repository.
- **Signatures** come from the called workflows `go-oci.yml`, `go-cli.yml`, `go-tofu-provider.yml` and `release-finalize.yml`, not from `go.yml`.

The [release contract](coordinated-release.md) describes versions, records and retries.

## Cloudflare Workers

`packages.yml` checks and releases all Workers of a repository as one version. Pull requests run `mise run check` and build every Worker with a read-only token. A release builds the packages in a job without rights, signs them in another and then moves the channel `main` to the new [record](continuous-release.md). On an unprotected `main` the run fails.

- **Workers:** every directory with a tracked `cloudflare.config.ts` is a Worker and has the name of its directory. A Worker at the root has the name of the repository. The configuration must give the same name.
- **Build:** `bun install --frozen-lockfile` and `cf build` in the Worker's directory, with the tools from the caller's `mise.toml`. Each Worker therefore has its own `package.json` and lockfile. `cf build` uses Vite if the Worker depends on `@cloudflare/vite-plugin`, otherwise Wrangler. Wrangler also builds Python Workers and Workers with a container. A step before the build belongs in `build.command` of `wrangler.config.ts`.
- **Package:** modules, the complete module list and optional static assets, without source maps and bindings. An export names its container, but the image is not in the package. Build Output `v0` and `v1` are accepted.
- **Image:** `[image]` adds one linux/amd64 image to the same release. Its Bake file has the target `image`. The image is started without network and write access before it is released. It names neither version nor commit, and the layers of earlier builds are kept under the tag `layers`, so an unchanged image keeps its digest and is not rolled out again.
- **Version:** a merge that changes shipped files releases a SemVer version, any other merge releases nothing. Everything is shipped except tests, `README.md`, `AGENTS.md` and `docs`, unless `product.toml` says otherwise. Other Markdown can be content of a Worker. After the channel has moved, the record also gets the tag `vX.Y.Z`, and the Git tag and an immutable GitHub release follow. Nothing is rebuilt.
- **Interrupted release:** the next run completes it with the original artifacts, also with "Re-run all jobs". It finds the record through the commit's `sha-` tag and verifies it again.

## Images

`images.yml` checks, builds and releases all images of `docker-bake.hcl` under one version. The Bake file gives every image its platforms and exactly one tag with the variable `VERSION`, which is `dev` on a pull request. Building may run on the repository's own runner and emulates arm64.

A release builds the images once and stores them without a tag. The task `test:images` then tests the pulled images, without a login to the registry. If a test fails, nobody follows what was stored. A separate job on GitHub's runner signs the provenance of every image and a [release record](coordinated-release.md) that names all of them, at `REPO-release:vX.Y.Z`. The version tags and the GitHub release come last.

## macOS apps

`app.yml` checks, builds and releases the app that `[macos-app]` names in `product.toml`. Everything runs on Linux. The task `check` also writes `dist/NAME-VERSION-mac-arm64.zip` and takes the version from the variable `VERSION`. It is `dev` on a pull request.

A release publishes that ZIP and its SHA-256 as an immutable GitHub release. Unlike the other products it has no package in GHCR and no signed release record. The files go into a draft first. An interrupted release leaves only that draft, without a Git tag, and the next release of the version replaces it.

CI does not start the app. The repository tests that on a local Mac. No deployment waits for an app, so its runs on `main` do not start the update run. The repository needs no principal for `announce.yml` and no `FORGE_ORIGIN`. The same holds for a repository without a product.

## Data

`packages.yml` also checks and releases data that is rebuilt on a schedule, such as the station index of `sphr2k/mcp`. `[[data]]` names the artifact and the directory of its pipeline, whose `mise.toml` has the tasks `check` and `build`. Build writes the files to `dist`. The directory needs a lockfile, because the inventory has to name at least one package with a version. The release has no version. Its record has the tag `NAME-main` next to the repository's other records, so a stack can pin and roll it out like a Worker. Pull requests check and build without releasing.

Data that follows from the repository alone, such as the archive of `t3os-remix`, sets `on-push = true`. A push to protected `main` then releases it if shipped files have changed:

- **Shipped files:** the whole directory except `docs`, `.github`, `.gitignore`, `product.toml`, `renovate.json`, `README.md` and `AGENTS.md` directly in it. `not-shipped` lists further exceptions, relative to the directory.
- **Comparison:** with the commit in the record that `NAME-main` points to. Without a channel, it is the first release.
- **Failed or overtaken release:** a run stops releasing when `main` has moved on. The next push still compares with the last release, so it includes the missed change. Without a next push, use "Re-run all jobs" or start the workflow by hand.
- **Schedule and manual start** always build and release, as without `on-push`.

See [stack delivery](stack-cd.md) for how [deploy.yml](https://github.com/sphr2k/ci/blob/main/.github/workflows/deploy.yml) plans and applies OpenTofu stacks, and for its approval boundary.
