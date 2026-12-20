# Coordinated Kairos and k3s updates

M1 target under [ADR-011](../adr/011-kairos-updates.md). Use [inventory](homelab-inventory.md) roles for ordering and models for artifacts. Host-local systemd timers invoke platformctl. One reboot authority per host. This describes the pre-cutover path. The [operator contract](platform-operator.md) replaces timers and Node annotations for cluster members at cutover.

The [dedicated edge](homelab-ingress.md#kairos-edge-profile) shares host inventory and OEM reconciliation. It stays outside Kubernetes membership and coordinated cluster releases.

## Release selection

Resolve the newest eligible stable patch within each selected minor, including the k3s packaging revision. A source rebuild can advance the platform revision with unchanged upstream versions. Build the generic and board images together. Identify a release by both exact versions and the platform revision. Require matching source, approval run and k3s version across the pair.

Issue a separate signed deployment approval automatically after both images qualify under inventory policy. A minor change requires inventory review. Reject downgrades, skipped Kubernetes minors, replayed sequences, untrusted workflows, wrong models and incomplete pairs. Every host independently verifies provenance, approval and its immutable digest. A discovery tag alone grants no permission.

## Maintenance protocol

Use the configured role windows for starting disruptive work. Recheck eligibility just before installation. Confirmation and recovery checks may run outside the window. Disabled updates prevent new transitions. Hold a local lock and persist previous slot, target digest, sequence and boot identity before mutation.

1. The control plane checks API and network health, outstanding worker maintenance and a recent verified restore for this transition. Only an explicit setupWithoutRestore exception during empty-cluster setup waives the restore check. Remove it before migrating apps.
2. Install and reboot once. Confirm a changed boot ID, expected slot and image, healthy k3s at the expected version, Ready Node and ready API. Publish the release, Node UID, boot ID and observed version in the control-plane Node annotation `updates.sphr2k.io/confirmed`. OS-only changes require the same confirmation.
3. A worker reads the named control-plane Node. Require fresh matching confirmation for the paired release. The worker writes `updates.sphr2k.io/request` on its own Node with target release, UID, current boot ID and observed version. It has no authority to drain peers.
4. The control plane selects one Ready, schedulable inventory worker with a matching request. Record cordon ownership and drain respecting disruption budgets. Ignore DaemonSets. Never force eviction or delete local data. Stop on a blocked drain. Re-read both Nodes and use resource-version checks before granting permission.
5. The single `updates.sphr2k.io/permit` on the control-plane Node binds its confirmation, worker target, UID, pre-update boot ID and expiry. Limit validity to 50 minutes. The worker rechecks window, signatures, cordon, identities and permit before starting. An expired permit or changed server boot cannot authorize installation.
6. After reboot the worker verifies its boot, digest, k3s version and readiness and publishes confirmation on its Node. The control plane verifies completion, removes only its own cordon, clears the permit and then considers another worker. Defer remaining workers when the window closes.

## Interruption and rollback

An expired permit does not prove a worker is idle. Freeze further grants while any installation or drain is unresolved. After interruption reconcile journal, actual boot, slot, Node UID and confirmation before resuming. Never repeat an ambiguous write or reboot. On failed boot retain the last confirmed sequence and stop automatic advancement. Verify the previous slot and persistent data compatibility before recovery. A slot rollback cannot restore SQLite or OEM state. Follow the [restore guide](../homelab/restore.md) when necessary.

Exercise OS-only and combined releases, two queued workers, stale identities, a server reboot during coordination, blocked eviction, interrupted install and failed boot. Verify no simultaneous permits, unrelated uncordons or automatic reboot loops.

For guests with local disks and USB devices, follow the [HAOS maintenance contract](homelab-home-assistant.md#access-and-maintenance) before worker drain in M4.
