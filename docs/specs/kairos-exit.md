# Leave Kairos

Plan under [ADR-020](../adr/020-leap-hosts.md). The nodes run openSUSE Leap. Two hosts outside the cluster are left.

## Order

1. **Stop building.** Remove the images, workflows and the updater from `platform`, then the reusable workflows from `ci`. Remove all variants together: the pinned workflow builds `generic` and `rpi4` whenever a shared file changes.
2. **Move the edge.** It keeps running its current image until then, without operating system updates.
3. **Remove the rest** that the edge still uses: its image at Oracle, the OEM path of `platformctl` and the Kairos files in Homelab.

## Edge

The edge forwards packets and holds no data, so it is replaced, not converted.

1. Add a small partition named `COMBUSTION` to the Leap image for x86-64. Its script sets SSH, its port and the public key, but no secret. Combustion does not read the user data of a VM at Oracle.
2. Import this disk as a custom image at Oracle, with UEFI, and create a second VM next to the old one.
3. Let `platformctl` manage it like a node without k3s: forwarding rules, WireGuard key and connection as [managed files](homelab-nodes.md#managed-files).
4. Move the reserved public address to the new VM. The tunnel of the worker reconnects by itself, because address and key stay the same. Public access is interrupted for a moment.
5. Delete the old VM.

Updates then come from `transactional-update` with `REBOOT_METHOD=systemd` in the maintenance window, because Kured needs a cluster. `health-checker` checks the tunnel interface and the forwarding rules, not public TLS.

The current VM shape has 1 GB of memory. Check first that an update fits into it. The first boot at Oracle is untested.

## Podman host

The host is not deployed. `enabled = false` in its stack keeps only the code, so there is nothing to migrate. When it is needed again, create it from the Leap image for ARM64, which contains Podman. The agent, its ImageGuard hook and the policy come as files. The [Quadlet provider](quadlet-provider.md) only needs SSH and Podman and stays as it is.

## What goes where

| Repository | Step 1 | Step 3 |
| --- | --- | --- |
| platform | `projects/kairos`, `kairos*.yml`, `internal/hostupdate`, `NodeUpdatePolicy` | the OEM path of `platformctl`, `edge.image` and `edge.os` in the schema |
| ci | `platform-kairos-*.yml`, the Kairos scripts and their tests | |
| homelab | the approval task, `NodeUpdatePolicy` | `infrastructure/hosts/edge/oem`, `kairos-ingress.yaml` |
| cloud | the stack `kairos-images` | the Kairos parts of `podman-host` |
| Forge | the grants of the stack `kairos-images`, in its own GitLab project | |
| architecture | the Kairos guide and the approval contracts | the edge profile in the [ingress specification](homelab-ingress.md) |

The edge does not use the images of the stack `kairos-images`. Its image `kairos-amd64-4ab4debc273da007` was imported by hand into the root of the tenancy. It stays until step 3, because the OpenTofu code of the edge reads it.

The evidence tests in `ci` use a published Kairos signature as test data. The files are copies and stay valid.
