# Leave Kairos

Plan under [ADR-020](../adr/020-leap-hosts.md). The nodes run openSUSE Leap. Two hosts outside the cluster are left.

## Order

1. **Stop building.** Remove the images, workflows and the updater from `platform`, then the reusable workflows from `ci`. Remove all variants together: the pinned workflow builds `generic` and `rpi4` whenever a shared file changes.
2. **Move the edge.** It keeps running its current image until then, without operating system updates.
3. **Remove the rest** that the edge still uses: the images at Oracle, the OEM path of `platformctl` and the Kairos files in Homelab.

## Edge

The edge forwards packets and holds no data, so it is [replaced](../homelab/bootstrap.md#replace-the-edge), not converted. The new VM runs next to the old one until the reserved public address moves. Its name changes from `ingress` to `edge`.

An emulated PC with BIOS and 1 GB of memory started the image and installed 23 updates. At least 300 MB stayed available. The first boot at Oracle is untested.

## Podman host

The host is not deployed. `enabled = false` in its stack keeps only the code, so there is nothing to migrate. When it is needed again, create it from the Leap image for ARM64, which contains Podman. The agent, its ImageGuard hook and the policy come as files. The [Quadlet provider](quadlet-provider.md) only needs SSH and Podman and stays as it is.

## What goes where

| Repository | Step 1 | Step 3 |
| --- | --- | --- |
| platform | `projects/kairos`, `kairos*.yml`, `internal/hostupdate`, `NodeUpdatePolicy` | the OEM path of `platformctl`, the image, name and model of the edge in the schema |
| ci | `platform-kairos-*.yml`, the Kairos scripts and their tests | |
| homelab | the approval task, `NodeUpdatePolicy` | `infrastructure/hosts/edge/oem`, `kairos-ingress.yaml` |
| cloud | | the stack `kairos-images`, the Kairos parts of `podman-host` |
| Forge | | the grants of the stack `kairos-images`, in its own GitLab project |
| architecture | the Kairos guide and the approval contracts | the edge profile in the [ingress specification](homelab-ingress.md) |

The stack `kairos-images` stays until step 3, because the OpenTofu code of the edge reads its image at Oracle. Merging its removal destroys the images.

The evidence tests in `ci` use a published Kairos signature as test data. The files are copies and stay valid.
