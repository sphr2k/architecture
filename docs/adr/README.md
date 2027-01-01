# Decision catalogue

These decisions record agreement. See the [current landscape](../current-landscape.md) for operational ownership.

- [ADR-002 — Use OCI digests as release identities](002-release-contract.md)
- [ADR-003 — Keep Forge authorization independent](003-forge-federation.md)
- [ADR-004 — The cloud consumer owns rollout](004-central-cd.md)
- [ADR-005 — Approve an OpenTofu plan once](005-plain-tofu-delivery.md)
- [ADR-006 — Separate architecture, platform artifacts and private desired state](006-repository-boundaries.md)
- [ADR-007 — Run k3s on Kairos with a local control plane](007-local-homelab-platform.md)
- [ADR-008 — One modular Go CLI for Homelab, Cloud and CI](008-platformctl.md)
- [ADR-009 — Scan deployed artifacts periodically](009-periodic-scanning.md)
- [ADR-010 — Separate Kairos media from host access and secrets](010-host-bootstrap.md)
- [ADR-011 — Gate Kairos updates and preserve recovery](011-kairos-updates.md)
- [ADR-012 — Share desired state across GitOps and bootstrap](012-platform-yaml.md)
- [ADR-013 — Centralize English documentation and load agent guides by revision](013-central-documentation.md)
- [ADR-014 — Reconcile node policies and maintenance through one platform operator](014-platform-operator.md)
- [ADR-015 — Share one state bucket and separate changing Forge from using it](015-stack-state-and-identity.md)
- [ADR-016 — One host agent, one operator CLI, one evidence package](016-host-agent-and-shared-evidence.md)
- [ADR-017 — Trust protected main instead of commit pins and private modes](017-trust-protected-main.md)
- [ADR-018 — Three objects and five verbs in platformctl](018-platformctl-objects.md)
- [ADR-019 — Run delivery with cictl and share Go evidence verification](019-cictl.md)
- [ADR-020 — Run the nodes on openSUSE Leap Immutable](020-leap-hosts.md)
- [ADR-021 — Keep the cluster state in T4 with two k3s servers](021-t4-datastore.md)
- [ADR-022 — Manage the VPN accesses of the router with platformctl](022-router-in-platformctl.md)
- [ADR-023 — Replace the dedicated edge with an OCI worker](023-oci-worker.md)
- [ADR-024 — Provision T3OS on stock Ubuntu with cloud-init](024-t3os-cloud-init.md)
- [ADR-025 — Contract-first and local-first Worker applications](025-worker-applications.md)
- [ADR-026 — Maintain classic Hyper for Apple Silicon](026-hyper-macos-arm64.md)
- [ADR-027 — One frontend stack and a Common Shell for Worker applications](027-common-shell.md)

The [CI catalogue](../ci/adr/README.md) retains its original numbering. [Cloud history](../cloud/adr/README.md) maps earlier decisions to shared successors.
