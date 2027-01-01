# Access through Forge

Agreed target under [ADR-003](../adr/003-forge-federation.md), [ADR-015](../adr/015-stack-state-and-identity.md) and [ADR-017](../adr/017-trust-protected-main.md). It defines how jobs, stacks, workloads and people get short-lived credentials, and which repository owns which part.

## Principles

- **Rights exist once, in the Forge policy.** A job asks for what it is granted. It never lists permissions, buckets, repositories or secret configs itself.
- **One client.** GitHub Actions jobs use `cictl forge` ([ADR-019](../adr/019-cictl.md)). Stack configuration supplies names and mappings. Only the shared client exchanges the job identity and resolves the requested values.
- **Pull requests read.** Only runs on a protected `main` can hold write access. Forge derives this from the signed event, not from the request.

## Patterns

| Who needs what | How |
| --- | --- |
| An OpenTofu stack plans and applies | An entry under `stacks` in the policy. `deploy.yml` leases everything. |
| A release or a finished rollout starts the update run | The shared `announce.yml`, with a grant to start that run in `ci` |
| The update run opens pull requests everywhere | One principal for the run in `ci`. Its repositories are the ones Renovate serves. |
| A job writes to another repository or to a bucket | A principal with its grant in the policy and a step with `cictl forge` |
| A workload in the cluster reads and writes R2 | Its ServiceAccount token and the AWS SDK's container credentials, see [Cloudflare grants](../platform/forge/config/forge/cloudflare.md) |
| A person | Login with Cloudflare Access, see [ADR-015](../adr/015-stack-state-and-identity.md#logins-and-issuers). [`mise run forge-grant`](../cloud/README.md#local-commands) in `cloud` gets R2 sessions. |

## Policy for stacks

```yaml
stackDefaults:
  ownerId: "123"
  repositoryId: "456"
  repository: example/infra
  workflow: ci.yml
  reusable: example/ci/.github/workflows/deploy.yml@refs/heads/main
  stateBucket: example-state
  dopplerProject: infra
  stateMaxTTL: 2h
stacks:
  web-app:
    cloudflare:
      - read: [Workers Scripts Read]
        write: [Workers Scripts Write]
      - zone: <zone ID>
        read: [DNS Read]
        write: [DNS Write]
  vm-host:
    oracle: true
  vm-worker:
    repositoryId: "789"
    repository: example/hosts
    dopplerProject: hosts
    oracle: true
```

A stack can replace any value of `stackDefaults` and inherits the others. A stack of another repository names both `repository` and `repositoryId`, and `ownerId` if the owner differs. Forge rejects a policy with only half of this identity.

`stateMaxTTL` is how long a job may use the state. Set it above the longest OpenTofu run and at most to `cloudflare.r2MaxTTL`. Without it, a job gets the default of five minutes.

Forge expands each entry into ordinary principals and grants and validates them like handwritten ones.

| Principal | Event | Rights |
| --- | --- | --- |
| `<stack>-plan` | Pull request into `main` | Read the state in `<stack>/`, the Doppler config and the `read` permissions |
| `<stack>-apply` | Push to `main` | Also write the state, the `write` permissions, and add copies in `_backup/<stack>/` that it cannot read |

The stacks of a repository share one caller workflow. A job names its stack in the header `Forge-Stack` when it lists and exchanges grants. Forge accepts that only from the caller and the deploy workflow in the policy of this stack, so a job never gets a stack of another repository. Within a repository, Forge [cannot verify the name itself](delivery-pattern.md#stack-identity). The Doppler config is `prd_<stack>` with underscores in the project `dopplerProject`, unless the stack sets `doppler: {project, config}`. `r2: {buckets, prefix, actions}` lets an apply use one more R2 directory. `applyLeases` in `stack.json` asks for it, plans do not get it. `oracle: true` only allows the exchange. IAM policies in Oracle decide the rights there. They see the repository, the workflow and the event of the job, but not the stack. Stacks of different repositories can therefore have separate compartments. Oracle stacks of one repository share their rights.

The policy names the deploy workflow once, at `refs/heads/main` of `sphr2k/ci`. A change to the workflow needs no change here.

## Listing grants

`GET /v1/sts/grants` with a GitHub token for the audience `forge-grants` returns what the calling job may request. It issues nothing.

```json
{"grants":[
  {"type":"cloudflare-r2","request":{"account":"…","ttl_seconds":7200,"r2":{"bucket":"example-state","prefix":"web-app/","actions":["HeadObject","GetObject"]}}},
  {"type":"doppler","request":{"project":"infra","config":"prd_web_app"}},
  {"type":"oracle"}
]}
```

`type` is the audience without `forge-`. `request` is a complete body for [that exchange](../platform/forge/config/forge/README.md#github-actions). All Cloudflare API grants of a job arrive as one request. An Oracle request needs the job's own key, so it has no body here. A GitHub grant is listed with its exact repository names, because a request cannot contain name patterns. A grant with patterns only is not listed. Registry access is not an exchange and is not listed. A job without any principal gets `403`.

## Client

```yaml
permissions:
  id-token: write
steps:
  - uses: sphr2k/ci/actions/cictl@main
  - env:
      FORGE_ORIGIN: ${{ vars.FORGE_ORIGIN }}
      FORGE_RUN: ./publish
    run: cictl forge
```

- With `FORGE_RUN`, only that command gets the credentials. It is a program and its arguments, separated by spaces. No shell reads it. Afterwards the GitHub token and the Cloudflare API token are revoked. The other types expire on their own.
- Without it, later steps of the job get them. Use this only if another action needs them. End the job with `cictl forge revoke` and `if: always()`, which revokes the Cloudflare API token.
- `FORGE_STACK` names the OpenTofu stack the job runs for. Only the deploy workflow sets it.
- `FORGE_TYPES` and `FORGE_R2_PREFIX` select one grant if the job holds several of a type. Two grants of one type are an error, because they would overwrite each other's variables.
- `FORGE_SECRETS` names the values to read from the granted Doppler config. The Doppler token itself is not passed on.

| Type | Variables |
| --- | --- |
| `github` | `GH_TOKEN` |
| `cloudflare-r2` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` |
| `cloudflare-api` | `CLOUDFLARE_API_TOKEN` |
| `oracle` | `OCI_RESOURCE_PRINCIPAL_VERSION`, `OCI_RESOURCE_PRINCIPAL_RPST`, `OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM` |
| `doppler` | The secrets named in `FORGE_SECRETS` |

All values are masked. A failed lease stops the job and shows Forge's reason code. There is no fallback to static credentials.

## Ownership

| Repository | Owns |
| --- | --- |
| `platform` | Forge, the policy schema and the stack expansion |
| `ci` | The client, the deploy workflow, the update run, the verification of releases and other shared workflows |
| Private Forge deployment | The policy, so who may do what, and the rights in Oracle |
| `cloud` | Its stacks and the Gateway's selection of secrets |
| `homelab` | The stack of its worker at Oracle |

## Adding a stack

1. Add the stack to the policy. For a repository other than the one in `stackDefaults`, add its identity.
2. Create the Doppler config with `TOFU_PLAN_PASSPHRASE`.
3. Add `stacks/<stack>/tofu` in the repository of the stack.
