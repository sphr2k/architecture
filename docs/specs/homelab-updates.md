# Coordinated Kairos and k3s updates

Agreed [operator target](platform-operator.md) under [ADR-014](../adr/014-platform-operator.md). Use [inventory](homelab-inventory.md) roles for ordering and models for artifacts. The [timer and annotation protocol](../adr/011-kairos-updates.md) remains authoritative until cutover.

The [dedicated edge](homelab-ingress.md#kairos-edge-profile) shares host inventory and OEM reconciliation. It stays outside Kubernetes membership and coordinated cluster releases.

## Release selection

Resolve the newest eligible stable patch within each selected minor, including the k3s packaging revision. A source rebuild can advance the platform revision with unchanged upstream versions. Build the generic and board images together. Identify a release by both exact versions and the platform revision. Require matching source, approval run and k3s version across the pair.

Issue a separate signed deployment approval automatically after both images qualify under inventory policy. A minor change requires inventory review. Reject downgrades, skipped Kubernetes minors, replayed sequences, untrusted workflows, wrong models and incomplete pairs. Every host independently verifies provenance, approval and its immutable digest. A discovery tag alone grants no permission.

## Maintenance protocol

The control-plane coordinator reconciles `NodeUpdatePolicy/default`. Status holds observedGeneration, conditions, the pinned target release, the last confirmed sequence and observations per node, and at most one active operation. Retain only current state. Phase is a display value, never a prerequisite for recovery.

1. Check readiness, role windows and [release safeguards](../adr/011-kairos-updates.md). Update the control plane first. Require a changed boot ID, expected slot and digest, expected k3s version, Ready node and ready API before admitting workers, even for OS-only changes.
2. Select workers serially. Record cordon ownership and leave unrelated cordons alone. With exactly one configured worker, delete managed pods gracefully even when a disruption budget would block eviction. With multiple workers, use eviction and honor disruption budgets. Allow emptyDir loss, skip DaemonSets and preserve persistent volumes. Never force deletion of unmanaged pods. A blocked drain prevents installation.
3. Before dispatch, conditionally update status using resourceVersion. Bind the active grant to policy UID, node UID, pre-update boot ID, coordinator boot ID, previous slot, approved sequence, target digest and expiry. Only the successful writer may dispatch once. Never replay a stored grant on restart. Recheck eligibility, identities, window and signatures before execution. Use a transient host lock. No new dispatch while the API is unavailable.
4. The host can complete an accepted install and reboot while the API is down. On return verify the actual boot and health as above. Remove only the owned cordon and clear the active grant. Defer new work outside the window. Changes to spec cannot retarget in-flight work.

## Interruption and rollback

Reconcile current facts after every restart. Read Node UID, boot ID, active and staged Kairos images, running host operation and readiness. Node annotations may carry observations. No host journal or transition history is required.

- Matching healthy target after reboot completes the update even if intermediate status writes were lost.
- An active install continues under observation. A staged target alone does not prove a reboot is safe to repeat.
- Retry discovery and health checks automatically. Replan when non-execution is established and the previous dispatch can no longer run. Expiry alone proves neither.
- If a write or reboot remains ambiguous, expose a specific condition and recheck evidence. Never blindly repeat it. A rollback retains the last confirmed sequence. Missing status after policy recreation requires re-establishing the baseline and checking for outstanding work before dispatch.

For guests with local disks and USB devices, follow the [HAOS maintenance contract](homelab-home-assistant.md#access-and-maintenance) before worker drain in M4.
