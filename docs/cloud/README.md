# Cloud operations

Use the private cloud checkout for stack declarations, pins and deployment details. Live policy and data stay in their respective systems.

- [Deployment architecture](architecture.md)
- [Delivery modules](delivery/README.md)
- [Gateway workflow](stacks/lifehub/README.md)
- [OpenTofu root](stacks/lifehub/tofu/README.md)
- [T3OS host](stacks/t3os/README.md)
- [Original decision paths and current ownership](adr/README.md)

## Local commands

Run them in the cloud checkout.

| Command | Purpose |
| --- | --- |
| `mise run forge-grant help` | Get a short-lived R2 session from [Forge](../specs/forge-access.md) after a login with Cloudflare Access. `aws-profile` prints a profile for the AWS CLI that renews it. |
| `mise run stack plan STACK` | Compare one stack with the live state, with your own logins. It changes nothing. |
| `mise run stack apply STACK` | Apply one stack yourself and copy its state. Needed for changes to Access applications, policies and groups, which [CI may not make](../adr/015-stack-state-and-identity.md#logins-and-issuers). Run it on the branch of the pull request, then run the check again and merge. |
| `mise run buckets` | Compare the buckets for state and backups ([ADR-015](../adr/015-stack-state-and-identity.md#state)) with their lock and lifecycle rules. It changes nothing. |
| `mise run buckets --apply` | Create missing buckets and set their rules. It never deletes a bucket, and reports a live rule that protects more instead of replacing it. It sets a missing or disabled expiry, so older objects under that prefix are then deleted. |

`forge-grant` is a Go program in `tools/`, and mise builds it. `stack` and `buckets` are Python scripts that use the token of your own `cf` login. If there is none, run `cf auth login`.
