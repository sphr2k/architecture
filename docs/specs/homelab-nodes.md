# Homelab node lifecycle

M1 target for [platformctl](platformctl.md) under [ADR-010](../adr/010-host-bootstrap.md). See the [inventory](homelab-inventory.md) and [released bootstrap procedure](../homelab/bootstrap.md).

The [dedicated edge](homelab-ingress.md#kairos-edge-profile) shares host inventory and OEM reconciliation. It stays outside Kubernetes membership and coordinated cluster releases.

## Reconciliation

1. Prepare media from the verified model digest. Emit only public first-boot settings. The operator writes media and verifies physical identity and the SSH fingerprint independently.
2. Plan checks identity through Rig, role, model, network adapter, persistent mounts, boot mode and managed files. Report missing, unchanged, drifted, restart required or blocked per stage. An unreachable machine has unknown state. Offline comparison requires no secret values.
3. Apply repeats preflight. Reject changed trust, conflicting host markers, recovery boots and ambiguous storage. Resolve only required private inputs, transfer through stdin and persist root-only. Preserve existing differing private values and report a rotation requirement.
4. Activate managed common and role OEM files in order, persisting each successful stage atomically. Preserve unmanaged files. Recheck actual state after failure. Retry only outstanding work. A second apply on a converged node makes no changes.

| Change | Behavior |
| --- | --- |
| New control plane | Initialize persistent SQLite and server configuration once. Verify API readiness. CNI may still be pending before cluster bootstrap. |
| New worker | Verify cluster CA and join with the secure agent token. Confirm expected Node identity, Ready, DNS and cross-node connectivity after CNI is available. |
| Safe live configuration | Apply only stages with explicit live activation and verify the result. |
| Changed startup flags, boot-only OEM or network identity | Report restart or reprovisioning requirements. Never implicitly reboot, sever the management connection or claim running convergence from file equality. |
| Image or version change | Use the [coordinated updater](homelab-updates.md). |
| Existing name with changed machine identity | Stop. Independently validate the replacement and retire stale membership before reuse. Never auto-accept a new host key. |

## Membership boundaries

Add workers through inventory, reconcile generated permissions and topology, then join individually. Removal from inventory alone never drains, deletes or wipes a host. Before retirement stop new maintenance requests, settle outstanding permits, review local data, drain respecting disruption budgets and explicitly remove old membership and join identity. Then reconcile inventory and permissions. Do not reuse stale UID-bound evidence.

Replacement of the sole control plane follows [recovery](../homelab/restore.md). Node apply never initializes a second cluster to repair a missing datastore. Cluster apply owns the separate Cilium, credential and Argo CD handoff.

## Workload placement

The host inventory determines node labels. Use `platform.sphr2k.io/role` with
`control-plane` or `worker`. Set `platform.sphr2k.io/ingress=true` on the
gateway worker and `platform.sphr2k.io/storage-lvm=true` on hosts with LVM.
Match capabilities by value. These scheduling hints confer no privileges.

OEM supplies registration labels before GitOps starts. Kluctl renders
partial Node manifests from the same inventory. Argo CD reconciles role
and capability labels using server-side apply. Set inactive capabilities
to "false" to override stale registration values. Keep taints and Node
specs outside GitOps. Disable pruning and cascading deletion. An admission
policy denies Node creation and deletion by the Argo application controller.
Keep the policy identity aligned with its service account. Register new hosts
before publishing their manifests. Retire a host separately when removing it
from inventory.

Disable the packaged CoreDNS and Metrics Server add-ons in k3s. GitOps
owns both complete workloads and their RBAC. Use upstream registry.k8s.io
images covered by the Kubernetes release signer in the initial ImageGuard
snapshot. Bootstrap applies CoreDNS on the control plane after Cilium and
before Argo CD. Preserve the kubelet DNS service address. Argo CD reconciles
the same CoreDNS manifests and installs Metrics Server on workers.

Use the shared Kluctl placement maps for nodeSelector. The default is
`worker`, including Argo CD, Envoy Gateway controller and auth callback.
Use `ingress` for the Envoy data plane and `storageLvm` for the LVM CSI
node plugin. Its controller runs on workers. Keep WaitForFirstConsumer
and the driver's openebs.io/nodename topology for all eligible hosts with
the same volume group. Existing local volumes stay bound to their node.

Reserve `controlPlane` for cluster services required during worker downtime
such as DNS and the Cilium operator. Keep the native NoSchedule taint.
Only grant the control-plane toleration to these services and essential
node-local DaemonSets (Cilium and its Envoy, platform-operator and Alloy
for local telemetry). Preserve upstream bootstrap tolerations. There is
no allNodes profile. Public ingress and GitOps may pause during worker
maintenance. Keep LAN API access independent of both.
