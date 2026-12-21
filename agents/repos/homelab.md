# Homelab

The private inventory, Kluctl sources and deployment files define desired state. Keep secret values in Doppler and External Secrets.

- Before changing Go integrations (including existing CLI wrappers or flags), tools, scripts, workflows or tasks, apply the [API-first and tooling rules](../shared/tooling.md).
- For design, contract or documentation changes, consult [documentation](../shared/documentation.md) and [inventory ownership](../../docs/adr/012-platform-yaml.md).
- For planning, routing or closure, follow [issues](../shared/issues.md) and its triage guide.
- Before kubectl or OIDC login, follow [cluster access](../../docs/homelab/access.md). For initial provisioning, network or recovery work, read [bootstrap](../../docs/homelab/bootstrap.md) or [restore](../../docs/homelab/restore.md) first.

## Development mode

Active for Homelab until Jan explicitly ends it.

- For requested GitOps changes, publish directly from the working tree with the local mise wrapper and `PLATFORMCTL_DEV_REPO=../platform`. Review the [plan](../../docs/homelab/README.md#validate), then run `.mise/tasks/platformctl homelab apply gitops --yes --refresh`. This is standing approval for that push unless the task is review-only or explicitly defers deployment. Argo CD reconciles the generated YAML. Edit the sources only.
- Iterate locally. Skip optional CI and publish before waiting for a source PR or CI. Check the deployed revision and the changed behavior, then finish the source PR to main.
- Unsigned images are acceptable for intermediate deployments. Identify any still in use at handoff. Keep permanent release and automatic update verification intact.
- Downtime and restarts are acceptable. Choose the fastest direct path. Skip extra work and delays whose only purpose is avoiding disruption. Protect persistent data and credentials.
