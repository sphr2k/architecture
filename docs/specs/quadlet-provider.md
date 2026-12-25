# Quadlet provider for container hosts

Built under [ADR-016](../adr/016-host-agent-and-shared-evidence.md). OpenTofu manages Quadlets, Podman secrets and the ImageGuard policy on a Kairos host without Kubernetes. Its consumer is the generic [Podman host at Oracle](../cloud/stacks/podman-host/README.md). That guide also shows how to add a service and how to open a shell through the bastion.

Cluster nodes stay with Argo CD and platform-operator. The provider does not create VMs or change the OS.

## Source

The provider is [savely-krasovsky/quadlet](https://github.com/savely-krasovsky/terraform-provider-quadlet) with a small overlay in `platform`. It is published as `sphr2k/quadlet`, so a missing mirror cannot silently select the upstream build without our changes.

`upstream.lock` pins the upstream commit. The builder checks it out, edits the syntax tree with `dave/dst` and adds our own files. If an expected edit point is missing or appears twice, the build fails. An upstream update is a pull request that changes the lock. Review the upstream diff in it, because the provider has root access to the host.

The overlay changes two things in system scope:

1. **Images are checked before anything changes.** The provider uploads the new files to a staging directory and lets Podman's generator parse them. Then it runs `platform-agent imageguard check-quadlets <directory>`. If that fails, the apply stops. The installed files and running containers stay as they are.
2. **A failed start shows its reason.** The provider adds the last journal messages of the failed units to the error. It leaves out container output, because that can contain secrets.

Everything else is upstream behavior. A unit that someone stopped by hand is not reported as drift.

## Host commands

`/usr/lib/platform-agent` provides three commands for hosts without Kubernetes. All need root.

| Command | Behavior |
| --- | --- |
| `platform-agent imageguard apply` | Reads one complete policy as JSON from standard input, validates and compiles it and replaces the active policy atomically. An invalid policy leaves the active one in place and fails. |
| `platform-agent imageguard check-quadlets <directory>` | Finds the images of all `.container` and `.image` files below the directory, pulls them with Podman and verifies them with the active policy and the same code as the OCI hook. It rejects `.build` images and does not read `Image=` in drop-ins. It fails if there is no active policy. In audit mode it reports a failed verification and succeeds. |
| `platform-agent imageguard hook` | The OCI hook. Podman runs it at stage `createRuntime` for every container, through a file in `hooks.d` in the host image. |

The OCI hook still checks every start, including starts outside OpenTofu. A host without a policy starts no containers.

## Configuration

```hcl
resource "quadlet_deployment" "imageguard" {
  name = "imageguard"
  files = {
    "systemd/system/imageguard-policy.service" = <<-UNIT
      [Unit]
      Description=ImageGuard policy
      [Service]
      Type=oneshot
      RemainAfterExit=yes
      StandardInput=data
      StandardInputData=${base64encode(jsonencode(local.imageguard_policy))}
      ExecStart=/usr/lib/platform-agent imageguard apply
      [Install]
      WantedBy=multi-user.target
    UNIT
  }
  enable  = ["imageguard-policy.service"]
  restart = ["imageguard-policy.service"]
}

resource "quadlet_podman_secret" "database" {
  name     = "aiostreams-database"
  value_wo = var.database_token
  version  = "3"
}

resource "quadlet_deployment" "aiostreams" {
  name       = "aiostreams"
  files      = { "containers/systemd/aiostreams.container" = local.aiostreams_quadlet }
  restart    = ["aiostreams.service"]
  triggers   = { database = quadlet_podman_secret.database.revision }
  depends_on = [quadlet_deployment.imageguard]
}
```

- **Policy.** The host has one complete policy, so application modules export their signers and the root module merges them.
- **Order.** Application units use `Wants=` and `After=imageguard-policy.service`. With `Requires=`, each policy change restarts them and an invalid policy stops them.
- **Signers.** Images from a private repository are signed through GitHub's own Sigstore instance. Their template needs `trustRoot = "github"`, the exact `predicateType` of the attestation, and `disabled` for `transparencyLog` and `certificateTransparency`, because that instance has no public logs.
- **Quadlets.** Files keep Podman's own syntax. Images are pinned by digest.
- **Networks.** The provider checks each deployment on its own, so a container cannot refer to a `.network` file of another deployment. Give the network a `NetworkName=`, use that name in `Network=`, and add `Requires=` and `After=` for the network's service.
- **Other files.** `files` accepts only `containers/systemd/` and `systemd/system/`. A configuration file such as a Caddyfile becomes a Podman secret with `type=mount`.
- **Restarts.** Set `RestartSec=10` next to `Restart=always`. Otherwise a container that waits for another one can use up its start attempts and stay down.
- **Secrets.** The value is a write-only attribute from an ephemeral variable. It never enters state or plan. A new version replaces the secret, and `triggers` restarts the application.

If a unit fails to start after the check passed, the apply fails and the unit stays down. There is no automatic rollback. The next apply repairs the host.

## Plan and apply

A pull request plans with `-refresh=false` and needs no access to the host. Such a plan shows changes to the configuration but no drift. Apply runs after merge under the [plan approval rules](../adr/005-plain-tofu-delivery.md).

Keep the VM, network and bastion in one root and the containers in another.

## Access to the host

OCI Bastion is Oracle's managed tunnel to a private address. SSH on the host accepts connections only from the bastion, not from the internet.

1. OpenTofu manages the bastion with `oci_bastion_bastion`, next to the VM and in the same network.
2. Before apply, a CI step creates a port forwarding session with a temporary key and opens the tunnel. A session is not an OpenTofu resource, because it lasts at most three hours and would appear as a change in each later plan. A new session can refuse its key for some seconds, so the step repeats the login.
3. The provider connects to the local end of the tunnel and checks the pinned host key. It has no knowledge of Oracle.

The provider needs root over SSH, because it writes to `/etc` and talks to systemd. The key exists only for apply.

## Oracle credentials

Jobs hold no permanent Oracle credential. Forge exchanges the job's GitHub token at Oracle.

1. The job creates a temporary key pair and requests two GitHub OIDC tokens, one for Forge with audience `forge-oracle` and one for Oracle.
2. Forge checks its policy and exchanges the second token at the Oracle identity domain. It uses its own OAuth client, whose secret stays in Forge.
3. The job receives a resource principal session token bound to its key. It lasts 20 minutes.

Oracle checks the GitHub token itself. IAM policies grant access by repository, reusable workflow and event, so a pull request can receive read access and an apply write access. The `oracle/oci` provider uses the token with `auth = "ResourcePrincipal"`. The [Forge configuration](../platform/forge/config/forge/README.md#oracle-exchange) describes the request and the setup in Oracle.

The OAuth client, the trust in GitHub, the compartment for `sphr2k/cloud` and its IAM policies belong to the private Forge deployment. A job therefore cannot extend its own rights. The resources in the compartment belong to `sphr2k/cloud`.

A pull request plan of the infrastructure root needs read access to every resource type in it. Some data sources and resources return an empty result instead of an error when access is missing, so the plan creates them again. Listing the rules of a network security group, for example, belongs to the verb `use`, not `read`.

## Delivery

The provider is an OCI artifact in GHCR, built and signed by [`go.yml`](../ci/architecture.md#go-products) in `ci`. Consumers select it in the OpenTofu CLI configuration:

```hcl
provider_installation {
  oci_mirror {
    repository_template = "ghcr.io/sphr2k/platform/terraform-provider-quadlet"
    include             = ["sphr2k/quadlet"]
  }
  direct {
    exclude = ["sphr2k/quadlet"]
  }
}
```

`tofu init` pins version and checksum of the current platform in the lock file. For another platform, add its archive digest as `zh:<hex>`:

```sh
oras manifest fetch --platform darwin/arm64 ghcr.io/sphr2k/platform/terraform-provider-quadlet:X.Y.Z | jq -r '.layers[0].digest'
```

`tofu providers lock -fs-mirror` is not enough. It writes only `h1:` checksums, which `oci_mirror` does not accept.
