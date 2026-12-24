# Kairos k3s image

The shared Docker OCI workflow builds both architectures, runs `k3s --version`
against each built image and publishes from main. The image contains k3s but
starts neither a server nor an agent; consumer host configuration owns the role,
systemd ordering, persistent data and credentials.

An arm64 container smoke test is **not** a Raspberry Pi 4 boot test. Device
media, physical boot, host readiness and verification policy for consuming the
published digest are separate gates in #2. The OCI ingress image is separate.

The separate `kairos-k3s-rpi4` image targets arm64 and configures Kairos for
the Pi 4, including its kernel and firmware. It is not interchangeable with
the generic arm64 image. The image is the input to a device-media build; neither
the image build nor its container smoke test demonstrates a bootable disk.

## Installation media

Dispatch Kairos installation media on protected main with the variant and the
commit of the build. Select generic for the amd64 ISO, rpi4 for the arm64 RAW
disk, or edge or podman for a cloud disk.
Download the matching artifact within seven days, verify SHA256SUMS and
compare OCI_IMAGE to the inventory before writing any device. Keep private
configuration separate. Boot and restore require independent acceptance.

## Approval

Only the repository owner approves. Dispatch Approve Kairos images on main with
the commit of the build. It approves every image built from that commit, and
the hosts find it at their next check.

## Update evidence check

`platform-update-check.timer` invokes a read-only verifier as a dynamic user. Without
`/etc/platform-update.env` the service is skipped. A trusted OEM stage may
set `KAIROS_IMAGE` to a full candidate reference with its sha256 digest.
Check the service journal for the verified sequence or a failed check.
This check cannot install an image or reboot the host.

The image contains platform-agent but neither platformctl nor gh or oras. To
change the agent, set the digest of a published platform release in all
Dockerfiles.

## Raspberry Pi server updates

Only the rpi4 image enables the two server timers. On an existing server,
verify the running image against its deployment records before initializing
the journal once with the approved, digest-qualified reference. Run
`initialize` as root on the host. A new host gets its journal from `platformctl apply host`.

```sh
/usr/lib/platform-agent server-update initialize "$INSTALLED_IMAGE"
```

At 03:00 Europe/Berlin, platform-server-update.timer checks for a newer
signed deployment approval. Missed windows are skipped. The service requires
state.json and restore.json in /usr/local/var/lib/platform-update (root,
0700). After a successful isolated restore, atomically install restore.json
as root with mode 0600. Record Installed and Target as full image references,
ArchiveSHA256 as the archive's lowercase hex checksum, and Snapshot and
Verified as RFC 3339 timestamps. The snapshot must be at most 24 hours old.
A release approval alone cannot trigger a reboot without this evidence.

Three minutes after boot, platform-server-confirm.timer checks any pending
transition against the active slot, boot ID, k3s service, API and node
readiness. If confirmation fails, inspect the journal and both service logs
before recovery. A pending transition blocks further staging. Keep the
journal intact.

## ARM64 boot acceptance

The image build checks native and compat syscall names. On the first real
boot, check both units and the kernel state as root.

```sh
systemctl show audit-rules.service -p Result -p ExecMainStatus -p ExecMainStartTimestamp
systemctl is-active auditd.service
auditctl -s
auditctl -l
```

Require a successful rules load this boot, active auditd, enabled 2,
a nonzero daemon PID and rules from
both ABIs. Inspect the boot journal for rejected rules. A partial rule list
can survive a failed load while auditd is stopped. Correct failures in the
image and verify on the next boot. The final rule locks changes until reboot.

## Podman host

The variant `podman` is a Kairos image without k3s for arm64 VMs, currently [at Oracle](../../cloud/stacks/podman-host/README.md). It contains Podman, ImageGuard as an OCI hook, an SSH server for root with a key, and the nightly updater of the edge host. [OpenTofu writes the containers](../../specs/quadlet-provider.md). Without an ImageGuard policy the host starts none.

On its first boot the host reads its cloud-config from the user data of the VM and keeps it in `/oem`. Later changes to the user data have no effect. The cloud-config sets:

- `hostname` and the SSH key of root
- `install.nousers: true`, because Kairos otherwise refuses to update a host without an admin user
- `/etc/platform-host` with the name of the host
- `/etc/platform-edge-update.json` with name, model, architecture, image, `kairosMinor`, time zone and window

The updater needs a journal of the installed release. Write it once as root after the first boot, in a directory with mode 0700:

```sh
install -d -m 0700 /usr/local/var/lib/platform-update
sha256sum /run/initramfs/cos-state/cOS/active.img
```

`/usr/local/var/lib/platform-update/edge.json`:

```json
{"Installed":{"Image":"<image with digest>","Sequence":<run number of the approval>,"Source":"<commit of the build>","ApprovalRun":"<URL of the approval run>"},"SlotHash":"<checksum of active.img>"}
```

From then on the host installs each newer approved release in its window and restarts. After the restart, the next run of the updater confirms the release in the journal. To update at once, set `window` in `/etc/platform-edge-update.json` to the current time and start `platform-edge-update.service`. The restart restores the configured window.

## Disk images at Oracle

A new VM needs the image as a custom image at Oracle. This is needed only for its first boot. Later releases come from GHCR through the updater, so they are not imported.

The stack `kairos-images` in the private cloud repository does this in CI. Dispatch the installation media for the approved release, then enter image, run ID and checksum of the qcow2 file in the stack. Its apply uploads the disk, imports it and deletes the upload.

- **Upload in parts.** One connection from GitHub's artifact storage is too slow for the 20 minutes of an Oracle session. The stack passes 16 parts at a time straight on to a multipart upload and completes it only when the checksum matches.
- **Import through a read link.** To import a private object, Oracle creates a pre-authenticated request and stores the caller's identity with it. The identity of a GitHub job is too long for that. An administrator therefore created one permanent read link for the bucket, and the import uses it.
- **UEFI.** Oracle assumes BIOS for an imported image. A capability schema sets it to UEFI.
