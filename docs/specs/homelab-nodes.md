# Homelab node lifecycle

M1 target for [platformctl](platformctl.md) under [ADR-010](../adr/010-host-bootstrap.md). See the [inventory](homelab-inventory.md) and [released bootstrap procedure](../homelab/bootstrap.md).

## Managed files

`infrastructure/hosts/*/files` in the Homelab repository contains the files of the hosts. The path in the tree is the path on the host. A node reads `common`, `node`, its role (`server` or `agent`) and its name. A later directory replaces files of an earlier one. A `packages` file next to it lists additional packages.

- **Values:** `{{ host.address }}` and similar names insert public facts of the inventory. An unknown name stops the plan.
- **Private files:** a file that names a secret, such as `{{ k3s.agentToken }}`, has mode 0600. An existing one is compared on the host and never shown. If it differs but still contains all of its secrets, only public settings have changed, for example the endpoint of a tunnel. The plan then shows an update without the content, and apply replaces the file. If a secret differs, the file stays, and the plan reports that it needs a separate rotation. The Docker Hub login may always be replaced, because nothing else has to match it.
- **Registry logins:** `/etc/platform-agent/registries.yaml` holds the logins for registries without anonymous pulls, in the format of the `registries.yaml` of k3s. The kubelet starts `platform-agent credential-provider` before a pull and gets the login for the registry of the image. ImageGuard reads the same file. Both read it every time, so a new login needs no restart. The file exists before k3s starts for the first time.
- **ImageGuard:** the policy for the first start is written only if none exists. The operator owns it afterwards.
- **Modes:** an executable file in the repository is executable on the host. NetworkManager connections get mode 0600.

The programs come from images, checked against the ImageGuard policy. The inventory pins k3s and T4, the cluster manifests pin `platform-agent`. The system-upgrade-controller replaces k3s and T4 later. The agent [updates itself](platform-operator.md#agent-updates), and `apply host` renews the fallback on the host.

## Pi storage and memory

The Pi boots from USB SSD. The root filesystem, T4 and k3s data share the same Btrfs partition. This keeps datastore writes and page reads off the SD card.

The Pi uses 1 GiB of zram at priority 100 before spilling to a 4 GiB swap file at priority 10. When k3s starts, it pulls in `ssd-swap.service` and waits for it to finish. The service creates `/var/swapfile` if absent and activates it only when the configured SSD partition backs `/var`. A boot from the SD card skips this step. If the SSD is replaced, update the device ID in the Pi host files. k3s can start without SSD swap.

The k3s service sets `GOMEMLIMIT=2560MiB` as a soft Go runtime target and `MemoryMax=2900M` as the cgroup memory limit. A separate `MemorySwapMax=3G` lets the kernel move cold pages out of RAM during bursts. T4 sets `MemorySwapMax=0` to avoid swap-in delays when acknowledging replicated writes.

## Reconciliation

1. Write the image from `export media` to the medium. It contains no secret. Verify the machine and its SSH fingerprint at the device.
2. Plan checks name, architecture and version of the operating system. An unreachable or unexpected machine blocks its plan. The comparison requires no secret values.
3. Apply writes files, installs the programs and starts the services. Missing packages go into a new snapshot as the last step and need a restart. Until then, k3s does not start, because it needs its SELinux rules first.
4. A second apply on a converged node makes no changes. Files that nobody manages stay.
5. The first boot resets all units to the presets of openSUSE. Apply therefore checks the units each time: it turns on `chrony-wait` and turns off firewalld, rebootmgr and Cockpit. Only Kured restarts a node.

| Change | Behavior |
| --- | --- |
| First server | T4 starts before k3s and loads the state from the bucket. k3s starts only when T4 holds a cluster, so it can never create an empty one by accident. For a new cluster, start k3s once by hand. |
| Another server | T4 copies the state from the leader or the bucket. The certificate of the servers must contain its address. |
| New agent | Join with the secure join token. Confirm Node identity, Ready, DNS and connectivity across nodes. |
| Agent becomes server, or the reverse | Apply stops the other service of k3s and starts the new one. Pods keep running. The two roles use different tokens, so remove the old token file first. |
| Units, SSH, SELinux rules, kernel modules | Active at once |
| Network, name, module options, systemd settings | Active after a restart of the host, which the plan announces |
| Configuration of keepalived | Active at once. Apply reloads it if it is running. |
| Configuration of k3s and T4, including drop-ins and private files | The plan reports that the service keeps its old flags, until it is restarted |
| Version of the operating system, k3s or T4 | [Updates](homelab-updates.md) |
| Existing name with changed machine identity | Stop. Validate the replacement and retire stale membership before reuse. Never accept a new host key automatically. |

## Membership boundaries

Add nodes through inventory, reconcile generated permissions and topology, then join individually. Removal from inventory alone never drains, deletes or wipes a host. Before retirement stop new maintenance requests, settle outstanding permits, review local data, drain respecting disruption budgets and explicitly remove old membership and join identity. Then reconcile inventory and permissions. Do not reuse stale UID-bound evidence.

Replacement of a server follows [recovery](../homelab/restore.md). Node apply never initializes a second cluster to repair a missing datastore. Cluster apply owns the separate Cilium, credential and Argo CD handoff.

## Workload placement

The host inventory determines node labels. `platform.sphr2k.io/role` says where
ordinary pods run, not which role the node has in k3s: it is `worker` on every
node without a taint, otherwise `control-plane`. k3s itself sets
`node-role.kubernetes.io/control-plane` on every server. Set
`platform.sphr2k.io/location` to `home` or `oci`, `platform.sphr2k.io/streaming=true` on the node at Oracle, `platform.sphr2k.io/ingress=true` on the gateway node and `platform.sphr2k.io/storage-lvm=true` on hosts with LVM.
Match capabilities by value. These scheduling hints confer no privileges.

The k3s configuration supplies registration labels before GitOps starts. platformctl renders
partial Node manifests from the same inventory. Argo CD reconciles role
and capability labels using server-side apply. Set inactive capabilities
to "false" to override stale registration values. Taints come from the
inventory through the k3s configuration. Keep them and Node specs outside GitOps. Disable pruning and cascading deletion. An admission
policy denies Node creation and deletion by the Argo application controller.
Keep the policy identity aligned with its service account. Register new hosts
before publishing their manifests. Retire a host separately when removing it
from inventory.

Disable the packaged CoreDNS and Metrics Server add-ons in k3s. GitOps
owns both complete workloads and their RBAC. Use upstream registry.k8s.io
images covered by the Kubernetes release signer in the initial ImageGuard
snapshot. Bootstrap applies CoreDNS on the first server after Cilium and
before Argo CD. Preserve the kubelet DNS service address. Argo CD reconciles
the same CoreDNS manifests and installs Metrics Server on workers.

Set nodeSelector to a role or capability label. The default is
`worker`, including Argo CD, Envoy Gateway controller and auth callback.
Use `ingress` for the Envoy data plane and `storageLvm` for the LVM CSI
node plugin. Its controller runs on workers. Keep WaitForFirstConsumer
and the driver's openebs.io/nodename topology for all eligible hosts with
the same volume group. Existing local volumes stay bound to their node.

Reserve the node with the taint for cluster services that must keep running while
the other node is away, such as DNS and the Cilium operator.
Only grant the control-plane toleration to these services and essential
node-local DaemonSets (Cilium and its Envoy, platform-operator and Alloy
for local telemetry). Preserve upstream bootstrap tolerations. There is
no allNodes profile. Public ingress and GitOps may pause while the node that
runs them is under maintenance. Keep LAN API access independent of both.
