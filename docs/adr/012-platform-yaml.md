# ADR-012 — Share desired state across GitOps and bootstrap

Status: accepted

Two independently valid inventories could provision one machine and authorize another. Names, roles and addresses matter before the first API start and later in Kubernetes.

The private [platform.yaml](https://github.com/sphr2k/homelab/blob/main/platform.yaml) is the sole source of environment values for both paths. It describes one cluster. `platform` selects distributions, allowed minor lines and update rules. `cluster` identifies the API, context and GitOps target. `hosts` defines names, roles, models, addresses, image pins and access settings. `secrets` names providers. Kluctl deployments select services and applications. Chart-local settings stay with the manifests. Separate component and app lists would duplicate selection. A Kluctl target is a render parameter.

- GitOps renders with platformctl and Kluctl. Templates define structure and general rules. Argo CD consumes plain YAML from homelab-gitops.
- Bootstrap reads the same revision without requiring a running API. It derives access, network, OEM, k3s, update topology and initial seeds. Each node receives only its own inputs.
- Operations use generated configuration. Roles determine order and permissions. Hardware model selects the image. Never bake host names or worker counts into the implementation.

Missing or ambiguous required values stop changes. A renamed worker must change consistently in host configuration and rendered RBAC. A second worker requires no new code path. Validate schema, renderer and bootstrap against the same revision. Keep secrets at the provider. Boot IDs, observed versions, update observations and signed approvals remain runtime evidence outside desired state.

See [bootstrap](010-host-bootstrap.md) and [updates](011-kairos-updates.md).

[ADR-014](014-platform-operator.md) keeps feature-specific policies in Homelab manifests. Render shared inventory fields into resources without maintaining a second copy.
