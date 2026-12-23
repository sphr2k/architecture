# ADR-015 — Share one state bucket and separate changing Forge from using it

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
- AIOStreams keeps its stack in its own repository and is applied locally. Its renewals cost money and stay manual, it develops its own providers alongside the configuration, and central plans would need the Flux owner key in pull request jobs. Its state still lives in the shared bucket, reached through a personal Forge grant.
- A Worker may live inline in a stack only if it needs no build step and has no dependencies. Everything else comes from a [qualified release](002-release-contract.md). One release can serve several stacks. Each stack declares the components it consumes.

## Logins and issuers

Changing Forge and using Forge are separate. No login accepted by Forge can change Forge.

| Purpose | Who | Login |
| --- | --- | --- |
| Change Forge policy or release | Person | GitLab account and merge request. Forge has no issuer for this. |
| Personal grants for R2, GitHub and the registry | Person | Cloudflare Access with Google |
| Grants for CI and CD | Workflow | GitHub Actions OIDC |
| Open applications | Person | Cloudflare Access with Google, unrelated to Forge |

Direct Google login was tried and dropped, because Google requires a client secret on the workstation. GitLab as an issuer for personal grants would add a second login and a second client for little gain.

Cloud CD can edit Access applications, including the two Forge clients, because Cloudflare grants this per account. Misusing that needs control of cloud main or its runner and a login by the person on a prepared link. It would yield personal grants, never control over Forge. This risk is accepted. Cloud CD never receives permission to change identity providers or Access groups.

## Consequences

One bucket concentrates the effect of a mistake, which the locked copies limit. Existing stacks move one at a time, each with a verified no-op plan.

Cloudflare grants application write access per account, so separate state prevents accidents but is not an enforced boundary between Access applications.
