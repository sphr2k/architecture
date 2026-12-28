# Bootstrap the local k3s cluster

Run from the private Homelab checkout. Use names and addresses from the [inventory](../adr/012-platform-yaml.md). Substitute the desired node name for `$NODE`. Confirm the physical target before any write. See [host trust](../adr/010-host-bootstrap.md).

## Prepare media and first access

1. Exclude static LAN addresses and the shared address of the API from DHCP. Match the physical LAN MAC to the inventory. The XPS uses the dock adapter. The API address must appear in the certificate SAN of every server.
2. Write the installation image. The command downloads the official image of openSUSE Leap Immutable for the architecture of the host, checks the signature of openSUSE and adds the network, SSH access and the name. It contains no secret.

```sh
platformctl export media "$NODE"
```

3. Write `$NODE.img` to the device, for example with Raspberry Pi Imager, and start the host from it. The Pi uses an SD card or SSD, the XPS a USB device.

The configuration lies on the EFI partition, which gets the label `COMBUSTION`. Combustion applies it once, before the first start of the system. The first boot enlarges the root partition to the whole device.

Every copy of the image has the same file system UUID. Never start a host with two of them attached, such as an old SD card and a new SSD, because it can pick the wrong one.

> **Tested at Oracle, not yet on our own hardware.** If the first boot hangs or SSH does not answer, write the plain image from [get.opensuse.org](https://get.opensuse.org/leap/) instead. Attach a screen and keyboard, set the root password in the dialog, then enter the network with `nmtui` and your public key in `/root/.ssh/authorized_keys`. Write the name of the node to `/etc/platform-host` and continue with `apply host`.

Every server keeps the state of the cluster on its disk, and T4 also stores it in R2. See [recovery](restore.md).

## Install next to an LVM partition

The XPS keeps its volumes in an LVM partition on the internal disk. The ready-made SelfInstall image overwrites the whole disk, so never use it there. Boot from a USB device as above, set the host up completely, then move only the system. The partitions `leap-root` and `leap-efi` already exist, so the partition table stays untouched.

An installed Leap has the same file system UUIDs as the USB device. Before you reinstall, erase the signatures of these two partitions from a rescue system with `wipefs --all`. Never touch the LVM partition.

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

## Replace the worker at Oracle

The [worker](../specs/oci-worker.md) holds no data. Replace it instead of repairing it. Public access is down until it has joined again.

> These steps come from the first installation. A replacement has not been needed yet.

Run OpenTofu with `mise run tofu`. It creates a short-lived API token for the bucket of the state with the `cf` CLI and derives the S3 key from it, so no key is stored. It needs `cf auth login` and the profile `DEFAULT` in `~/.oci/config`.

1. Create the image in the directory of the OpenTofu stack. The inventory places the host at Oracle, so the command writes a QCOW2 file, the format of its import.

```sh
platformctl export media oci --to infrastructure/oci/oci.qcow2
```

2. Remove the old membership with `kubectl delete node oci`.
3. Remove `prevent_destroy` from `oci_core_instance.worker` locally, only for this change. The address keeps its own protection.
4. Replace the VM: `mise run tofu -- apply -replace=oci_objectstorage_object.worker -replace=oci_core_image.worker -replace=oci_core_instance.worker`. The plan must keep the network, the bucket and `oci_core_public_ip.ingress`. OpenTofu uploads the file, imports it as a custom image, starts the VM and points the reserved address to it.
5. Read the new SSH host key with `ssh-keyscan -p 52222 -t ed25519` on the reserved address and record it in `hosts.oci.oci.sshHostKey`.
6. Restart `chronyd` on the VM. It started without internet access and would retry only slowly, and `apply host` waits for the clock.
7. [Provision the node](#provision-a-node). The servers open their tunnels again by themselves. Check a public service.

## Provision a node

Verify the SSH fingerprint independently at the device and register the public key in known_hosts. platformctl uses an SSH agent.

Configure named providers under `secrets.providers`. Bootstrap resolves the required references. All servers share the server token, the agent password, OIDC issuer and client ID.

With T4, a server also needs the credentials of the bucket and the certificate of the servers. The certificate is self-signed and lists the address of every server, so a new server needs a new one. It also needs `infrastructure/hosts/$NODE/files/etc/keepalived/uplink.conf` with the name of its network interface, so that it can take the shared address of the API. Give the credentials access to this bucket and its backup bucket only.

An agent needs the secure join token. Take it from `/var/lib/rancher/k3s/server/agent-token` on a server and store it through a protected channel. Verify the server CA hash independently. Never pass the server token to an agent.

```sh
platformctl plan host "$NODE"
# After checking the target and authorizing provisioning
fnox exec -- platformctl apply host "$NODE"
```

The first run installs packages into a new snapshot. Restart the host, then run `apply host` again. It starts T4 and k3s on a server, and only k3s on an agent.

On a server, k3s starts only when T4 holds a cluster. T4 loads it from the other server or the bucket by itself. For a new cluster with an empty bucket, start k3s once with `/usr/local/bin/k3s server` and stop it when the API answers. The tokens must match the state, so never change them together with a recovery.

An existing private value stays as it is. Rotate it separately. Only the Docker Hub login is different: for a new token, change `DOCKER_HUB_TOKEN` in Doppler and run `fnox exec -- platformctl apply host` for every node. It counts from the next pull. The join token must include the verified CA hash. To turn an agent into a server or back, remove `/var/lib/rancher/k3s/agent-token` first, because the two roles use different values.

## Bootstrap the cluster

On an existing server, disabling the packaged add-ons can delete their resources even after Argo CD has adopted them. Keep the reviewed render available locally. If DNS is missing after the restart, apply only its rendered directory through the LAN API with server-side apply and the `argocd-controller` field manager. Verify that Argo CD then restores Metrics Server. Check resolution from a pod and run `kubectl top nodes`.

Check service and API health first. The server may be NotReady before CNI installation. Start Cilium using the API endpoint, containerd CNI directories and k3s Pod CIDR. Apply the rendered CoreDNS component next, then install Argo CD. The initial underlay is the LAN. Use only seeds from the same reviewed [GitOps publication](README.md#review-and-publish).

```sh
platformctl plan cluster
fnox exec -- platformctl apply cluster
```

The plan names the published commit and what is still missing. `apply` installs Cilium, CoreDNS and Argo CD in this order, waits for each of them and creates the missing Secrets. Existing Secrets stay. The root Application comes last and hands the cluster over to Argo CD. If a step fails, fix the cause and repeat the command. It continues with what is missing. Check `platformctl get apps` before proceeding.

Argo CD runs on nodes without a taint. If none has joined yet, the plan warns, because the installation then waits.

## Acceptance and subsequent changes

Verify the first server and the recovery path before joining other nodes. Check that the taints on the live Nodes match the inventory. Limit tolerations to approved system workloads including Cilium and CoreDNS. Inspect actual placement because broad tolerations also match.

Check k3s on both nodes, DNS, cross-node pod and service connectivity and recovery after an authorized reboot. From the Cilium health responder network namespace of the node without a taint, query the CoreDNS pod on the other node at port 8181 on /ready. Expect HTTP 200 on /metrics via kube-dns ClusterIP port 9153. Check remote endpoints with `cilium-health status` on both nodes.

For later changes use `platformctl plan host "$NODE"` and, when authorized, `apply host`. Files that nobody manages remain. New start flags of k3s or T4 need a planned restart. Restart one server at a time. Rendering alone never changes a host.
