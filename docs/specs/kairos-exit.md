# Leave Kairos

Plan under [ADR-020](../adr/020-leap-hosts.md). The nodes and the edge run openSUSE Leap. Only the rest of step 3 is left.

## Order

1. **Stop building.** Remove the images, workflows and the updater from `platform`, then the reusable workflows from `ci`. Remove all variants together: the pinned workflow builds `generic` and `rpi4` whenever a shared file changes.
2. **Move the edge.** Done.
3. **Remove the rest** that the edge still uses: the images at Oracle, the OEM path of `platformctl` and the Kairos files in Homelab.

## Edge

Done. The edge was [replaced](../homelab/bootstrap.md#replace-the-edge), not converted, and changed its name from `ingress` to `edge`. The old VM keeps running without a public address as the way back. Terminate it before step 3.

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
