# Cloud operations

Use the private cloud checkout for stack declarations, pins and deployment details. Live policy and data stay in their respective systems.

- [Deployment architecture](architecture.md)
- [Delivery modules](delivery/README.md)
- [Gateway workflow](stacks/lifehub/README.md)
- [OpenTofu root](stacks/lifehub/tofu/README.md)
- [T3OS host](stacks/t3os/README.md)
- [Original decision paths and current ownership](adr/README.md)

## Local commands

Run them in the cloud checkout. They are Go programs in `tools/`, and mise builds them.

| Command | Purpose |
| --- | --- |
| `mise run forge-grant help` | Get a short-lived R2 session from [Forge](../specs/forge-access.md) after a login with Cloudflare Access. `aws-profile` prints a profile for the AWS CLI that renews it. |
| `mise run buckets` | Compare the buckets for state and backups ([ADR-015](../adr/015-stack-state-and-identity.md#state)) with their lock and lifecycle rules. It changes nothing. |
| `mise run buckets --apply` | Create missing buckets and set their rules. It never deletes a bucket, and reports a live rule that protects more instead of replacing it. It sets a missing or disabled expiry, so older objects under that prefix are then deleted. |

`buckets` reads a Cloudflare API token from Doppler through `fnox.toml`. The standing token has only `Workers R2 Storage Read`, which is all the check needs. For the rare `--apply`, swap in a token with `Workers R2 Storage Write` and a short expiry by hand. The token has a config of its own, so no stack inherits it.
