# Bootstrap the local k3s cluster

Run from the private Homelab checkout. Use names and addresses from the [inventory](../adr/012-platform-yaml.md). Substitute the desired node name for `$NODE` and the control-plane name for `$SERVER`. Confirm the physical target before any write. See [host trust](../adr/010-host-bootstrap.md).

## Prepare media and first access

1. Exclude static LAN addresses from DHCP. Match the physical LAN MAC to the inventory before rendering. The XPS uses the dock adapter. The seed binds both early boot stages to that adapter. The control-plane address must appear in the API certificate SAN.
2. Run `kairos-media.yml` on platform main for the verified digest in `hosts.<name>.image`. Verify build provenance and select the correct hardware model. Extract the artifact and run `shasum -a 256 -c SHA256SUMS` in the output directory. Stop if `OCI_IMAGE` differs from the inventory.
3. Generate the seed locally. It contains an administrative public key. Protect its integrity.

```sh
umask 077
dir=$(mktemp -d)
platformctl host validate "$NODE" &&
  platformctl host seed "$NODE" > "$dir/10-platform.yaml"
```

For the Pi write RAW to an identified spare SD card. Mount OEM on Linux, copy the seed there as `10-platform.yaml` and unmount before boot. SQLite also lives on the card. Keep backups off the device.

For the XPS write ISO to a separate USB device. Supply the seed on another medium in the live system. Verify the destination and recovery plan at the local console before installation, which overwrites the target. Supply the seed as cloud-config or place it on installed OEM before first boot.

A slot switch retains OEM and persistent mounts. Reverting the slot cannot recover deleted data. For a rebuild use the ISO and fresh seed. Verify boot ID, `COS_ACTIVE`, SSH identity, MAC, `/etc/platform-host`, persistent storage and failed units after every switch. Compare retained AppArmor and Open vSwitch init scripts with the new image before cleanup. Preserve active security services.

## Provision a node

Verify the SSH fingerprint independently at the device and register the checked public key in known_hosts. Use Rig with an SSH agent. Confirm mounts, disk layout and inventory marker before provisioning. Verify image, persistence, file permissions, OEM order and drop-ins in isolation before enabling a new configuration.

The image provides `/usr/bin/k3s`. Units wait for networking and `cos-setup-boot.service`, retry missing persistent mounts at `/usr/local` and `/var/lib/rancher`, and refuse recovery or live boots. Non-blocking startup prevents an OEM dependency cycle. An initial server uses SQLite without an external datastore or cluster-init. Keep its token with a consistent [backup](restore.md).

Configure named providers under `secrets.providers`. Bootstrap resolves the required references. The initial server needs separate server and agent tokens, OIDC issuer and client ID. After startup supply the secure agent token from `/var/lib/rancher/k3s/server/agent-token` to the worker reference through a protected channel. Verify the server CA hash independently. Never pass the server token to a worker.

```sh
platformctl host oem diff "$NODE"
# After checking the target and authorizing provisioning
platformctl host bootstrap "$NODE"
platformctl host oem diff "$NODE"
```

The root-only token and `/var/lib/rancher/k3s/90-private.yaml` must exist before activation. At startup the unit copies the latter to `/etc/rancher/k3s/config.yaml.d/90-private.yaml` with mode 0600. The JSON object contains either a server `kube-apiserver-arg` list with one HTTPS issuer and one client ID, or a worker `server` HTTPS URL without a token-path override. The worker token must include the verified CA hash. After fixing missing inputs, start the appropriate k3s or k3s-agent service. Bootstrap preserves differing private values. Rotate separately.

## Seed Cilium, CoreDNS and Argo CD once

Use a platformctl release with the CoreDNS seed. On an existing server, disabling the packaged add-ons can delete their resources even after Argo CD has adopted them. Keep the reviewed render available locally. If DNS is missing after the restart, apply only its rendered directory through the LAN API with server-side apply and the `argocd-controller` field manager. Verify that Argo CD then restores Metrics Server. Check resolution from a pod and run `kubectl top nodes`.

Check service and API health first. The server may be NotReady before CNI installation. Start Cilium using the API endpoint, containerd CNI directories and k3s Pod CIDR. Apply the rendered CoreDNS component next, then install Argo CD. The initial underlay is the LAN. Use only seeds from the same reviewed [GitOps publication](README.md#review-and-publish-locally). Provide the full reviewed commit and verify checkout origin and revision.

```sh
platformctl host seed-cluster "$SERVER" --gitops-repo "$GITOPS_REPO" --commit "$REVIEWED_SHA"
```

The default checks the server, seeds and root Application through Rig. Only during initial setup repeat with `--apply`. The command installs Cilium, waits for Argo CRDs, and creates missing Redis and repository secrets using the configured GitHub App reference. It preserves existing secrets on retry. Handle rotation separately. After controllers become ready it creates the root Application. Further seed writes are refused. Check the Application revisions and health before proceeding.

## Acceptance and subsequent changes

Verify the control plane and recovery path before joining workers. Check the control-plane NoSchedule taint on the live Node as well as startup options. Limit tolerations to approved system workloads including Cilium and CoreDNS. Inspect actual placement because broad tolerations also match.

Check agents on both nodes, DNS, cross-node pod and service connectivity and recovery after an authorized reboot. From the worker's Cilium health responder network namespace, query the control-plane CoreDNS pod at port 8181 on /ready. Expect HTTP 200 on /metrics via kube-dns ClusterIP port 9153. Check remote endpoints with `cilium-health status` on both nodes.

For later OEM changes compare the managed common and role-specific files with `platformctl host oem diff "$NODE"`. Resolve duplicate filenames. An authorized `platformctl host oem apply "$NODE"` activates changed stages in filename order, persisting each via rename. Unmanaged files remain. Recheck actual service state after partial failure. An empty diff checks files only. New start flags need a planned restart. Rendering alone never changes a host or refreshes an installed seed.
