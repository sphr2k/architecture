# ci

Reusable language-independent GitHub Actions CI and supply-chain contracts. It covers Go/OCI and Cloudflare Workers in TypeScript.

**Status: specification and experimental reference workflow. No supported release or SLSA level claim yet.** See [architecture](architecture.md), [evidence contract](evidence.md), [decisions](adr/README.md), [agent workflow](https://github.com/sphr2k/ci/blob/main/AGENTS.md) and [GitHub Issues](https://github.com/sphr2k/ci/issues).

Every repository that releases something calls [`product.yml`](architecture.md#products), every repository that rolls something out calls [`deploy.yml`](stack-cd.md). The caller is the same file everywhere and names `main` ([ADR-017](../adr/017-trust-protected-main.md)).

## Bootstrap a Go project

[Copier](https://copier.readthedocs.io/) renders the project files once. They belong to the project afterwards.

```sh
uvx copier copy --vcs-ref main -d language=go -d profile=image -d module=github.com/OWNER/PROJECT gh:sphr2k/ci ./project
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

Review the generated files, commit `mise.lock`, create the repository and [set it up](#set-up-a-repository).

## Set up a repository

Public and private repositories get the same settings:

```sh
# Squash merges carry the pull request title, from which the version is planned.
gh api -X PATCH repos/OWNER/PROJECT -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=PR_BODY \
  -F allow_auto_merge=true -F delete_branch_on_merge=true
gh api -X PUT repos/OWNER/PROJECT/immutable-releases
gh api -X POST repos/OWNER/PROJECT/rulesets --input - <<'JSON'
{"name": "main", "target": "branch", "enforcement": "active",
 "conditions": {"ref_name": {"include": ["~DEFAULT_BRANCH"], "exclude": []}},
 "rules": [{"type": "deletion"}, {"type": "non_fast_forward"},
  {"type": "pull_request", "parameters": {"required_approving_review_count": 0, "dismiss_stale_reviews_on_push": false,
   "require_code_owner_review": false, "require_last_push_approval": false, "required_review_thread_resolution": false,
   "allowed_merge_methods": ["squash"]}},
  {"type": "required_status_checks", "parameters": {"strict_required_status_checks_policy": false,
   "required_status_checks": [{"context": "ci / result", "integration_id": 15368},
    {"context": "ci / title", "integration_id": 15368}]}}]}
JSON
gh api -X POST repos/OWNER/PROJECT/rulesets --input - <<'JSON'
{"name": "Immutable version tags", "target": "tag", "enforcement": "active",
 "conditions": {"ref_name": {"include": ["refs/tags/v[0-9]*"], "exclude": []}},
 "rules": [{"type": "update"}, {"type": "deletion"}]}
JSON
```

A deployment repository has no version tags, no immutable releases and no check `ci / title`. `homelab` sets `strict_required_status_checks_policy` to `true`, so its updates go live one at a time.

For updates, add the repository to the grant of the update run in the Forge policy, and give it a principal for `announce.yml`. Set its variable `FORGE_ORIGIN`.

Pull requests run source checks and require a Conventional Commit title. A merge to `main` that changes the product releases a SemVer version with a GitHub release and a signed record. The first is `v0.1.0`. On an unprotected `main` the run fails. New GHCR packages are private. Make the product package (`PROJECT`, or `PROJECT-cli` for a CLI) public so that it can be deployed. `PROJECT-release` holds the signed record and only needs to be public if others verify it without signing in. Deployments pin the version and digest.

An existing repository takes only the two workflow files, with `-d language=none`. What does not follow from its files goes into [`product.toml`](architecture.md#products).

A Go executable must answer `--version`, and `--build-info` with JSON containing `name`, `version` and `sourceRevision`. Release builds set `main.version` and `main.sourceRevision`. `README.md` and `config/` belong to the product after the first render.

Public repository does not imply an open-source license; license selection remains pending.

## Bootstrap a Cloudflare Worker

```sh
uvx copier copy --vcs-ref main -d language=typescript -d repository=OWNER/PROJECT gh:sphr2k/ci ./project
cd project
git init
mise trust
mise install
mise lock
bun install
mise run check
```

Copier asks whether to add static assets or a SQLite Durable Object. The repository gives the Worker, the package and the stack their name. Commit `mise.lock` and `bun.lock`, publish the repository and [set it up](#set-up-a-repository).

Pull requests require a Conventional Commit title. A merge that changes the Worker releases a version, starting with `v0.1.0`.

The project owns its code, `cloudflare.config.ts` and one mise task, `check`. Attach further checks to that task. There is no build script and no policy file. See the [Worker workflow](architecture.md#cloudflare-workers).

Rollout needs a stack in `sphr2k/cloud`, see [Stacks](../cloud/delivery/README.md#adding-a-stack), and an [entry for that stack](../specs/forge-access.md#policy-for-stacks) in the Forge policy.

## Runners

Jobs of a private repository run on the runners in its variables `RUNNER_SMALL` to `RUNNER_XLARGE`. Only signing always runs on GitHub's runners.

`cictl runner` shows and selects the runner provider without a commit, and restarts runs that still wait for another one. The first `use` adds a repository with `--repo NAME`:

```sh
go run ./cmd/cictl runner status
go run ./cmd/cictl runner use --repo NAME runcloud
```

It sets `RUNNER_SMALL` to `RUNNER_XLARGE`, and `RUNNER_PROVIDER` for steps that only work with one provider.

## Native CLI distribution

See [CLI artifact contract](cli.md). Use Copier with `-d profile=cli`.

## OCI installer for mise

The [mise-oci backend](mise-oci.md) installs CLI artifacts from the OCI profile.
Its Lua entry points live at the repository root so mise can install it from
a pinned Git commit. Plugin tools and tasks use a separate mise environment.

```sh
mise -E plugin install --locked go lua stylua lua-language-server oras gh shellcheck actionlint
mise -E plugin run plugin-ci
```

The [MIT license](https://github.com/sphr2k/ci/blob/main/LICENSE.mise-oci) applies to the imported plugin.
