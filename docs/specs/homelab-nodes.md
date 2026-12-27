# Homelab node lifecycle

M1 target for [platformctl](platformctl.md) under [ADR-010](../adr/010-host-bootstrap.md). See the [inventory](homelab-inventory.md) and [released bootstrap procedure](../homelab/bootstrap.md).

The [dedicated edge](homelab-ingress.md#edge) shares the host inventory and the managed files, but stays outside Kubernetes.

## Managed files

`infrastructure/hosts/*/files` in the Homelab repository contains the files of the hosts. The path in the tree is the path on the host. A node reads `common`, `node`, its role and its name, the edge reads `common` and `edge`. A later directory replaces files of an earlier one. A `packages` file next to it lists additional packages.

- **Values:** `{{ host.address }}` and similar names insert public facts of the inventory. An unknown name stops the plan.
- **Private files:** a file that names a secret, such as `{{ k3s.agentToken }}`, is written once with mode 0600. An existing one is compared on the host, never shown and never replaced. The plan reports that it needs a separate rotation.
- **ImageGuard:** the policy for the first start is written only if none exists. The operator owns it afterwards.
- **Modes:** an executable file in the repository is executable on the host. NetworkManager connections get mode 0600.

`platform-agent` and k3s come from the images that the cluster manifests pin by digest, checked against the ImageGuard policy. The system-upgrade-controller replaces k3s later. The agent [updates itself](platform-operator.md#agent-updates), and `apply host` renews the fallback on the host.

## Reconciliation

1. Write the image from `export media` to the medium. It contains no secret. Verify the machine and its SSH fingerprint at the device.
2. Plan checks name, architecture and version of the operating system. An unreachable or unexpected machine blocks its plan. The comparison requires no secret values.
3. Apply writes files, installs the programs and starts the services. Missing packages go into a new snapshot as the last step and need a restart. Until then, k3s does not start, because it needs its SELinux rules first.
4. A second apply on a converged node makes no changes. Files that nobody manages stay.
5. The first boot resets all units to the presets of openSUSE. Apply therefore checks the units each time: it turns on `chrony-wait` and turns off firewalld, rebootmgr and Cockpit. Only Kured restarts a node, and the edge restarts itself.

| Change | Behavior |
| --- | --- |
| New control plane | k3s starts only when its database exists, so it can never create an empty cluster by accident. Restore the database first. For a new cluster, start k3s once by hand. |
| New worker | Join with the secure agent token. Confirm Node identity, Ready, DNS and connectivity across nodes. |
| Units, SSH, SELinux rules, kernel modules | Active at once |
| Network, name, module options, systemd settings | Active after a restart of the host, which the plan announces |
| k3s configuration | The plan reports that k3s keeps its old flags until it is restarted |
| Operating system or k3s version | [Updates](homelab-updates.md) |
| Existing name with changed machine identity | Stop. Validate the replacement and retire stale membership before reuse. Never accept a new host key automatically. |

## Membership boundaries

Add workers through inventory, reconcile generated permissions and topology, then join individually. Removal from inventory alone never drains, deletes or wipes a host. Before retirement stop new maintenance requests, settle outstanding permits, review local data, drain respecting disruption budgets and explicitly remove old membership and join identity. Then reconcile inventory and permissions. Do not reuse stale UID-bound evidence.

Replacement of the sole control plane follows [recovery](../homelab/restore.md). Node apply never initializes a second cluster to repair a missing datastore. Cluster apply owns the separate Cilium, credential and Argo CD handoff.

## Workload placement

The host inventory determines node labels. Use `platform.sphr2k.io/role` with
`control-plane` or `worker`. Set `platform.sphr2k.io/ingress=true` on the
gateway worker and `platform.sphr2k.io/storage-lvm=true` on hosts with LVM.
Match capabilities by value. These scheduling hints confer no privileges.

The k3s configuration supplies registration labels before GitOps starts. platformctl renders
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

Set nodeSelector to a role or capability label. The default is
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
