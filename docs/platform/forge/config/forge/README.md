# Forge configuration contract

Forge serves the OCI reverse proxy, STS and health endpoints from one Go
HTTP listener. Release policies and broker credentials belong outside the source repository.

Set `POLICY_FILE` to an immutable forge/v1 document. Run
`forge validate <policy-file>` for offline schema, reference, binding,
permission and CEL checks. Runtime startup also performs OIDC discovery,
initializes configured issuers and requires `PUBLIC_URL`.

The registry proxy runs only if the policy contains an `oci` grant. It then
requires `GHCR_PAT`, and `GHCR_USERNAME` defaults to oauth2. Without such a grant
`/v2/` answers 404 and Forge needs no registry credentials.

GitHub STS requires `GITHUB_APP_ID`
and a private key in `GITHUB_APP_PRIVATE_KEY_B64` or `GITHUB_APP_PRIVATE_KEY`.
Existing [OCI and STS policies](https://github.com/sphr2k/platform/blob/main/projects/forge/config/forge/policy.example.yaml) require no Cloudflare
credentials. An issuer whose identities are people declares `people: true`. Without
it, they count as workloads. Such an issuer lists its `usages`, for
example `[sts, cloudflare-r2, cloudflare-api, doppler]`, and may hold grants of
those types. `oci` and `github-actions` stand alone in their own issuer. See
[Cloudflare grants](cloudflare.md).

People's ID tokens are short-lived. A client may send the access token of the
same login in the `Forge-Access-Token` header next to the bearer ID token. Forge
then accepts the ID token past its expiry if both come from the same issuer and
subject, the access token's `client_id` is the ID token's audience, and both were
issued within one minute. Claims come from the ID token; the identity expires
with the access token. Group changes therefore take effect at the next login.
Only issuers with `people: true` accept pairs. GitHub Actions and static `jwksUri`
issuers cannot set it.
[`mise run forge-grant`](../../../../cloud/README.md#local-commands) is the client for people. It requests R2 sessions.

## GitHub Actions

[Example policy](https://github.com/sphr2k/platform/blob/main/projects/forge/config/forge/actions.example.yaml) uses synthetic IDs and shows the
default Cloudflare limits. Replace all example identities and resources
under independent review. Enable only the audiences the workflow needs.

| Audience | Method and path | Result |
| --- | --- | --- |
| forge-grants | GET /v1/sts/grants | [Grants of the job](../../../../specs/forge-access.md#listing-grants), no credentials |
| forge-github | POST /v1/sts/github/token | GitHub installation token |
| forge-doppler | POST /v1/sts/doppler/token | token, expires_at |
| forge-oracle | POST /v1/sts/oracle/token | token, expires_at |
| forge-oci | Registry operations under /v2/ | Authorized GHCR proxy, if the policy has an `oci` grant |
| forge-cloudflare-api | POST /v1/sts/cloudflare/token | token, expires_at |
| forge-cloudflare-r2 | POST /v1/sts/cloudflare/r2 | access_key_id, secret_access_key, session_token, expires_at |

Jobs use the [shared client](../../../../specs/forge-access.md#client). OpenTofu stacks are described under [`stacks`](../../../../specs/forge-access.md#policy-for-stacks), see the [example policy](https://github.com/sphr2k/platform/blob/main/projects/forge/config/forge/stacks.example.yaml).

Forge handles every exchange in the same order: identity, body, grant, capacity,
issue, audit. It reads a body only after it has verified the identity, takes at
most 64 KiB and 20 seconds, and issues nothing once the identity has expired.
Each audit event has the same fields. `requested` holds what a valid request
asks for, also if it is denied. `outcome` is `allowed` or the error code of the answer. A 429 always carries
Retry-After. A GitHub request may name only repositories within the grants, even
if it asks for organization permissions alone.

The registry proxy forwards only what it has parsed completely: tags, manifests,
referrers, blobs, uploads and mounts. It refuses every other path, method or
parameter, and also `DELETE`. Each operation writes the audit event
`forge.registry.operation` with the same fields as an exchange. `requested`
holds the repository, the action and the source of a mount.

Forge writes its logs to stdout. With `OTEL_EXPORTER_OTLP_ENDPOINT` it also sends
them over OTLP, together with metrics. `OTEL_EXPORTER_OTLP_HEADERS` holds the
credential and `OTEL_SERVICE_NAME` the name. The metrics are
`forge.operation.duration` by event and outcome and those of the Go runtime. If
the endpoint does not answer, Forge still issues credentials and reports
`telemetry delivery failed` on stdout. It repeats a batch that the endpoint
refused for the moment for up to 15 minutes. A crash or a longer outage loses
events there, but not on stdout.

Use job-level `id-token: write` only in approved jobs. Request a fresh
GitHub OIDC token for the exact audience just before use. Send it as a
Bearer credential to STS with application/json. Keep secrets in process
memory, disable tracing, mask values before invoking tools and never put
credentials in logs, job outputs, artifacts or persistent registry config.
Use the returned expiry to plan a new exchange for long jobs.

The Actions issuer uses discovery and a single audience per JWT. All
principals require the configured owner and repository IDs, repository,
exact branch, event, workflow filename and CEL condition. Set environment to require a named environment.
The branch must be protected, in public and private repositories alike. A missing
protection claim fails closed. Only a job for a pull request has no protected ref,
so all its grants must be read-only.

For a reusable workflow add `reusable`. Both caller and job workflow must match.

| `reusable` | Accepted job |
| --- | --- |
| `owner/repo/.github/workflows/file.yml@refs/heads/main` | Calls the workflow at `main` |
| `owner/repo/.github/workflows/file.yml@<commit>` | Calls exactly this commit |
| `owner/repo/.github/workflows/file.yml` | Calls it at `main` or at any commit. The protected caller decides. |

Naming `main` trusts everyone who can merge there
([ADR-017](../../../../adr/017-trust-protected-main.md)). A policy cannot establish the
review of checked-out code or supplied inputs. Validate claims on the actual consumer
before activation.

For plans on pull requests:

```yaml
event: pull_request
ref: refs/heads/main
workflow: ci.yml
reusable: example/ci/.github/workflows/shared.yml@refs/heads/main
```

Here `ref` names the base branch. The job must carry `ref`
`refs/pull/<n>/merge`, the matching `base_ref` and the caller `workflow_ref`
at that merge ref. The pull request could change its caller, so the policy has to
name `main` or a commit in `reusable`. The job runs unreviewed code. Read-only means
Cloudflare API permissions ending in ` Read`, R2 `GetObject`,
`HeadObject` and `ListObjectsV2`, OCI `pull`, GitHub `read`, Doppler and
Oracle, whose IAM policies must limit pull requests to reading.
A read grant still exposes what it can read to that code.

Policies written before Forge v0.8.0 used `mode` and `commit`. Forge now rejects both.

Choose one event per principal. A schedule is opt-in and takes the same
grants as push and dispatch. Use a separate principal for push or workflow_dispatch.
`runnerEnvironments` is optional. With a list, which names exactly one of
`github-hosted` and `self-hosted`, Forge rejects jobs on the other class.
Without it, Forge accepts both, so a repository can change its runner provider
without a policy change. The signed
[runner_environment claim](https://docs.github.com/en/actions/reference/security/oidc)
cannot distinguish individual self-hosted runner pools.

## Doppler exchange

See the [isolated policy example](https://github.com/sphr2k/platform/blob/main/projects/forge/config/forge/doppler.example.yaml). The request
contains only the exact project identifier and config name.

```json
{"project":"sample","config":"dev"}
```

The broker requests [read-only service tokens](https://docs.doppler.com/reference/service_tokens-create)
with Unix expiry. Policy sets a whole-second TTL of 1–300 seconds.
Requests cannot change access or lifetime. The response includes the
fresh token and its UTC expiry. A service token may expose workplace
metadata, project config and environment names, and config logs.
Keep unrelated trust domains in separate projects.

Only a configured Doppler broker needs `DOPPLER_ISSUER_TOKEN` and
`DOPPLER_STATE_FILE`. Confine the issuer to the broker. Its permissions
can exceed all delegated grants. Use a private, persistent writable
directory with file locking and atomic rename. All issuers for a workplace
must use the same ledger and its adjacent `.lock` file. Persist both together. Independent disks
do not coordinate.
The ledger stores reservation names, deadlines and cooldowns without
credentials. Reserve before issuing and keep ambiguous reservations
through expiry plus 30 seconds. A reported missing expiry holds a slot
until manual reconciliation. After storage loss, stop issuance
and reconcile outstanding tokens before initializing a replacement.

Set `tokenBudget` (1–49) below the [workplace limit](https://docs.doppler.com/docs/platform-limits)
after allowing for other clients and operational headroom. A full budget,
quota rejection or upstream throttle returns 429. Respect Retry-After.
Do not retry ambiguous issuance automatically. Audit events name the requested
scope, also of a denied request, but no invalid input, upstream bodies or tokens.

To rotate, suspend issuance, replace the issuer through the independent
secret authority, preserve the ledger and revoke the old issuer. Remove
grants to stop new exchanges. Revoke outstanding service tokens separately
or wait for expiry. Reconcile any unexpectedly non-expiring token manually.
Before activation, separately authorize a disposable project test for
exact response fields, own-config reads, sibling and foreign config denial,
write denial, expiry and revocation. Never use production secrets as fixtures.

## Oracle exchange

See the [policy example](https://github.com/sphr2k/platform/blob/main/projects/forge/config/forge/oracle.example.yaml).
Only GitHub Actions jobs can hold the grant `oracle: true`. It allows the
exchange. What the token may do is decided by IAM policies in Oracle.

The job creates a temporary RSA key of at least 2048 bits and requests two
GitHub tokens, one with audience `forge-oracle` as the Bearer credential and
one with the audience that the Oracle trust accepts:

```json
{"subject_token":"<GitHub token for Oracle>","public_key":"<Base64 DER SubjectPublicKeyInfo>"}
```

Both tokens must come from the same job. Forge authorizes the first one,
Oracle verifies the second one and evaluates its claims. The returned
resource principal session token lasts 20 minutes and works only with the
job's private key. Tools read it from the environment, OpenTofu with
`auth = "ResourcePrincipal"` in the `oracle/oci` provider:

| Variable | Value |
| --- | --- |
| `OCI_RESOURCE_PRINCIPAL_VERSION` | `2.2` |
| `OCI_RESOURCE_PRINCIPAL_RPST` | Returned token |
| `OCI_RESOURCE_PRINCIPAL_PRIVATE_PEM` | Private key in PEM format |
| `OCI_RESOURCE_PRINCIPAL_REGION` | Region, for tools without their own setting |

The identity domain needs two objects:

- A confidential OAuth client with the client credentials grant and no
  roles. Its ID is `oracle.clientId`, its secret `ORACLE_CLIENT_SECRET`.
- An identity propagation trust of type `JWT` for the GitHub issuer that
  names this client. Set `subjectType` to `Resource`, `allowImpersonation` to
  true, `impersonatingResource` to the value of `oracle.resourceType`, and
  `clientClaimName` `aud` with the audience for Oracle.

The trust passes on at most three claims. Use `ext_repository`,
`ext_job_workflow_ref` and `ext_event_name`. Forge checks everything else,
such as branch, caller workflow and the commit of the reusable workflow. An
IAM policy then reads:

```text
allow any-user to read instance-family in compartment example where all {request.principal.type = 'identityfederateddomainapp', request.principal.ext_repository = 'example/infra', request.principal.ext_job_workflow_ref = /example\/ci\/.github\/workflows\/shared.yml@*/, request.principal.ext_event_name = 'pull_request'}
```

Escape slashes in a pattern. Oracle otherwise rejects the policy with
"Invalid parameter". Oracle's `rpst_exp` counts minutes, although some
Oracle articles use seconds. Forge requests 20 and refuses a longer lifetime.

A refused exchange returns `oracle_upstream_error`. The audit log names
Oracle's status and error code.

## Cloudflare exchanges

A single account is configured. Each request must name it. Optional
`ttl_seconds` is a positive integer. Policy durations use Go syntax.
REST defaults to 15 minutes with a one-hour maximum and a 24-hour
configuration ceiling. R2 sessions default to five minutes and may be requested
for up to 24 hours; `cloudflare.r2DefaultTTL` and `cloudflare.r2MaxTTL` change that, up to
seven days. A grant can set a shorter limit (see [Cloudflare grants](cloudflare.md)). Times in responses are UTC RFC3339.

REST example for the fixture:

```json
{"account":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","api":[{"permissions":["Account Settings Read"]}],"ttl_seconds":600}
```

Each entry selects account permissions or names one exact zone ID with
`zone`. Forge resolves allowlisted selectable groups by native name and
scope. All requested resource and permission pairs require grants. No
wildcards or token management. Configure one account-owned `CLOUDFLARE_API_TOKEN`
with Account API Tokens Read and Edit and Workers R2 Storage Edit.
When the cloudflare section is present, startup requires successful account
token verification. Verification establishes identity and active status.
It does not prove that the configured permissions are sufficient.
REST grants also require permission discovery and an initial inventory pass.
Use one issuing process. Rotation changes the ownership signature, so
reconcile before replacing this root. Review failed revocations manually.

R2 example for the fixture:

```json
{"account":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","r2":{"bucket":"example-state","prefix":"production/network/","actions":["GetObject"]}}
```

Forge uses the verified token ID as the R2 access key ID and the lowercase
SHA-256 hex digest of the token value as the parent secret in memory.
Rotating the root affects REST cleanup and all derived R2 sessions.
Keep consumer grants limited to required resources. Local signing targets the
global account S3 endpoint. Without a prefix, a grant or request covers the whole bucket.
Otherwise prefixes are directories ending in
a slash. Each path segment uses ASCII letters, digits, dot, underscore
or hyphen and cannot be a relative navigation segment. Pass all three
credential fields to the S3 client.

Each successful exchange issues fresh credentials. A JWT can be reused
until expiry. Cloudflare exchanges share a per-principal fixed one-minute
window and concurrency cap. Account token creation serializes inventory
checks and reserves capacity for uncertain outcomes. A 429 includes
Retry-After. A failed create may still have consumed quota. Do not retry
ambiguous writes automatically. Periodic cleanup deletes only expired
tokens with verified ownership. Watch structured audit outcomes, inventory
and cleanup failures. Removing a grant does not revoke a delivered token.
