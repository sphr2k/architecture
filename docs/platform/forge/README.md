# Forge

Forge is a product of `sphr2k/platform` and is released as `forge/vX.Y.Z`. Its source was imported with history from
`sphr2k/forge` at `e7f6bac455c54aef6272f5bb66ce55fd508f3ddc`, which is archived. The Go module path is unchanged.
GitLab remains the independent authority for the production policy and the rollout.

Forge authorizes OCI proxy operations and exchanges verified OIDC workload
identities for scoped GitHub installation tokens, Cloudflare account tokens,
temporary R2 credentials, read-only Doppler service tokens and Oracle Cloud
session tokens.

See the [configuration contract](config/forge/README.md) for policy validation
and example requests. Keep deployment policies and credentials private.

Run `mise run check` in the hosted test environment. The sphr2k/ci workflow at `main` uses ko
to publish signed images for Linux amd64 and arm64. Deployment
approval remains independent of image publication.

The Go tests include isolated HTTP tests of the OCI proxy and the token exchange
against a local registry and OIDC issuer.

### Cloudflare API delegation

The release authority sets `cloudflare.apiBoundary.account` and
`cloudflare.apiBoundary.zone` to lists of exact native permission group names.
An omitted list allows nothing at that scope. Keep token administration and
membership management outside the boundary. Adding a group requires review of
the boundary and the intended principal grants. Neither one alone authorizes
issuance. Forge only resolves selectable groups matching the configured scope.
Discovery does not prove that the parent can delegate the group.

Roll back the policy and image together. R2 grants remain
separate. See [the example policy](https://github.com/sphr2k/platform/blob/main/projects/forge/config/forge/actions.example.yaml).
