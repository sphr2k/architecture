# Leave Kairos

Plan under [ADR-020](../adr/020-leap-hosts.md). The nodes and the edge run openSUSE Leap. Only step 3 is left.

## Order

1. **Stop building.** Remove the images, workflows and the updater from `platform`, then the reusable workflows from `ci`. Remove all variants together: the pinned workflow builds `generic` and `rpi4` whenever a shared file changes.
2. **Move the edge.** Done, with the OEM path of `platformctl` and the Kairos files in Homelab.
3. **Remove the rest:** the old VM and its image at Oracle, and the Kairos parts of `podman-host`.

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
| cloud | | the Kairos parts of `podman-host` |
| architecture | the Kairos guide and the approval contracts | the edge profile in the [ingress specification](homelab-ingress.md) |

The image of the old edge, `kairos-amd64-4ab4debc273da007`, was imported by hand into the root of the tenancy at Oracle. OpenTofu no longer uses it. Delete it together with the old VM.

The evidence tests in `ci` use a published Kairos signature as test data. The files are copies and stay valid.
