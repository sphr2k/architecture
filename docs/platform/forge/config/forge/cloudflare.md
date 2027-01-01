# Cloudflare grants for infrastructure

## R2 state

POST `/v1/sts/cloudflare/r2` requires the `forge-cloudflare-r2` audience and the configured Cloudflare account. R2 sessions last `cloudflare.r2DefaultTTL` unless the request sets `ttl_seconds`, up to `cloudflare.r2MaxTTL`. Without them, sessions last five minutes and a request may ask for up to 24 hours. Set either only to deviate. `r2MaxTTL` may be at most seven days, Cloudflare's own limit for temporary credentials; a larger value fails policy validation. The REST token route keeps its existing lifetime configuration.

An issuer for people (for example one Cloudflare Access application) declares `people: true` and may hold grants of several credential types. Declare `usages: [sts, cloudflare-r2, cloudflare-api, doppler]` (any subset) instead of `usage`. `oci` stays a separate issuer and audience, because registry tokens pass through container clients. Bind each principal to a person with a `condition`, and name the buckets exactly: `buckets: [name]` or `buckets: [first, second]` in one grant. An R2 grant without `prefix` covers every key of its buckets; a request without `prefix` gets a session for the whole bucket. The only bucket wildcard is `buckets: ["*"]` for R2, which names every bucket of the account for the grant's prefix and actions. It must be the only bucket in its grant, and only an issuer with `people: true` may hold it or a grant without prefix. GitHub Actions and static `jwksUri` issuers cannot set `people: true`.

A grant can set its own longest session with `maxTTL`, in whole seconds and at most `r2MaxTTL`. Without it, `r2MaxTTL` applies. Only grants that allow the requested lifetime count towards a request. For OpenTofu stacks, `stateMaxTTL` in the policy sets it, see [Policy for stacks](../../../../specs/forge-access.md#policy-for-stacks). A grant authorizes the listed actions on all keys beneath that prefix, so reserve the directory for one stack.

Synthetic policy entry and one matching request:

```yaml
- principal: deploy
  cloudflare:
    r2:
      buckets: [example-state]
      prefix: production/network/
      actions: [HeadObject, GetObject, PutObject, DeleteObject]
      maxTTL: 2h
```

```json
{
  "account": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "r2": {
    "bucket": "example-state",
    "prefix": "production/network/",
    "actions": ["GetObject", "PutObject", "DeleteObject"]
  },
  "ttl_seconds": 7200
}
```

Use the global R2 S3 endpoint and pass all three returned credential fields to the S3 client. Forge locally signs the account, endpoint audience, exact bucket, one prefix, explicit actions and expiration. R2 enforces the claims and the parent token's permissions. Expiry is absolute UTC, and each exchange requires a valid workload identity. Budget for state persistence and unlocking before expiry. [Cloudflare R2 temporary credentials](https://developers.cloudflare.com/r2/api/s3/temporary-credentials/)

For an OpenTofu S3 backend using the default workspace, put both the state key and its `.tflock` beneath the granted prefix. OpenTofu uses `PutObject` to persist state and conditionally acquire a lock, `GetObject` to read state and the lock, and `DeleteObject` to unlock. R2 supports atomic `If-None-Match: *` writes. The state needs `HeadObject`, `GetObject`, `PutObject` and `DeleteObject`. OpenTofu's workspace discovery may attempt `ListObjectsV2` and explicitly tolerates `AccessDenied` for the default workspace. Grants for stacks contain neither listing nor multipart operations, so named workspaces are not discovered. [OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/), [OpenTofu workspace discovery](https://github.com/opentofu/opentofu/blob/main/internal/backend/remote-state/s3/backend_state.go), [R2 conditional operations](https://developers.cloudflare.com/r2/api/s3/conditional-operations/)

## R2 for Kubernetes workloads

`GET /v1/sts/cloudflare/r2/BUCKET/PREFIX/` serves the same R2 session in the format of [AWS container credentials](https://docs.aws.amazon.com/sdkref/latest/guide/feature-container-credentials.html). AWS SDKs load and renew it themselves, so a workload needs no helper and no stored key:

```sh
AWS_CONTAINER_CREDENTIALS_FULL_URI=https://FORGE/v1/sts/cloudflare/r2/databases/neon/home-01/
AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE=/var/run/secrets/forge/token
```

The file is a projected service account token with the audience of the cluster's issuer in the policy. SDKs send it as a bare `Authorization` value without `Bearer`. They cannot request actions, so the session gets every action the policy grants on that prefix. It lasts 12 hours, or less if `r2MaxTTL` or the `maxTTL` of one of these grants is lower.

```yaml
issuers:
  - id: example-cluster
    issuer: https://kubernetes.default.svc.cluster.local
    jwksUri: https://jwks.example.com/openid/v1/jwks
    audiences: [forge-r2]
    usages: [cloudflare-r2]
principals:
  - id: neon-storage
    issuer: example-cluster
    condition: "claims.sub == 'system:serviceaccount:databases:home-storage'"
grants:
  - principal: neon-storage
    cloudflare:
      r2:
        buckets: [databases]
        prefix: neon/home-01/
        actions: [HeadObject, GetObject, ListObjectsV2, PutObject, CopyObject, DeleteObject, DeleteObjects, CreateMultipartUpload, UploadPart, CompleteMultipartUpload, AbortMultipartUpload]
```

## REST permission matrix

POST `/v1/sts/cloudflare/token` requires the `forge-cloudflare-api` audience and the configured account. Each `api` entry contains native `permissions` and, for a zone resource, an exact `zone` ID. Forge resolves the exact native name and scope to the ID returned by Cloudflare's account permission-group API. A group must be selectable and unambiguous. Forge compares the issued token's policies and expiry against the request before returning it. Missing groups and unsupported scopes fail closed. A policy with a permission for API tokens in `apiBoundary` does not load. [Cloudflare account permission groups](https://developers.cloudflare.com/api/accounts/tokens/permission-groups/methods/list/)

DELETE `/v1/sts/cloudflare/token` with the issued token as bearer revokes it and returns `204`. Holding the token is the proof, no identity token is needed. Forge remembers a hash of each token it issued and answers any other value with `404 unknown_token`. After a restart it no longer knows older tokens, and they last until they expire. R2 sessions cannot be revoked one by one.

The audit events `forge.cloudflare.exchange` and `forge.cloudflare.revoke` contain the `token_id`, which Cloudflare's audit log also shows.

| Operations | Resource | Read-only plan | Writes | Effective reach |
| --- | --- | --- | --- | --- |
| Discover KV namespaces | Account | `Workers KV Storage Metadata Read` | `Workers KV Storage Write` | Metadata read covers account namespaces. Write also covers KV contents. [Namespace API](https://developers.cloudflare.com/api/kv/namespaces/methods/list/) |
| Read KV values or list keys | Account | `Workers KV Storage Read` | `Workers KV Storage Write` | Namespace and key operations across the selected account. [KV keys API](https://developers.cloudflare.com/api/kv/keys/methods/list/) |
| List R2 buckets | Account | `Workers R2 Storage Metadata Read` | `Workers R2 Storage Write` | Metadata read covers bucket discovery. Write also administers bucket configurations and permits object operations. [R2 bucket list](https://developers.cloudflare.com/api/r2/buckets/methods/list/), [R2 permissions](https://developers.cloudflare.com/r2/api/tokens/) |
| Read bucket configuration and manage bucket lifecycle rules | Account | `Workers R2 Storage Read` | `Workers R2 Storage Write` | These groups cover all buckets and their objects under the selected account. [R2 permissions](https://developers.cloudflare.com/r2/api/tokens/), [R2 lifecycle](https://developers.cloudflare.com/r2/buckets/object-lifecycles/) |
| Manage Access apps and Managed OAuth | Account | `Access: Apps Read` | `Access: Apps Write` | Applies to account Access applications. [Managed OAuth API](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/managed-oauth/) |
| Manage reusable Access policies | Account | `Access: Policies Read` | `Access: Policies Write` | Applies to account Access policies. [Policy API](https://developers.cloudflare.com/api/zero-trust/access/policies/methods/list/) |
| Manage Access app settings or operations requiring the combined group | Account or exact zone | `Access: Apps and Policies Read` | `Access: Apps and Policies Write` | Combined app and policy scope across the selected resource. [Cloudflare permission catalog](https://developers.cloudflare.com/fundamentals/api/reference/permissions/), [Access app settings](https://developers.cloudflare.com/api/go/resources/zero_trust/subresources/access/subresources/applications/subresources/settings/methods/update/) |
| Manage Access service tokens | Account | `Access: Service Tokens Read` | `Access: Service Tokens Write` | Write can manage Access machine identities, including creating service tokens with their own lifetime. [Access service tokens API](https://developers.cloudflare.com/api/zero-trust/access/service-tokens/methods/get/) |
| Manage MCP portals, servers and portal mappings | Account | `MCP Portals Read` | `MCP Portals Write` | Applies across account portals and servers. Separate Access and exact-zone DNS grants may be needed for related app policy or DNS changes. [MCP portal API](https://developers.cloudflare.com/api/mcp/portals/methods/update/), [MCP server API](https://developers.cloudflare.com/api/mcp/servers/methods/list/) |

A plan's native read groups and an apply's write groups are distinct grant entries. Scope expansion within a listed native group requires independent policy approval. Single-namespace, per-key, single-portal and single-application restriction for these API operations is unsupported. Forge denies unknown group names, broad Zero Trust permissions, Cloudflare API-token administration, and account member management. R2 state access uses the S3 exchange with a distinct audience.

Offline tests exercise the signed R2 state and lock flow against a fixture and check native permission discovery, policy matching, expiry, cleanup and redaction against mock REST exchanges. Provider enforcement and pinned OpenTofu compatibility require a separately authorized integration test.
