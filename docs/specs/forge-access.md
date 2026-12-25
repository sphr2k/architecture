# Access through Forge

Agreed target under [ADR-003](../adr/003-forge-federation.md), [ADR-015](../adr/015-stack-state-and-identity.md) and [ADR-017](../adr/017-trust-protected-main.md). It defines how jobs, stacks, workloads and people get short-lived credentials, and which repository owns which part.

Still missing: shared workflows at `main` ([platform#139](https://github.com/sphr2k/platform/issues/139)). Until then the policy and the callers name them by commit, and private repositories need a `mode`.

## Principles

- **Rights exist once, in the Forge policy.** A job asks for what it is granted. It never lists permissions, buckets, repositories or secret configs itself.
- **One client.** GitHub Actions jobs use [`actions/forge`](https://github.com/sphr2k/ci/blob/main/actions/forge/action.yml). No other code exchanges a job's identity.
- **Pull requests read.** Only runs on a protected `main` can hold write access. Forge derives this from the signed event, not from the request.

## Patterns

| Who needs what | How |
| --- | --- |
| An OpenTofu stack plans and applies | An entry under `stacks` in the policy. `deploy.yml` leases everything. |
| A release or a finished rollout starts the update run | The last job of the shared workflow, with a grant to start that run in `ci` |
| The update run opens pull requests everywhere | One principal for the run in `ci`. Its repositories are the ones Renovate serves. |
| A job writes to another repository or to a bucket | A principal with its grant in the policy and a step with `actions/forge` |
| A workload in the cluster reads and writes R2 | Its ServiceAccount token and the AWS SDK's container credentials, see [Cloudflare grants](../platform/forge/config/forge/cloudflare.md) |
| A person | Login with Cloudflare Access, see [ADR-015](../adr/015-stack-state-and-identity.md#logins-and-issuers) |

## Policy for stacks

```yaml
stackDefaults:
  ownerId: "123"
  repositoryId: "456"
  repository: example/infra
  workflow: stacks.yml
  reusable: example/ci/.github/workflows/deploy.yml@refs/heads/main
  stateBucket: example-state
  dopplerProject: infra
stacks:
  web-app:
    dispatch: true
    cloudflare:
      - read: [Workers Scripts Read]
        write: [Workers Scripts Write]
      - zone: <zone ID>
        read: [DNS Read]
        write: [DNS Write]
  vm-host:
    oracle: true
```

Forge expands each entry into ordinary principals and grants and validates them like handwritten ones.

| Principal | Event | Rights |
| --- | --- | --- |
| `<stack>-plan` | Pull request into `main` | Read the state in `<stack>/`, the Doppler config and the `read` permissions |
| `<stack>-apply` | Push to `main` | Also write the state, the `write` permissions, and add copies in `_backup/<stack>/` that it cannot read |
| `<stack>-dispatch` | Manual or automated run on `main`, only with `dispatch: true` | Same as apply |

All stacks share the caller workflow from `stackDefaults`. A job names its stack in the header `Forge-Stack` when it lists and exchanges grants. Forge accepts that only from the shared deploy workflow, but [cannot verify the name itself](delivery-pattern.md#stack-identity). The Doppler config is `prd_<stack>` with underscores in the project from `stackDefaults`, unless the stack sets `doppler: {project, config}`. `r2: {buckets, prefix, actions}` lets an apply use one more R2 directory. Its scripts lease it themselves, plans do not get it. `oracle: true` only allows the exchange. IAM policies in Oracle decide the rights there.

The policy names the deploy workflow once, at `refs/heads/main` of `sphr2k/ci`. A change to the workflow needs no change here.

## Listing grants

`GET /v1/sts/grants` with a GitHub token for the audience `forge-grants` returns what the calling job may request. It issues nothing.

```json
{"grants":[
  {"type":"cloudflare-r2","request":{"account":"…","ttl_seconds":1800,"r2":{"bucket":"example-state","prefix":"web-app/","actions":["HeadObject","GetObject"]}}},
  {"type":"doppler","request":{"project":"infra","config":"prd_web_app"}},
  {"type":"oracle"}
]}
```

`type` is the audience without `forge-`. `request` is a complete body for [that exchange](../platform/forge/config/forge/README.md#github-actions). All Cloudflare API grants of a job arrive as one request. An Oracle request needs the job's own key, so it has no body here. Registry access is not an exchange and is not listed. A job without any principal gets `403`.

## Client

```yaml
permissions:
  id-token: write
steps:
  - uses: sphr2k/ci/actions/forge@main
    with:
      origin: ${{ vars.FORGE_ORIGIN }}
      run: python3 scripts/publish.py
```

- With `run`, only that command gets the credentials. Afterwards the GitHub token is revoked. The other types expire on their own.
- Without `run`, later steps of the job get them. Use this only if another action needs them.
- `stack` names the OpenTofu stack the job runs for. Only the deploy workflow sets it.
- `types` and `r2-prefix` select one grant if the job holds several of a type. Two grants of one type are an error, because they would overwrite each other's variables.
- `secrets` names the values to read from the granted Doppler config. The Doppler token itself is not passed on.

| Type | Variables |
| --- | --- |
| `github` | `GH_TOKEN` |
| `cloudflare-r2` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` |
| `cloudflare-api` | `CLOUDFLARE_API_TOKEN` |
| `oracle` | `OCI_RESOURCE_PRINCIPAL_VERSION`, `OCI_RESOURCE_PRINCIPAL_RPST`, `OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM` |
| `doppler` | The secrets named in `secrets` |

All values are masked. A failed lease stops the job and shows Forge's reason code. There is no fallback to static credentials.

## Ownership

| Repository | Owns |
| --- | --- |
| `platform` | Forge, the policy schema and the stack expansion |
| `ci` | The client, the deploy workflow, the update run, the verification of releases and other shared workflows |
| Private Forge deployment | The policy, so who may do what, and the rights in Oracle |
| `cloud` | Stacks and the Gateway's selection of secrets |

## Adding a stack

1. Add the stack to the policy.
2. Create the Doppler config with `TOFU_PLAN_PASSPHRASE`.
3. Add `stacks/<stack>/tofu` in `cloud`.
