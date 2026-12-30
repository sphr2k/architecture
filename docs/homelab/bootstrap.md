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

The [stack](../specs/oci-worker.md#resource-ownership) runs only in CI. The steps on the workstation need the `oci` CLI with an administrator login.

1. Create the image and upload it. The inventory places the host at Oracle, so the command writes a QCOW2 file, the format of its import. CI does not have the file.

```sh
platformctl export media oci --to oci.qcow2
oci os object put --bucket-name "$IMAGE_BUCKET" --name oci.qcow2 --file oci.qcow2 --force
```

2. Open a pull request for `stacks/oci/tofu/worker.tf`:
   - Add a resource `terraform_data.worker` with `input = 1`. If it already exists, raise the number.
   - Add `replace_triggered_by = [terraform_data.worker]` to the `lifecycle` of `oci_core_image.worker` and `oci_core_instance.worker`.
   - Remove `prevent_destroy` from `oci_core_instance.worker`. The address keeps its own protection.
3. Check the plan. It replaces the image, its capability schema, its shape entry and the VM, and points the reserved address to the new VM. It must keep the network, the bucket, the uploaded object and `oci_core_public_ip.ingress`. Accept the deletions with the label `allow-destroy`.
4. Remove the old membership with `kubectl delete node oci`, then merge.
5. Open a [bastion session](#reach-the-worker-without-a-tunnel) to the new VM. Read its SSH host key, record it in `hosts.oci.oci.sshHostKey` and add it to `known_hosts` for the plain `ssh` commands.

```sh
ssh-keyscan -p "$LOCAL_PORT" -t ed25519 127.0.0.1
```

6. Restart `chronyd`. It started without internet access and would retry only slowly, and `apply host` waits for the clock.

```sh
ssh -p "$LOCAL_PORT" root@127.0.0.1 systemctl restart chronyd
```

7. Provision the host through the session, then restart it, which starts the tunnel. The media does not contain the tunnel, because its key is a secret.

```sh
fnox exec -- platformctl apply host oci --address "127.0.0.1:$LOCAL_PORT"
ssh -p "$LOCAL_PORT" root@127.0.0.1 systemctl reboot
```

8. Finish through the tunnel with `fnox exec -- platformctl apply host oci`. Check a public service.
9. Restore `prevent_destroy` in a second pull request. Its plan changes nothing.

## Reach the worker without a tunnel

SSH is not open to the internet. Before the first `apply host`, or when no home server reaches the worker, connect through the bastion of the stack. `$COMPARTMENT_ID` is the compartment of the worker, `$PRIVATE_ADDRESS` and `$SSH_PORT` are `privateAddress` and `sshPort` in the inventory. The first command finds the bastion without the state of the stack, which only CI can read. A session lasts at most three hours.

```sh
BASTION_ID=$(oci bastion bastion list --compartment-id "$COMPARTMENT_ID" --bastion-lifecycle-state ACTIVE \
  --query 'data[0].id' --raw-output)
oci bastion session create-port-forwarding --bastion-id "$BASTION_ID" \
  --target-private-ip "$PRIVATE_ADDRESS" --target-port "$SSH_PORT" \
  --ssh-public-key-file "$PUBLIC_KEY" --session-ttl 10800 --wait-for-state SUCCEEDED
ssh -N -L "127.0.0.1:$LOCAL_PORT:$PRIVATE_ADDRESS:$SSH_PORT" -p 22 "$SESSION_ID@host.bastion.$REGION.oci.oraclecloud.com"
```

`$SESSION_ID` is the ID of the created session. While the `ssh` command runs, the worker answers at `127.0.0.1:$LOCAL_PORT`. Use `ssh` for a repair, or `platformctl plan host` and `apply host` with [`--address`](../specs/platformctl.md#hosts).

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
