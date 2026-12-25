# ci

Reusable language-independent GitHub Actions CI and supply-chain contracts. It covers Go/OCI and Cloudflare Workers in TypeScript.

**Status: specification and experimental reference workflow. No supported release or SLSA level claim yet.** See [architecture](architecture.md), [evidence contract](evidence.md), [decisions](adr/README.md), [agent workflow](https://github.com/sphr2k/ci/blob/main/AGENTS.md) and [GitHub Issues](https://github.com/sphr2k/ci/issues).

## Bootstrap a Go project

[Copier](https://copier.readthedocs.io/) renders the project files; the CI implementation remains central. Use a reviewed full commit SHA (both for the template and workflow reference):

```sh
REF=$(gh api repos/sphr2k/ci/commits/main --jq .sha)
uvx copier copy --vcs-ref "$REF" \
  -d language=go -d profile=image -d module=github.com/OWNER/PROJECT \
  -d ci_ref="$REF" gh:sphr2k/ci ./project
cd project
mise trust
mise install
mise lock
go mod tidy
mise run check
```

| Profile | Product |
| --- | --- |
| `image` | One executable as a multi-platform image |
| `cli` | One executable as native archives in OCI |
| `operator` | An image, plus `controller-gen` tasks, a controller-runtime manager and a Kustomize base in `config/` |

Review the generated files, commit `mise.lock` and create the public repository. Whoever creates it sets up releases once:

```sh
gh repo create OWNER/PROJECT --public --source=. --push
# Squash merges carry the pull request title, from which the version is planned.
gh api -X PATCH repos/OWNER/PROJECT -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=PR_BODY
gh api -X PUT repos/OWNER/PROJECT/immutable-releases
gh api -X POST repos/OWNER/PROJECT/rulesets --input - <<'JSON'
{"name": "main", "target": "branch", "enforcement": "active",
 "conditions": {"ref_name": {"include": ["~DEFAULT_BRANCH"], "exclude": []}},
 "rules": [{"type": "deletion"}, {"type": "non_fast_forward"},
  {"type": "pull_request", "parameters": {"required_approving_review_count": 0, "dismiss_stale_reviews_on_push": false,
   "require_code_owner_review": false, "require_last_push_approval": false, "required_review_thread_resolution": false,
   "allowed_merge_methods": ["squash"]}}]}
JSON
gh api -X POST repos/OWNER/PROJECT/rulesets --input - <<'JSON'
{"name": "Immutable version tags", "target": "tag", "enforcement": "active",
 "conditions": {"ref_name": {"include": ["refs/tags/v[0-9]*"], "exclude": []}},
 "rules": [{"type": "update"}, {"type": "deletion"}]}
JSON
```

Pull requests run source checks and require a Conventional Commit title. A merge to `main` that changes the product releases a SemVer version with a GitHub release and a signed record. The first is `v0.1.0`. On an unprotected `main` the run fails. The first release creates two private GHCR packages. Make the product package (`PROJECT`, or `PROJECT-cli` for a CLI) public so that it can be deployed. `PROJECT-release` holds the signed record and only needs to be public if others verify it without signing in. Deployments pin the version and digest.

Existing projects take only the workflow and the answers file, with `-d workflow_only=true`. Copier then asks for the inputs of [`go.yml`](architecture.md#go-products) or [`worker.yml`](architecture.md#cloudflare-workers). In a repository with several products, render once per product:

```sh
uvx copier copy --vcs-ref "$REF" -a .copier-answers.PRODUCT.yml -d workflow_only=true -d product=PRODUCT -d ci_ref="$REF" gh:sphr2k/ci .
```

A Go executable must answer `--version`, and `--build-info` with JSON containing `name`, `version` and `sourceRevision`. Release builds set `main.version` and `main.sourceRevision`. `README.md` and `config/` belong to the product after the first render. `copier update --vcs-ref "$REF" -d ci_ref="$REF"` moves the template and the workflow pins together.

Public repository does not imply an open-source license; license selection remains pending.

## Bootstrap a Cloudflare Worker

```sh
REF=$(gh api repos/sphr2k/ci/commits/main --jq .sha)
uvx copier copy --vcs-ref "$REF" \
  -d language=typescript -d repository=OWNER/PROJECT -d ci_ref="$REF" gh:sphr2k/ci ./project
cd project
git init
mise trust
mise install
mise lock
bun install
mise run check
```

Copier asks whether to add static assets or a SQLite Durable Object. The repository gives the Worker, the package and the stack their name. Commit `mise.lock` and `bun.lock`, publish the repository and set up releases once with the same commands as for a [Go project](#bootstrap-a-go-project). Require the check `worker / check` on `main`.

Pull requests require a Conventional Commit title. A merge that changes the Worker releases a version, starting with `v0.1.0`.

The project owns its code, `cloudflare.config.ts` and one mise task, `check`. Attach further checks to that task. There is no build script and no policy file. See the [Worker workflow](architecture.md#cloudflare-workers).

Rollout needs three more things:

1. A stack in `sphr2k/cloud`, see [Stacks](../cloud/delivery/README.md#adding-a-stack).
2. An [entry for that stack](../specs/forge-access.md#policy-for-stacks) in the Forge policy, and the repository in the grant for `worker.yml`, whose `notify` job starts the rollout.
3. The repository variables `FORGE_ORIGIN` and `DELIVERY_REPOSITORY`.

## Private repositories

A private repository of any language uses [`private.yml`](https://github.com/sphr2k/ci/blob/main/.github/workflows/private.yml). It runs `mise run check` and, if the repository has an image, builds and tests it. On `main` it publishes the tested image with a signed test result.

With `shipped-paths`, a merge that changes those paths publishes all images under the next SemVer version and creates a GitHub release. The pull request titles set the version, and `initial-version` sets the first one. Without `shipped-paths`, images are identified by commit and digest. `sphr2k/aiostreams` is the example.

```sh
REF=$(gh api repos/sphr2k/ci/commits/main --jq .sha)
uvx copier copy --vcs-ref "$REF" -d language=private -d ci_ref="$REF" gh:sphr2k/ci .
```

Copier writes only the workflow and the answers file. Further jobs can follow in the same file; `copier update --vcs-ref "$REF" -d ci_ref="$REF"` keeps them.

[`ci_runner.py`](https://github.com/sphr2k/ci/blob/main/scripts/ci_runner.py) selects the runner provider without a commit. The first `use` adds a repository with `--repo NAME`:

```sh
scripts/ci_runner.py use runcloud --repo NAME
```

It sets `RUNNER_SMALL` to `RUNNER_XLARGE`, and `RUNNER_PROVIDER` for steps that only work with one provider.

## Native CLI distribution

See [CLI artifact contract](cli.md). Use Copier with `-d profile=cli`.

## OCI installer for mise

The [mise-oci backend](mise-oci.md) installs CLI artifacts from the OCI profile.
Its Lua entry points live at the repository root so mise can install it from
a pinned Git commit. Plugin tools and tasks use a separate mise environment.

```sh
mise -E plugin install --locked lua stylua lua-language-server oras gh shellcheck actionlint
mise -E plugin run plugin-ci
```

The [MIT license](https://github.com/sphr2k/ci/blob/main/LICENSE.mise-oci) applies to the imported plugin.
