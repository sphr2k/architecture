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
| `plan cluster`, `apply cluster` | Preview or bootstrap Cilium, initial credentials and Argo CD through creation of the root Application. |
| `kubeconfig` | Configure local access independently of bootstrap. |
| `plan gitops [--output DIRECTORY]` | Render, validate and compare locally. Optionally export rendered YAML. |
| `apply gitops [--yes]` | Review local changes and publish the confirmed result to Git. |

See the [inventory contract](homelab-inventory.md), [node lifecycle](homelab-nodes.md) and [maintenance protocol](homelab-updates.md).

### Ownership

A plan leaves managed targets unchanged. Apply acts only on its resource and accounts for prior progress. Node apply reports pending restarts and never implicitly reboots a running machine. [Automatic updates](../adr/011-kairos-updates.md) run separately.

Cluster apply discovers the control plane from inventory. Seed from a reviewed, published revision. Never publish local drafts from cluster bootstrap. After handoff both cluster operations only report state. Argo CD owns ongoing reconciliation.

### Cluster credential handoff

Agreed target for bootstrap and recovery. The [bootstrap guide](../homelab/bootstrap.md) describes the released procedure.

1. Resolve the Doppler read-only service token and Argo CD repository credentials from distinct inventory secret references. Use the same provider keys in the rendered ExternalSecrets. Plan reports names and ownership only. Never put values in Git, rendered manifests, arguments, logs or plan output.
2. Before starting reconciliation, create the required namespaces and missing ordinary Kubernetes Secrets. Seed the token field referenced by the ClusterSecretStore and the GitHub App repository Secret with the repository label, Git type and exact inventory URL. Leave both without controller ownership. Validate inputs before writing. On retry preserve existing data and stop on incompatible identities or foreign owners.
3. Argo CD installs External Secrets Operator (ESO), the Doppler ClusterSecretStore and two ExternalSecrets. Each adopts its existing target in place with `creationPolicy: Owner` and `deletionPolicy: Retain`. Keep the repository label and credential fields. Argo CD manages the declarations only. Exclude Redis and Argo CD runtime credentials from this handoff.
4. Verify the store and both ExternalSecrets are Ready, each target retains its UID and references the expected controller UID, and Argo CD can fetch the reviewed revision. Root creation alone does not establish credential handoff. On an existing cluster, seed only missing prerequisites through explicit recovery before enabling adoption.

ESO is the sole ongoing writer. Rotate the service token with overlapping validity. Verify a fresh provider read using the replacement before revoking the previous token. Verify repository rotation with a fresh authenticated fetch. Retain protects against provider deletion. Removing an owning ExternalSecret can garbage-collect the target, so protect both declarations from accidental pruning.

A missing or invalid token cannot repair itself through the store that depends on it. Normal cluster apply remains read-only after handoff. Explicit operator recovery may restore only the named missing or confirmed unusable credential from its inventory reference. Preserve valid credentials, ownership and unrelated data. Refuse foreign owners. Recheck reconciliation and repository access without replaying cluster bootstrap.

### Local GitOps review

Invoke the commands directly without additional mise aliases. Include uncommitted source edits. Compare the rendered result with the configured published branch. Interactive plan and apply offer a complete diff of additions, edits and deletions. Stage the files in a temporary Git workspace. Support the existing VS Code review and a user-selected `$EDITOR`. Clean up after review or publication. An empty plan skips the editor, prompt and push.

Plan never publishes. Apply renders once. After optional editor review ask a separate yes/no question. Closing the editor grants no permission. No or cancellation leaves the destination untouched. The explicit `--yes` flag skips both prompts and the editor. Publish only the prepared tree, stopping if the output or remote baseline changed. Local publication requires no CI run. Argo CD applies the result.

### Migration

Retire the old command surface once all needed behavior and callers, including shipped host images and mise tasks, have migrated. Keep no permanent compatibility aliases.
