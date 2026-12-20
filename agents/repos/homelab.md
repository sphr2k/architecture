# Homelab

The private inventory, Kluctl sources and deployment files define desired state. Keep secret values in Doppler and External Secrets.

- Before writing or changing tools, scripts, workflow steps or task commands, apply the [tooling language rules](../shared/tooling.md).
- For design, contract or documentation changes, consult [documentation](../shared/documentation.md) and [inventory ownership](../../docs/adr/012-platform-yaml.md).
- For planning, routing or closure, follow [issues](../shared/issues.md) and its triage guide.
- Before kubectl or OIDC login, follow [cluster access](../../docs/homelab/access.md). For initial provisioning, network or recovery work, read [bootstrap](../../docs/homelab/bootstrap.md) or [restore](../../docs/homelab/restore.md) first.
- Work on a topic branch and deliver by PR to main. Before merging, run the [GitOps validation](../../docs/homelab/README.md#validate) against the configured branch and review any changes.
- Use platformctl and Kluctl to render. Publish only when requested. Argo CD owns reconciliation. Never edit generated output manually or apply it directly with Kluctl.
