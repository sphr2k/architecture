# ADR-011 — Gate Kairos updates and preserve recovery

Status: superseded by [ADR-020](020-leap-hosts.md) . Kairos images are no longer built, see the [plan to leave Kairos](../specs/kairos-exit.md).

A successful build alone cannot authorize a reboot. The shared Go implementation checks provenance and a separate signed deployment approval for the same image digest. Require the correct model, architecture, trusted workflow and increasing approval sequence. Tags are for discovery. Missing evidence stops the update.

A local timer checks eligibility. Workers reboot only inside their window after successful evacuation. A single control plane requires explicit release approval and a recent recoverable backup. We accept API downtime during maintenance to prevent simultaneous unattended outages.

Before writing, persist the previous slot and intended target. Confirm the new sequence only after the expected boot, healthy k3s, a Ready node and, on the server, a ready API. Ambiguous or failed attempts block further updates until verified recovery. Avoid automatic reboot loops.

Moving from Incus to k3s is a separate migration. Keep the old updater restricted to its original trust profile. An in-place migration requires an externally tested restore, service continuity and independently recoverable OEM settings. Switching slots cannot restore persistent data, network settings or OEM state. Reinstall from verified media if layouts conflict.

## Coordinated release

Bind the generic and Pi images to one source commit, one approval run and the same k3s version. An incomplete pair cannot authorize a coordinated update. The control plane goes first. Workers must recognize an OS transition even if k3s stays unchanged.

The server publishes confirmation on its Node as a JSON annotation binding release, digest, k3s version and boot ID. This reuses the Node API without a custom resource or controller. The annotation is an operational signal from the trusted control plane. Both hosts check signatures independently. The worker needs only get on the named server Node. Only the server drains nodes and publishes a short-lived permit on its Node for one worker UID and boot ID. A new server boot invalidates it. Preserve unrelated cordons. A blocked drain stops progress.

During setup without application data, an explicit exception can suspend the restore probe. Otherwise the backup requirement applies. Remove the exception before the first application migration.

See [topology](007-local-homelab-platform.md) and [bootstrap](010-host-bootstrap.md).

[ADR-014](014-platform-operator.md) defines the successor for cluster coordination and execution ownership. Release verification and recovery requirements remain in force.
