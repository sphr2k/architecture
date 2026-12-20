# platformctl operator reference

See [GitOps review](../../homelab/README.md) for local rendering and publication. The [historical OKE command reference](https://github.com/sphr2k/platform/blob/cbdf70f93ce362e3fab6efa0f3ede03107e17598/projects/homelabctl/README.md) covers retired infrastructure.

## Kairos hosts

The shared CLI is now packaged as `platformctl`. Its existing GitOps commands
remain available. Run from the private environment checkout. The Go module
and command directory keep their existing paths during migration.

- `platformctl host validate NAME` validates inventory and OEM file selection offline.
- `platformctl host seed NAME` writes public Kairos cloud-config to stdout.
- `platformctl host oem diff NAME` compares managed file hashes over Rig.
- `platformctl host bootstrap NAME` resolves typed Doppler references after host
  preflight, installs credentials via stdin and starts the declared k3s service.
- `platformctl host oem apply NAME` activates changed boot stages and saves
  each successful file independently. No deletion, credential rotation or
  automatic restart of running services. Review the diff before applying.

For static IPv4 add a per-node `network` mapping with `mac` (wired NIC),
`prefix` (integer), `gateway` and `dns`. The seed uses the node's existing
`address` for both early Kairos network stages. Without this mapping the
image keeps its default network settings. Check the physical NIC before
flashing. A different adapter needs a new seed. OEM apply does not replace
the first-boot seed or reconfigure a running network.

Use an SSH agent and independently verified known_hosts file. The seed
identifies the intended machine. Never apply unreviewed OEM files: the boot
stage executes as root. The CLI requires a trusted local configuration.
Provider definitions live in secrets.providers. Each secret input accepts
only a secretRef with provider and key. Missing references fail validation.
Bootstrap and kubeconfig read Doppler. An installed value that differs requires a
separate rotation procedure. Host readiness and restore still need live proof.

### Inspect a legacy Kairos source

Run `platformctl host migration-audit WORKER --source-address OLD_IPV4 --source-user OLD_USER`
with the destination inventory and SSH port, and a verified known_hosts entry
for the source. For an in-place migration, explicitly pass the current source
address even if the worker will retain it. The audit connection is read-only
and never reused by bootstrap. This reads the active slot, block devices, persistent mounts,
OEM filenames, timer state and aggregate Incus workload counts. Keep output
private. An unreachable API or unknown cluster state fails the audit.
A successful inventory never authorizes a migration. Check storage capacity,
cluster membership, service continuity, external restore and OEM recovery
separately. Normal bootstrap continues to reject Incus hosts.

### Kairos deployment approval

Only dispatch **Approve Kairos OS update** from protected main when the
selected digest is authorized for deployment. Supply the original build
commit, run ID and attempt. Select generic for the generic image or rpi4 for
the board image. A fresh dispatch creates a new approval sequence. Never
dispatch to test connectivity. Check the registry readback step succeeded.
An approval is separate from installation media creation and host maintenance.

Use `platformctl host verify-update IMAGE@sha256:DIGEST` with trusted gh
and oras executables on PATH. The command anonymously downloads GHCR
evidence and checks both signatures and the linked build identity. It prints
the highest matching sequence. It does not check local maintenance state,
advance the journal, install software or reboot.

### Local OIDC access

Run `platformctl kubeconfig` from the trusted inventory checkout. The command
reads the public server CA from `infrastructure/server-ca.crt` and resolves only
the two OIDC references. It writes a private, standalone file under
`~/.kube/projects/<context>.yaml` and prints its path. No SSH, host bootstrap,
admin credentials or changes to the default context are involved. A different
existing file is preserved. Use `--output` to stage a replacement.
Use kubectl with the returned path and the kubelogin plugin. Authentication
requests groups and offline_access with PKCE and stores tokens in the OS keyring.
Background clients never open a browser. For initial sign-in or reauthentication,
use the inventory repository’s explicit mise kubeconfig task.

### First k3s dataplane and Argo seed

`platformctl host seed-cluster SERVER --gitops-repo PATH --commit SHA` verifies
the published k3s branch tip, reads only the initial component files from that
commit and checks the host over Rig. Review that exact commit first. Configure
`cluster.gitops.credentials.secretRef` with the Doppler provider and key for
the repository Secret JSON. The default check reads no credentials from Doppler.

Use `--apply` only during initial installation after server bootstrap. It
installs Cilium before Argo CD, preserves existing Redis and repository
Secrets, and creates the root Application last. The root follows the branch.
An existing root blocks writes. After handoff use normal GitOps. If the
initial rollout exceeds its timeout, inspect the failed phase before retrying.
This command never renders or deploys with Kluctl.

### Discover signed Kairos approvals

`platformctl host discover-update rpi4` (or `generic`) uses the last 30
successful main builds of the model's workflow. As in the previous Kairos
updater, candidate tags locate immutable digests. Only verified build and
deployment attestations qualify. The highest signed sequence wins. Conflicting
digests with the same sequence, cancellation and absence of a verified
approval fail closed. Discovery does not change the active slot.

### Local Pi update lifecycle

The local root command `platformctl host server-update` runs only on a
persistent rpi4 active slot with no Incus installation. It needs the pinned
verifiers on PATH and an exclusive lock in
`/usr/local/var/lib/platform-update` (root, 0700).

* `initialize INSTALLED_IMAGE` is a one-time operator action. Independently
  verify which digest booted before invoking it. The CLI checks the signed
  approval and records the active slot hash. An unsigned initial installation
  needs a separate baseline approval. Never initialize against a future image.
* `apply` discovers candidates and requires a newer signed deployment sequence.
  A trusted operator records the result of an external restore drill in
  `restore.json` in the state directory. Set `Installed` and `Target` to the
  full digest references, `ArchiveSHA256` to the lowercase archive checksum,
  and `Snapshot` and `Verified` to the respective UTC RFC3339 timestamps.
  The record is operator evidence. The host cannot independently read or
  revalidate the external backup. The snapshot may be at most 24 hours old.
  Staging and reboot require the 03:00 Europe/Berlin maintenance hour, a
  healthy API and a Ready node on this boot. Use a timeout long enough to
  stage the full image. A pending attempt blocks another installation.
* `confirm` runs after reboot. It confirms the new boot ID and slot hash,
  k3s service, local node readiness and API health. Investigate interrupted
  transitions or fallback boots before any further writes.

These commands do not enable timers. Workers need an independent drain
procedure and cannot run the server command.

### First update on a Pi image without bundled tools

Use this once on a running, healthy server. Match its provisioning record to
the approved image in the inventory and independently measure the active
slot. The slot hash identifies the local disk image, not the OCI manifest.
Supply the extracted Linux arm64 binaries named gh, oras and platformctl
from the pinned releases. The command checks their hashes locally and over
the host-key-verified Rig connection.

```sh
platformctl host bootstrap-updater SERVER --tools-dir "$TOOLS" --slot-sha256 "$SLOT" --timeout 10m
```

The host verifies build and deployment evidence before initializing the
persistent journal. Existing journals and bundled updaters block this
command. The temporary tools in /run/platform-updater disappear on reboot.
Initialization does not schedule an upgrade, install an image or reboot.
After an interrupted connection, check the running process, journal and
temporary directory before considering a retry.

Only after an isolated restore succeeds, prepare the operator evidence
described above and run the following against the installed inventory.

```sh
platformctl host record-restore SERVER --receipt "$RECEIPT"
```

This arms the next maintenance window. On the original image the command
creates a volatile systemd timer using the bootstrap tools. On updated
images it requires the bundled timer to be active. It checks the idle
journal under lock and atomically installs the checksum-verified receipt.
An intervening reboot of the original image loses the transient timer
and tools. Inspect the persistent journal before recovery. Never delete
the journal to repeat initialization.
