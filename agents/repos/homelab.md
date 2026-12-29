# Homelab

The private inventory, `cluster/`, the CUE definitions in `schema/` and deployment files define desired state. Read [cluster/README.md](https://github.com/sphr2k/homelab/blob/main/cluster/README.md) before changing manifests. People write block-style YAML only; CUE stays in `schema/`. A document with `apiVersion: homelab/v1` and `kind: App` is ours: platformctl renders it, and it never reaches the cluster. The numbers in directory and file names are Argo CD sync waves. Keep secret values in Doppler and External Secrets.

- Before changing Go integrations (including existing CLI wrappers or flags), tools, scripts, workflows or tasks, apply the [API-first and tooling rules](../shared/tooling.md).
- For design, contract or documentation changes, consult [documentation](../shared/documentation.md) and [inventory ownership](../../docs/adr/012-platform-yaml.md).
- For planning, routing or closure, follow [issues](../shared/issues.md) and its triage guide.
- Items labelled `backlog` are parked by Jan. Leave them out of reports, open points and suggestions unless Jan asks about them ([rule](../shared/issues.md#backlog)).
- Before kubectl or OIDC login, follow [cluster access](../../docs/homelab/access.md). For initial provisioning, network or recovery work, read [bootstrap](../../docs/homelab/bootstrap.md) or [restore](../../docs/homelab/restore.md) first.

## Development mode

Active for Homelab until Jan explicitly ends it.

- For requested GitOps changes, publish directly from the working tree with the `platformctl` that `mise install` provides. Set `PLATFORMCTL_DEV_REPO=../platform` only to try an unreleased CLI. Review the [plan](../../docs/homelab/README.md#validate), then run `mise run platformctl -- apply apps --yes`. It publishes all apps, or only the named one with `apply app NAME`. This is standing approval for that push unless the task is review-only or explicitly defers deployment. Argo CD reconciles the generated YAML. Edit the sources only.
- Iterate locally. Skip optional CI and publish before waiting for a source PR or CI. Confirm the change is deployed, then finish the source PR to main. Automatic updates wait while a published branch is not merged. Merging publishes `main` again.
- Bring `origin/main` into the branch before publishing. Publishing replaces the whole rendered state, so an older branch takes back what others have changed.
- Unsigned images are acceptable for intermediate deployments. Identify any still in use at handoff. Keep permanent release and automatic update verification intact.
- ImageGuard runs in `enforce` mode, also while development mode is active. An image starts only if the [policy](../../docs/homelab/imageguard.md) has a signer that verifies it or lists it as unsigned. Add the entry together with a new image. Never list an image as unsigned to get past a failed signature. When you replace an image, publish the new entry next to the old one and drop the old one only with the merge. Until then, a publication of `main` brings the old image back. If ImageGuard blocks it, Argo CD itself may not start and cannot repair the cluster.
- Downtime and restarts are acceptable. Choose the fastest direct path. Skip extra work and delays whose only purpose is avoiding disruption. Protect persistent data and credentials.
- Verify by use. Deploy, use the change, and fix what breaks: in a homelab a failure surfaces in operation. Run no end-to-end tests, evidence collection, drills or receipts, and keep tests to the focused few a change needs.
- Work to the requirements Jan and the documentation state. Ask Jan before adding a gate, check or prerequisite of your own, such as a restore proof before an update.
