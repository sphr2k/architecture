# ADR-020 — Run the nodes on openSUSE Leap Immutable

Status: accepted. [ADR-023](023-oci-worker.md) supersedes the standalone edge exception.

## Context

The nodes ran Kairos. We built the operating system ourselves: four image variants, a signed build, a signed approval, installation media and an updater with its own journal. An update that booted but broke the network stayed active, and a small host setting needed a new image and a reboot.

## Decision

The nodes run the unmodified openSUSE Leap 16.1 Immutable. Each task has one existing tool.

| Task | Owner |
| --- | --- |
| Install operating system updates | `transactional-update` in a new btrfs snapshot, at a fixed time per role |
| Drain and restart a host | [Kured](https://kured.dev), one host at a time |
| Return from a broken update | `health-checker` with our own check of network and k3s |
| Upgrade k3s | Rancher's [system-upgrade-controller](https://github.com/rancher/system-upgrade-controller), with a fixed version that Renovate proposes |
| Set up a host | `platformctl apply host` with the files in the Homelab repository |
| Change small settings later | [NodeConfigPolicy](../specs/platform-operator.md#node-configuration) |

openSUSE signs its packages. We no longer build, sign or approve an operating system.

## Alternatives

- **Keep Kairos.** Automatic rollback and settings without an image would still have been our own work.
- **k3s as an RPM.** There is no official package. An own one would add a build and a signature.
- **Our own updater for the restart.** It could wait until the control plane is healthy before it releases the worker. Kured only waits until its pod runs there again, which is enough for operating system updates. The order of k3s versions comes from the system-upgrade-controller.

## Consequences

- An update is no longer one tested image. Both hosts take what openSUSE has published that night.
- `/etc` belongs to the snapshot and returns with a rollback. `/var` and `/usr/local` do not, so k3s, its database and platform-agent keep their version.
- A failing host tries the same update again the next night.
- SELinux is enforcing. Pods that use the socket of the agent or read container logs need their own SELinux type.
- Rancher does not sign the images of its controller and of k3s on Docker Hub. ImageGuard lists them as unsigned, and the manifests pin their digests.
- The [edge](../specs/homelab-ingress.md#edge) runs the same system. It restarts itself, because Kured needs a cluster.

This supersedes [ADR-011](011-kairos-updates.md) for the nodes and the coordinated maintenance in [ADR-014](014-platform-operator.md). It changes the operating system in [ADR-007](007-local-homelab-platform.md) and the media in [ADR-010](010-host-bootstrap.md).
