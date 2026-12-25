# Platform Go layout and selective builds

Agreed target for [platformctl](platformctl.md) and the [operator](platform-operator.md). Keep the schema publication and historical release identities.

## Code ownership

Keep two independent Go modules in platform. No repository-wide Go workspace is required.

- `projects/forge/` owns Forge, its dependencies and its image. No imports across the module boundary.
- `projects/platform/` owns the following paths relative to its module root.

| Path | Responsibility |
| --- | --- |
| `cmd/{platformctl,platform-operator,platform-agent}` | Three thin entry points for the CLI, operator image and native Kairos agent |
| `api/v1alpha1` | Kubernetes policy types, registration and generated Go code for platform.sphr2k.io |
| `internal/cli` | The verbs of `platformctl`. The only package that uses `charmcli`. |
| `internal/resource` | What a kind returns to the verbs: objects, plans and steps. No terminal code. |
| `internal/{host,cluster,app}` | One package per [kind](platformctl.md#kinds) |
| `internal/operator/{runtime,resources,controllers}` | Kubernetes watches, in-memory COSI resources, ImageGuard and node update controllers, status writes |
| `internal/agent/{runtime,rpc,nri}` | Host execution, local RPC server and containerd integration. No second reconciliation engine. |
| `internal/protocol` | Shared local RPC contract and generated bindings |
| `internal/imageguard/{artifact,policy,trust,verify}` | Image resolution, policy evaluation, trust and verification |
| `internal/nodeupdate/{release,eligibility,maintenance,kairos}` | Release verification, eligibility, maintenance decisions and Kairos adapter |
| `internal/{inventory,gitops,kube,ssh,secretref}` | Shared packages with callers importing only what they use |

Translate Kubernetes types at the boundary. Domain logic must compile without CLI, COSI or Kubernetes adapters. Keep host-specific dependencies out of portable CLI builds. Generate CRD schemas from API types and check for drift when those inputs change.

## Build selection

When a shared capability is missing, implement and test it in sphr2k/ci first, then pin the released revision in platform. Consumer workflows only declare product inputs and call reusable workflows. Do not add local change detectors, matrix builders, cache actions or fallback build scripts. Apply this rule to Forge as well.

Platform declares products, target platforms and packaging inputs. CI owns reusable selection, checks, caching and publication. Keep the existing independent Forge and Kairos workflow boundaries. Apply coarse path filters first. Inside the shared module compute one affected-target matrix before scheduling expensive jobs.

| Change | Expected work |
| --- | --- |
| Documentation only | No binary or image jobs |
| Forge source only | Forge checks and image only |
| CLI command only | CLI checks and distribution only, unless a downstream package consumes the changed binary |
| Operator controller only | Operator checks and image only |
| Agent NRI only | Agent checks and Linux binaries, then only consuming Kairos builds |
| Shared verifier | All importing commands and affected tests, no Forge build |
| Test-only input | Affected tests without release builds |
| Packaging recipe only | Repackage its product using verified unchanged inputs |
| Module manifests or Go toolchain | Recheck consumers in the affected module |
| Workflow or build configuration | Recheck the products using that configuration |

Use the PR merge base or push before/after range. Compare both revisions so deletions, renames and removed imports count. Resolve transitive Go dependencies with Go package metadata for each supported OS, architecture and build tag set. Include embedded files, native sources, code generation inputs and test dependencies. Include explicitly declared non-Go inputs such as Dockerfiles, base digests and pinned workflows. If selection is uncertain, expand to all consumers in the affected scope. Report selection reasons and successful empty selections.

Build each selected binary once per target and pass the same bytes to packaging and qualification. Track consumers by actual artifact input. A pinned downstream image changes when its pin advances. A directly embedded binary changes its consumer in the same build. Preserve the [coordinated Kairos pair](homelab-updates.md) and keep the independent edge separate. Never relabel a previous release as built from a new commit.

## Releases

Platform publishes two independent [SemVer products](../ci/coordinated-release.md#several-products-in-one-repository).

| Product | Tag | Artifacts |
| --- | --- | --- |
| Platform | `platform/vX.Y.Z` | `platform-operator` and `platform-agent` images, `platformctl` CLI |
| Forge | `forge/vX.Y.Z` | `forge` image |

A merge to main that changes a product's shipped paths releases that product. A platform release always builds operator, agent and CLI from the same commit, because operator and agent share the local RPC contract. This replaces the affected-target selection on main. Pull requests keep it. Release notes must name RPC contract changes.

All four executables answer `--build-info` with name, version and source commit. Kairos images and rollout keep their own workflows.

## Caching

Extend the shared CI `actions/go-cache` contract for both CLI and OCI jobs. Keep one cache owner per job.

- Share module downloads across commands in a module. Key by module path, Go version, runner platform and the go.mod/go.sum digest.
- Restore compiled packages across commits in compatible scopes. Include module, toolchain, runner, target, build tags, race and CGO settings. Use a revision suffix for immutable saves and a compatible restore prefix. Let Go validate package inputs. Avoid per-command fragmentation and competing cache writers.
- Scope BuildKit layers by product and platform. Keep build contexts narrow. Copy dependency manifests before source where applicable. Keep unrelated source and volatile release metadata out of expensive layers.
- Separate untrusted PR writes from trusted release caches. Never cache credentials, signing outputs or approval decisions. A cache miss must produce a correct clean build. Always execute selected checks and verify release inputs independently of cache hits.

Test the selection table with fixtures including a deleted import and changed embedded file. Compare cold and warm runs using selected jobs, cache hits and elapsed time. No additional permanent benchmark workflow.
