# Platform Go layout and selective builds

The package layout describes the code of [platformctl](platformctl.md) and the [operator](platform-operator.md). Build selection and releases describe what `cictl plan` does. Keep the schema publication and historical release identities.

## Code ownership

Each directory under `projects/` is an independent Go module. No module imports another, and no repository-wide Go workspace is required.

- `projects/forge/` owns Forge, its dependencies and its image.
- `projects/cloudflare-provider/` builds a patched OpenTofu provider from pinned upstream source and an overlay.
- `projects/platform/` owns the following paths relative to its module root.

| Path | Responsibility |
| --- | --- |
| `cmd/{platformctl,platform-operator,platform-agent}` | Three thin entry points for the CLI, operator image and native agent |
| `api/v1alpha1` | Kubernetes policy types, registration and generated Go code for platform.sphr2k.io |
| `internal/cli` | The verbs of `platformctl`. The only package that uses `charmcli`. |
| `internal/resource` | What a kind returns to the verbs: objects, plans and steps. No terminal code. |
| `internal/{host,cluster,app,router}` | One package per [kind](platformctl.md#kinds). Each builds its own Kubernetes clients. |
| `internal/operator/{runtime,resources,observer,policy,nodeconfig}` | Kubernetes watches, in-memory COSI resources, the observation of boots and versions, the ImageGuard and NodeConfig controllers, status writes |
| `internal/agent/{rpc,nri,guard,verify,identity,credentialprovider,nodeconfig,peer}` | Host execution, local RPC server and containerd integration. `verify` checks images with the shared evidence module, `identity` maps a container to its image. `cmd/platform-agent` wires them together. No second reconciliation engine. |
| `internal/protocol` | Shared local RPC contract: hand-written HTTP with JSON over a Unix socket |
| `internal/imageguard` | The ImageGuard rules and their evaluation |
| `internal/{inventory,gitops,ssh,secretref,buildinfo}` | Shared packages with callers importing only what they use |

Translate Kubernetes types at the boundary. Domain logic must compile without CLI, COSI or Kubernetes adapters. Keep host-specific dependencies out of portable CLI builds.

### Generated API code

The types in `api/v1alpha1` are the source of the CRD schemas in `config/crd` and of `api/v1alpha1/zz_generated.deepcopy.go`. A pinned `controller-gen` generates both, and the results are committed. `mise run check` fails if they do not match the types. A pull request that changes the types or the generated files always runs this check, because it [selects the module](#build-selection).

## Build selection

When a shared capability is missing, implement and test it in `sphr2k/ci` first. Platform calls the workflows there [at `main`](../adr/017-trust-protected-main.md). Consumer workflows only declare product inputs and call reusable workflows. Do not add local change detectors, matrix builders, cache actions or fallback build scripts. Apply this rule to Forge as well.

[`product.toml`](https://github.com/sphr2k/platform/blob/main/product.toml) declares one product per module. The [product workflow](../ci/architecture.md#products) runs `cictl plan`, which selects whole modules by the paths that changed. It does not look at Go packages or their imports: a change to the agent also builds `platformctl`. This can run too much, but needs no list of dependencies.

### Pull requests

| Change | Runs |
| --- | --- |
| Only Markdown or the `docs` directory of a module | Nothing |
| Only tests (`_test.go`, `testdata`), with or without documentation | `mise run check` of the module |
| Anything else in `projects/platform`, such as source, `go.mod` or an embedded file | Its check and the build of `platformctl` |
| Anything else in `projects/forge` | Its check |
| `upstream.lock`, `transform.go`, `extensions/` or another shipped file in `projects/cloudflare-provider` | Its check and the build of the provider |
| `main.go`, `go.mod` or `go.sum` in `projects/cloudflare-provider`, which `not-shipped` lists | Its check and `-check`, which applies the overlay to upstream and tests it |
| `product.toml`, `mise.toml`, `mise.lock` or `.github` at the root | Checks of all modules and the build of `platformctl` |
| Other files outside the modules, such as the root `README.md` | Nothing |

- **Images** are not built, because the check compiles the same module.
- **Comparison:** the merge commit of the pull request is compared with its first parent, the base. Deleted files count, and a renamed file counts with both names. If the comparison fails, all modules run their checks and builds.
- **Reasons:** the log of the plan names the reason for each product. The required job `result` also passes if nothing had to run.

### Runs on main

The table does not apply to `main`. For each product, the plan looks at the commits since its last release. If one of them changed a [shipped path](../ci/architecture.md#go-products), the run checks the module, builds all its artifacts and releases them. Otherwise nothing runs for that product, because the pull request has already been checked. An interrupted release is completed before a new one starts. The shared files at the root are not shipped, so a change to them alone releases nothing.

Each artifact is built once per target, and exactly those bytes are published. Never relabel a previous release as built from a new commit.

## Releases

Platform publishes three independent [SemVer products](../ci/coordinated-release.md#several-products-in-one-repository).

| Product | Tag | Artifacts |
| --- | --- | --- |
| Platform | `platform/vX.Y.Z` | `platform-operator` and `platform-agent` images, `platformctl` CLI |
| Forge | `forge/vX.Y.Z` | `forge` image |
| Cloudflare provider | `cloudflare-provider/vX.Y.Z` | `terraform-provider-cloudflare` |

A merge to main that changes a product's shipped paths releases that product. A platform release always builds operator, agent and CLI from the same commit, because operator and agent share the local RPC contract. Release notes must name RPC contract changes.

`platformctl`, `platform-operator`, `platform-agent` and `forge` answer `--version` with `<name> <version>`, and `--build-info` with name, version and source commit.

## Caching

CLI, image and check jobs use the shared [`actions/go-cache`](https://github.com/sphr2k/ci/blob/main/actions/go-cache/action.yml) of `sphr2k/ci`. Keep one cache owner per job.

- Share module downloads across commands in a module. Key by module path, Go version, runner platform and the go.mod/go.sum digest.
- Restore compiled packages across commits. The key holds the operating system, architecture, Go version, module, the `scope` of the workload, an optional `writer` and the commit. Jobs of one scope that run side by side, such as one per image, each save their own archive and restore the latest of their own, then of the scope. Go validates the package inputs itself, so target, build tags, race and CGO settings are not in the key.
- Only pushes to the default branch save compiled packages. Pull requests restore them and write nothing.
- `ko` builds the images, so there are no image layers to cache.
- Never cache credentials, signing outputs or approval decisions. A cache miss must produce a correct clean build. Always execute selected checks and verify release inputs independently of cache hits.

The [tests of the plan](https://github.com/sphr2k/ci/blob/main/internal/plan/plan_test.go) cover the selection table, including a deleted file and a changed embedded file. Compare cold and warm runs using selected jobs, cache hits and elapsed time. No additional permanent benchmark workflow.
