# Leave Kairos

Plan under [ADR-020](../adr/020-leap-hosts.md). All hosts run openSUSE Leap. Only step 3 is left.

## Order

1. **Stop building.** Remove the images, workflows and the updater from `platform`, then the reusable workflows from `ci`. Remove all variants together: the pinned workflow builds `generic` and `rpi4` whenever a shared file changes.
2. **Move the edge.** Done. [ADR-023](../adr/023-oci-worker.md) has replaced it since.
3. **Remove the rest:** the OEM path of `platformctl`. The stack `podman-host` in `cloud` is deleted.

## What goes where

| Repository | Step 1 | Step 3 |
| --- | --- | --- |
| platform | `projects/kairos`, `kairos*.yml`, `internal/hostupdate`, `NodeUpdatePolicy` | the OEM path of `platformctl` |
| ci | `platform-kairos-*.yml`, the Kairos scripts and their tests | |
| homelab | the approval task, `NodeUpdatePolicy` | |
| architecture | the Kairos guide and the approval contracts | |

The evidence tests in `ci` use a published Kairos signature as test data. The files are copies and stay valid.
