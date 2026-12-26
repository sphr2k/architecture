# Bootstrap the local k3s cluster

Run from the private Homelab checkout. Use names and addresses from the [inventory](../adr/012-platform-yaml.md). Substitute the desired node name for `$NODE` and the control-plane name for `$SERVER`. Confirm the physical target before any write. See [host trust](../adr/010-host-bootstrap.md).

## Prepare media and first access

1. Exclude static LAN addresses from DHCP. Match the physical LAN MAC to the inventory. The XPS uses the dock adapter. The control-plane address must appear in the API certificate SAN.
2. Download the image of openSUSE Leap 16.1 Immutable from [get.opensuse.org](https://get.opensuse.org/leap/) and verify its checksum: `Base` for x86-64, `RaspberryPi` for the Pi.
3. Write the first-boot configuration. It contains the network, SSH access and the name, but no secret.

```sh
platformctl export media "$NODE" --to "$NODE-media"
```

4. Write the image to the SD card or a USB device. Copy the directory `combustion` to a second USB device with a FAT file system named `COMBUSTION`, and attach both for the first boot.

Combustion runs once, before the first start of the system.

> **Untested on our hardware.** The nodes were set up by hand. An earlier attempt on the XPS, with an own script on a partition of the same USB device, ended with a black screen and without SSH. The cause is unknown. The plain image started on the same device.

If the first boot hangs or SSH does not answer, write the plain image again without the second device. Attach a screen and keyboard, set the root password in the dialog, then enter the network with `nmtui` and your public key in `/root/.ssh/authorized_keys`. Write the name of the node to `/etc/platform-host` and continue with `apply host`.

SQLite lives on the SD card of the Pi. Keep backups off the device.

## Install next to an LVM partition

The XPS keeps its volumes in an LVM partition on the internal disk. The ready-made SelfInstall image overwrites the whole disk, so never use it there. Boot from a USB device as above, set the host up completely, then move only the system. The partitions `leap-root` and `leap-efi` already exist, so the partition table stays untouched.

1. Check that the running system is on the USB device and that both targets are the expected ones.

```sh
findmnt -no SOURCE /var /boot/efi
lsblk -o NAME,SIZE,PARTLABEL,FSTYPE,MOUNTPOINTS
```

2. Move the root file system while it runs. This overwrites `leap-root`.

```sh
btrfs replace start -f -B "$(findmnt -nvo SOURCE /var)" /dev/disk/by-partlabel/leap-root /var
btrfs filesystem resize max /var
```

3. Copy the boot partition. This overwrites `leap-efi`. Then shut down, remove the USB device and start.

```sh
esp=$(findmnt -no SOURCE /boot/efi)
umount /boot/efi
dd if="$esp" of=/dev/disk/by-partlabel/leap-efi bs=4M conv=fsync
```

If the firmware does not find the system, add a boot entry for `\EFI\BOOT\bootx64.efi` on `leap-efi`.

## Provision a node

Verify the SSH fingerprint independently at the device and register the public key in known_hosts. platformctl uses an SSH agent.

Configure named providers under `secrets.providers`. Bootstrap resolves the required references. The initial server needs separate server and agent tokens, OIDC issuer and client ID. After startup supply the secure agent token from `/var/lib/rancher/k3s/server/agent-token` to the worker reference through a protected channel. Verify the server CA hash independently. Never pass the server token to a worker.

```sh
platformctl plan host "$NODE"
# After checking the target and authorizing provisioning
fnox exec -- platformctl apply host "$NODE"
```

The first run installs packages into a new snapshot. Restart the host, then run `apply host` again. It starts k3s.

On the control plane, k3s starts only when its database exists. [Restore](restore.md#restore-to-the-pi) it before the second run. For a new cluster, start k3s once with `/usr/local/bin/k3s server` and stop it when the API answers. A restored server keeps its token, so keep the token with the [backup](restore.md).

An existing private value stays as it is. Rotate it separately. The worker token must include the verified CA hash.

## Bootstrap the cluster

On an existing server, disabling the packaged add-ons can delete their resources even after Argo CD has adopted them. Keep the reviewed render available locally. If DNS is missing after the restart, apply only its rendered directory through the LAN API with server-side apply and the `argocd-controller` field manager. Verify that Argo CD then restores Metrics Server. Check resolution from a pod and run `kubectl top nodes`.

Check service and API health first. The server may be NotReady before CNI installation. Start Cilium using the API endpoint, containerd CNI directories and k3s Pod CIDR. Apply the rendered CoreDNS component next, then install Argo CD. The initial underlay is the LAN. Use only seeds from the same reviewed [GitOps publication](README.md#review-and-publish).

```sh
platformctl plan cluster
fnox exec -- platformctl apply cluster
```

The plan names the published commit and what is still missing. `apply` installs Cilium, CoreDNS and Argo CD in this order, waits for each of them and creates the missing Secrets. Existing Secrets stay. The root Application comes last and hands the cluster over to Argo CD. If a step fails, fix the cause and repeat the command. It continues with what is missing. Check `platformctl get apps` before proceeding.

Argo CD runs on workers. If none has joined yet, the plan warns, because the installation then waits.

## Acceptance and subsequent changes

Verify the control plane and recovery path before joining workers. Check the control-plane NoSchedule taint on the live Node as well as startup options. Limit tolerations to approved system workloads including Cilium and CoreDNS. Inspect actual placement because broad tolerations also match.

Check agents on both nodes, DNS, cross-node pod and service connectivity and recovery after an authorized reboot. From the worker's Cilium health responder network namespace, query the control-plane CoreDNS pod at port 8181 on /ready. Expect HTTP 200 on /metrics via kube-dns ClusterIP port 9153. Check remote endpoints with `cilium-health status` on both nodes.

For later changes use `platformctl plan host "$NODE"` and, when authorized, `apply host`. Files that nobody manages remain. New start flags of k3s need a planned restart. Rendering alone never changes a host.
