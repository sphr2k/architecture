# OpenTofu provider for container hosts

Proposed target under [ADR-016](../adr/016-host-agent-and-shared-evidence.md). The provider manages the ImageGuard policy, Quadlets and Podman secrets on a Kairos host without Kubernetes. The first consumer is the [AIOStreams host](https://github.com/sphr2k/cloud/issues/184).

Cluster nodes stay with Argo CD and platform-operator. The provider does not create VMs or change the OS.

## Resources

| Resource | Instances | Content |
| --- | --- | --- |
| `platform_imageguard_policy` | One per host | Mode, templates, signers and unsigned exceptions, with the same fields and validation as `ImageGuardPolicy` |
| `platform_quadlet` | One per application | All Quadlet files of the application as plain text |
| `platform_podman_secret` | One per secret | Name, write-only value and version |

```hcl
resource "platform_imageguard_policy" "host" {
  mode      = "enforce"
  templates = local.templates
  signers   = merge(local.base_signers, module.aiostreams.signers)
}

resource "platform_podman_secret" "database" {
  name             = "aiostreams-database"
  value_wo         = var.database_token
  value_wo_version = 3
}

resource "platform_quadlet" "aiostreams" {
  name = "aiostreams"
  files = {
    "aiostreams.container" = templatefile("${path.module}/aiostreams.container", { image = var.image })
  }
  policy_revision  = platform_imageguard_policy.host.revision
  restart_triggers = { database = platform_podman_secret.database.value_wo_version }
}
```

**Policy.** The host activates one complete policy file, so there is no resource per signer. Application modules export their signers and the root module merges them. Planning compiles the policy and rejects ambiguous or invalid rules. `revision` is the digest of the compiled policy.

**Quadlet.** Files keep Podman's own syntax. The provider does not model Podman options in HCL. Images are pinned by digest. Files live in one directory per application. Deleting the resource stops the units and removes the files. It keeps volumes.

**Secret.** The value is a write-only attribute from an ephemeral variable. It never enters state or plan. A new version replaces the secret and restarts applications that list it in `restart_triggers`.

## Applying a change

The provider opens the connection and sends one JSON request to platform-agent on standard input. platform-agent does the work on the host. The provider runs no shell commands.

For a Quadlet change platform-agent performs these steps in order:

1. Let Podman's generator parse the new files.
2. Pull the images and verify them with the active policy and the same code as the OCI hook.
3. Replace the files, reload systemd and restart the changed units.
4. Wait until the units are active and return their state.

If step 1 or 2 fails, nothing changes and the running containers continue. In audit mode a failed verification is reported without stopping the change. If step 3 or 4 fails, the apply fails with the unit's error. There is no automatic rollback. The next apply repairs the host.

The OCI hook still checks every start, including starts outside OpenTofu.

## Reading the host

Refresh returns the policy revision, the hash of each managed file, unit state and secret versions. It never returns secret values. Drift appears in the plan. A pull request plan therefore needs access to the host.

## Access

OCI Bastion is Oracle's managed tunnel to a private address. SSH on the host accepts connections only from the bastion, not from the internet.

- OpenTofu manages the bastion with `oci_bastion_bastion`, next to the VM and in the same network.
- The provider creates the session through the Oracle API at the start of a run, with a temporary key generated in memory, and deletes it at the end. A session is not an OpenTofu resource, because it lasts at most three hours and would appear as a change in each later plan.
- A port forwarding session needs no Oracle agent on the host.
- The provider connects through the tunnel with Rig and checks the pinned host key.

Bastion controls who reaches the host. SSH keys on the host control what they may do:

| Key | Used by | Allowed command |
| --- | --- | --- |
| Read | Pull request plan | platform-agent, read state |
| Write | Apply after merge | platform-agent, read and apply |

Both keys are bound to their command in `authorized_keys`. Neither opens a shell.

## Layout and order

Keep the VM, network and bastion in one root and the containers in another. The provider needs an existing host for its plan. [Plan approval](../adr/005-plain-tofu-delivery.md) applies to both.

The Kairos image variant persists the Quadlet directory, Podman storage and platform-agent state across OS updates. A host without a policy starts no containers. Apply the policy first.

## Delivery

The provider is a separate binary in the `platform` Go module and uses the same policy, evidence and SSH packages. It follows the platform version. Consumers pin the version and checksums in the OpenTofu lock file.

## Open

- How CI authenticates to Oracle. `cloud` manages nothing there today.
- How CI publishes the provider so that OpenTofu can install it. GHCR through an OpenTofu OCI mirror is the preferred option.
