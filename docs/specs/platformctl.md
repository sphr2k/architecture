# platformctl target specification

Agreed design under [ADR-008](../adr/008-platformctl.md). Check the installed version's help and the [operator guide](../platform/README.md) before running commands.

See [Go layout and selective builds](platform-builds.md) for shared packages and artifact boundaries.

## Domains

Use `platformctl <domain> <verb> [resource] [name]`. The domain owns inputs and the scope of changes.

| Domain | Responsibility |
| --- | --- |
| `homelab` | First domain. Nodes, cluster bootstrap and GitOps. |
| `cloud` | Planned. Cloud stacks and delivery. |
| `ci` | Planned. Build, qualification and release. |

Define Cloud and CI commands when their behavior is specified. Omit empty command groups. SSH, OCI and secret resolution remain implementation details.

## Homelab

Prefix these commands with `platformctl homelab`. The [inventory](../adr/012-platform-yaml.md) supplies identity, roles, cluster and GitOps target. Directories in `cluster/` select services. See the [glossary](../../GLOSSARY.md#homelab).

| Command | Behavior |
| --- | --- |
| `get nodes`, `describe node NAME` | List the inventory or inspect one node, including before it joins. |
| `prepare media NAME` | Select, download and verify media and prepare first-boot configuration locally. Writing the device is separate. |
| `plan node NAME`, `apply node NAME` | Preview or converge provisioning, membership and subsequent configuration changes idempotently. |
| `plan edge`, `apply edge` | Check OCI attachment and SSH trust, then preview or reconcile the [standalone edge](homelab-ingress.md#kairos-edge-profile). Staging tools leaves the active update timer unchanged. |
| `describe cluster` | Report cluster health and handoff status. |
| `describe operator`, `describe imageguard`, `describe updates` | Read the DaemonSet and policy resources using the inventory-matched Kubernetes API. Distinguish missing observations and stale generations from successful enforcement. No direct operator or host connection. |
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

1. Resolve the Doppler read-only service token and Argo CD repository credentials from distinct inventory secret references. Only the repository reference is rendered into an ExternalSecret. Plan reports names and ownership only. Never put values in Git, rendered manifests, arguments, logs or plan output.
2. Before starting reconciliation, create the required namespaces and missing ordinary Kubernetes Secrets. Seed the token field referenced by the ClusterSecretStore and the GitHub App repository Secret with the repository label, Git type and exact inventory URL. Leave both without controller ownership. Validate inputs before writing. On retry preserve existing data and stop on incompatible identities or foreign owners.
3. Bootstrap owns the ordinary Kubernetes Secret `external-secrets/doppler-token` with key `token`. Read it from the inventory reference to `DOPPLER_TOKEN`. The ClusterSecretStore consumes it. Never declare an ExternalSecret for this token or grant ESO ownership.
4. Argo CD installs ESO, the ClusterSecretStore and the repository ExternalSecret. Only the repository Secret is adopted in place with `creationPolicy: Owner` and `deletionPolicy: Retain`. Preserve the repository label and credential fields. Protect the declaration from pruning. Redis and runtime credentials remain separate.
5. Check store readiness, the token Secret's lack of controller ownership, repository UID continuity and the matching ExternalSecret owner UID. Verify an authenticated repository fetch. For an existing cluster, seed missing prerequisites through explicit scoped bootstrap before reconciliation.

Rotate the service token explicitly through bootstrap with overlapping validity. Verify a fresh provider read before revoking the old token. ESO handles ongoing repository credential refresh.

A missing or invalid token cannot repair itself through the store that depends on it. Normal cluster apply remains read-only after handoff. Explicit operator recovery may restore only the named missing or confirmed unusable credential from its inventory reference. Preserve valid credentials, ownership and unrelated data. Refuse foreign owners. Recheck reconciliation and repository access without replaying cluster bootstrap.

### Local GitOps review

Invoke the commands directly without additional mise aliases. Include uncommitted source edits. Compare the rendered result with the configured published branch. Interactive plan and apply offer a complete diff of additions, edits and deletions. Stage the files in a temporary Git workspace. Support the existing VS Code review and a user-selected `$EDITOR`. Clean up after review or publication. An empty plan skips the editor, prompt and push.

Plan never publishes. Apply renders once. After optional editor review ask a separate yes/no question. Closing the editor grants no permission. No or cancellation leaves the destination untouched. The explicit `--yes` flag skips both prompts and the editor. Publish only the prepared tree, stopping if the output or remote baseline changed. Local publication requires no CI run. Argo CD applies the result.

### Migration

Retire the old command surface once all needed behavior and callers, including shipped host images and mise tasks, have migrated. Keep no permanent compatibility aliases.
