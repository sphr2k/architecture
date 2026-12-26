# ADR-014 — Reconcile node policies and maintenance through one platform operator

Status: accepted. [ADR-020](020-leap-hosts.md) replaces NodeUpdatePolicy and the coordinated maintenance. ImageGuardPolicy and NodeConfigPolicy stay.

Image verification must survive API outages. Coordinated maintenance needs a single writer for disruptive decisions. Neither requires a permanently running CLI or a separate operator per feature.

Use cluster-scoped resources under `platform.sphr2k.io` and one operator DaemonSet with internal COSI controllers. A host service owns local execution. Share Go packages with platformctl. The API belongs to the platform implementation. Homelab owns policy instances.

A ConfigMap watch also supports reconciliation, but leaves validation of embedded documents to consumers. Typed resources provide admission schemas and explicit ownership of status at the cost of CRD lifecycle, RBAC and API compatibility. Define a kind per independent lifecycle. Keep internal steps in COSI.

Use ImageGuardPolicy, NodeUpdatePolicy and NodeConfigPolicy. Kubernetes status owns update coordination. A second durable journal would require reconciling two stores and still could not atomically commit a host reboot. Accept temporary loss of coordination during API downtime.

NodeConfigPolicy manages small host settings such as sysctls, kernel modules and systemd drop-ins through GitOps. An image needs a reboot for each change, `platformctl apply host` reports no status, and a DaemonSet with a script would hide failures in its logs. The agent keeps its sandbox and applies the files through a transient systemd unit. This is no security boundary, because host root may start any unit. Whoever changes the policy is root on the hosts, which access to the GitOps repository already implies. Settings live in `/run`, so a reboot always returns a host to its image.

This supersedes the coordination transport, local update journal and timer ownership in [ADR-011](011-kairos-updates.md) after cutover. [ADR-012](012-platform-yaml.md) retains shared inventory ownership. [ADR-016](016-host-agent-and-shared-evidence.md) extends the host service to hosts without Kubernetes and defines the shared verification. See the [operator contract](../specs/platform-operator.md).
