# ADR-015 — Share one state bucket and keep identity roots out of CD

Status: accepted

Cloud adopts more stacks across several providers. A bucket per stack adds setup without adding isolation, because Forge already scopes state access to a bucket and a directory. One state for all Workers would save configuration but let a stuck lock or broken plan block unrelated services.

## State

- All stacks in the cloud repository share one R2 bucket. Each stack has its own directory and state, whatever provider it targets.
- R2 has no object versions. After each successful apply, the workflow copies the state to a backup directory in the same bucket. A bucket lock on that directory prevents changes for 90 days, then a lifecycle rule expires the copy. The live state stays unlocked.
- Stacks do not read each other's state. They reference shared resources by fixed identifier.
- A shared Worker module and the stack workflow remove repetition. Terragrunt is not used. Reconsider it when stacks need each other's outputs.

## Placement

- An application stack owns its Worker, data bindings, DNS records and OIDC client.
- A small Cloudflare common stack owns resources used by several stacks, zone-wide settings, and OIDC clients for consumers without a cloud stack, such as Homelab. Homelab receives only the issuer and client values.
- There is no global common stack across providers.
- A Worker may live inline in a stack only if it needs no build step and has no dependencies. Everything else comes from a [qualified release](002-release-contract.md). One release can serve several stacks. Each stack declares the components it consumes.

## Identity root

Identity providers, Access groups, and the OIDC clients and policies that Forge trusts form the identity root. Whoever controls it can influence who Forge accepts. It therefore belongs to the [independent Forge authority](003-forge-federation.md).

- A small OpenTofu stack in the Forge project manages it. A person runs it locally. Running it from CD that depends on Forge would be circular.
- Its state has a separate bucket, with credentials that Forge does not issue. Recovery must work while Forge is down.
- Cloud CD never receives permission to change identity providers or Access groups.

## Consequences

One bucket concentrates the effect of a mistake, which the locked copies limit. Existing stacks move one at a time, each with a verified no-op plan.

Cloudflare grants application write access per account, so separate state prevents accidents but is not an enforced boundary between Access applications. Forge owns the assessment of an administrator login that does not depend on it.
