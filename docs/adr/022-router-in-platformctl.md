# ADR-022 — Manage the VPN accesses of the router with platformctl

Status: accepted

## Context

The Homelab needs an access that works when the cluster, its ingress or its other VPNs do not. An IKEv2 access on the LANCOM router gives that, with the clients that iOS and macOS already have. Its settings were made by hand and existed only on the router.

LANCOM offers no OpenTofu provider and no Ansible collection that we found. The operating system LCOS accepts single commands over SSH and prints its settings as a script.

## Decision

`platform.yaml` gets an optional `router`, and `platformctl` gets the kind `router`. It extends the three kinds of [ADR-018](018-platformctl-objects.md) and uses the same verbs.

- **Only the VPN accesses are managed.** All other settings stay on the router. A mistake there can cost the internet connection, and they rarely change.
- **Ownership is visible on the router.** The comment of an access says that `platformctl` manages it. Only such an access is deleted when it leaves the inventory.
- **It runs from the workstation, like a host.** The router comes before the cluster. Its password is not in the cluster.
- **Rig with its own connection.** Commands run through Rig, as for hosts. LCOS closes the SSH connection after one command, and the SSH connection of Rig spends that command on a check for Windows that cannot be turned off. `platformctl` therefore gives Rig a connection that logs in once per command, and a runner without a shell.
- **No export.** The kind has no artifact, so it is the exception to "every verb works on every kind".

## Alternatives

- **Crossplane.** It would correct drift continuously. It needs a provider that does not exist, a second control plane for a few entries and the administrator password of the router in the cluster. It also depends on the cluster that this access has to outlive.
- **An LCOS script and a task in the Homelab repository.** Less code, but a second way to plan and apply, without a comparison.
- **LANCOM Management Cloud.** It moves the control over the router to an external service.

## Consequences

Drift is found only when somebody runs `plan router`. The hostname, the client identity and the key of an access have one source, which the page with the device profiles reads as well.

See the [specification](../specs/platformctl.md#router) and the [inventory](../specs/homelab-inventory.md#required-inputs).
