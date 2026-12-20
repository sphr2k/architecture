# platformctl target specification

Agreed design under [ADR-008](../adr/008-platformctl.md). Check the installed version's help and the [operator guide](../platform/README.md) before running commands.

## Domains

Use `platformctl <domain> <verb> [resource] [name]`. The domain owns inputs and the scope of changes.

| Domain | Responsibility |
| --- | --- |
| `homelab` | First domain. Nodes, cluster bootstrap and GitOps. |
| `cloud` | Planned. Cloud stacks and delivery. |
| `ci` | Planned. Build, qualification and release. |

Define Cloud and CI commands when their behavior is specified. Omit empty command groups. SSH, OCI and secret resolution remain implementation details.

## Homelab

Prefix these commands with `platformctl homelab`. The [inventory](../adr/012-platform-yaml.md) supplies identity, roles, cluster and GitOps target. Kluctl deployments select services. See the [glossary](../../GLOSSARY.md#homelab).

| Command | Behavior |
| --- | --- |
| `get nodes`, `describe node NAME` | List the inventory or inspect one node, including before it joins. |
| `prepare media NAME` | Select, download and verify media and prepare first-boot configuration locally. Writing the device is separate. |
| `plan node NAME`, `apply node NAME` | Preview or converge provisioning, membership and subsequent configuration changes idempotently. |
| `describe cluster` | Report cluster health and handoff status. |
| `plan cluster`, `apply cluster` | Preview or bootstrap Cilium and Argo CD through creation of the root Application. |
| `kubeconfig` | Configure local access independently of bootstrap. |
| `plan gitops [--output DIRECTORY]` | Render, validate and compare locally. Optionally export rendered YAML. |
| `apply gitops [--yes]` | Review local changes and publish the confirmed result to Git. |

### Ownership

A plan leaves managed targets unchanged. Apply acts only on its resource and accounts for prior progress. Node apply reports pending restarts and never implicitly reboots a running machine. [Automatic updates](../adr/011-kairos-updates.md) run separately.

Cluster apply discovers the control plane from inventory. Seed from a reviewed, published revision. Never publish local drafts from cluster bootstrap. After handoff both cluster operations only report state. Argo CD owns ongoing reconciliation.

### Local GitOps review

Invoke the commands directly without additional mise aliases. Include uncommitted source edits. Compare the rendered result with the configured published branch. Interactive plan and apply offer a complete diff of additions, edits and deletions. Stage the files in a temporary Git workspace. Support the existing VS Code review and a user-selected `$EDITOR`. Clean up after review or publication. An empty plan skips the editor, prompt and push.

Plan never publishes. Apply renders once. After optional editor review ask a separate yes/no question. Closing the editor grants no permission. No or cancellation leaves the destination untouched. The explicit `--yes` flag skips both prompts and the editor. Publish only the prepared tree, stopping if the output or remote baseline changed. Local publication requires no CI run. Argo CD applies the result.

### Migration

Retire the old command surface once all needed behavior and callers, including shipped host images and mise tasks, have migrated. Keep no permanent compatibility aliases.
