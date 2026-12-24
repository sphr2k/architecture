# One delivery pattern

Agreed target. It describes how every product and every cloud stack is checked, released and rolled out, so that a repository only declares what it is. `homelab` follows later.

## Criterion: no boilerplate

A file in a product or in `cloud` contains only what differs from other products or stacks.

- What is the same everywhere lives once, in `ci` or in a shared file.
- What follows from a name, a path or another file is derived, not repeated.
- What nobody uses is removed.

GitHub reads triggers, permissions and the pinned `uses:` only in the caller. These are the only exception.

## Two kinds of repositories

| Kind | Chain | Workflows |
| --- | --- | --- |
| Product | check, build, signed release, notify | One per product |
| Deployment (`cloud`) | pin the release, plan, apply | One for all stacks |

A product never deploys itself. A deployment repository never builds artifacts.

## Layers

| Layer | Contains |
| --- | --- |
| Python script in `ci` | Logic. It also runs locally. |
| Composite action in `ci` | One reusable step, such as `actions/forge` |
| Reusable workflow in `ci` | Whole jobs with runner, permissions and signing identity, one workflow per kind of product |
| Caller | Triggers, permissions, the pinned `uses:` and the inputs that differ from the default |

Actions run with the caller's identity. Whatever signs or holds rights in Forge is therefore a reusable workflow. Workflow files contain no logic of their own.

`mise run check` is the only interface for project-specific checks, in every repository and language.

## Products

- **Versions:** a public product releases SemVer versions as described in the [Worker](../ci/architecture.md#cloudflare-workers) and [Go](../ci/architecture.md#go-products) workflows. `sphr2k/mcp` does too, with one version for all its Workers and its image. The option to release Workers without versions goes away.
- **Exceptions:** private repositories identify images by commit and digest, because the release plan needs a protected `main`. Data that is rebuilt on a schedule is identified by digest. `sphr2k/ci` is pinned by commit.
- **Workers:** `ci` builds every Worker of a repository. Each Worker is described next to its code, in the configuration that `cf build` reads. There is no build script in the product. The delivery stack still owns bindings.
- **Station index:** the data build in `mcp` publishes a signed release record like any other product, separate from the Workers' release. A stack in `cloud` rolls it out.
- **Patched providers:** they are products in `platform` and are released with `go.yml`, like the [Quadlet provider](quadlet-provider.md). Stacks install them as a versioned provider.
- **Several images:** `private.yml` tests and publishes all images of a private repository in one call.

## Stacks

`cloud` has three workflows.

| Workflow | Task |
| --- | --- |
| `stacks.yml` | Plans the changed stacks in a pull request and applies them after the merge |
| `autopilot.yml` | Pins new releases and starts their stacks |
| `ci.yml` | `mise run check` |

- A stack is a directory under `stacks/` and an entry in the [Forge policy](forge-access.md#policy-for-stacks). Adding one changes no workflow.
- A stack counts as changed if a file in its directory or in a module or script it uses changed. Pull request and merge select the same stacks.
- Every stack runs as its own job through `tofu-stack.yml`. The rules for [plans, approval and deletions](../ci/stack-cd.md) do not change.
- `tofu-stack.yml` derives directory, state and setup from the stack's name.
- A stack may keep its own setup script. The Gateway does, for its selection of secrets.
- The autopilot and the verification of release records are scripts in `ci`. Deploying a Worker stays with the Worker module in `cloud`.
- Every stack deploys its Workers through that module, the Gateway included.

## Stack identity

All stacks share one caller workflow, so its file name no longer identifies the stack. The job names its stack, and Forge accepts that only from the pinned `tofu-stack.yml`.

This gives up one boundary: Forge can no longer verify independently which stack a job belongs to. That is accepted. A pull request could already change every caller workflow, and it still only gets read access. Forge keeps deriving read or write access from the signed event.
