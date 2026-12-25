# platformctl operator reference

`platformctl` manages three kinds of object: the **hosts**, the **cluster** and its **apps**. The same five verbs work on all of them. The [specification](../../specs/platformctl.md) defines the behavior. `platformctl VERB KIND --help` lists the flags.

Run it in the private [homelab checkout](https://github.com/sphr2k/homelab), which contains the inventory `platform.yaml`.

| You want to | Command |
| --- | --- |
| see whether everything runs | `platformctl get hosts`, `get cluster`, `get apps` |
| look at one machine or app | `platformctl describe host xps`, `describe app radar` |
| know what a change would do | `platformctl plan hosts`, `plan cluster`, `plan apps` |
| make the change | `platformctl apply host xps`, `apply cluster`, `apply apps` |
| get a local file | `platformctl export kubeconfig`, `export media`, `export manifests` |

Without a name, a command covers all objects of the kind. `-o json` and `-o yaml` return the same data for scripts.

## Access

- **SSH.** Hosts need an SSH agent and a `known_hosts` file with independently verified keys. The edge brings its key in the inventory.
- **Kubernetes.** Write the kubeconfig once with `mise run kubeconfig`, which also signs in. See [cluster access](../../homelab/access.md).
- **Secrets.** Only an `apply` that writes a missing secret needs values. The plan names them. Then run the command through fnox: `fnox exec -- platformctl apply host xps`.

## Hosts

`plan host` compares the OEM stages, private files, volume group, k3s service and update journal with the inventory. Never apply an OEM stage that you have not reviewed, because the boot stage runs as root.

`apply host` never reboots a machine and never restarts a running k3s service. If a change needs a restart, the plan says so. A private file with another value stays as it is and needs a separate rotation.

For static IPv4 add a `network` mapping with `mac` (the wired adapter), `prefix`, `gateway` and `dns` to the host. It becomes part of the first-boot configuration. `apply host` does not change the network of a running machine.

`describe host` shows the installed and the newest approved release. It verifies the signatures of recent releases for this, which takes several seconds.

The [first installation](../../homelab/bootstrap.md) of a machine starts with `platformctl export media NAME --run ID`.

## Cluster

`plan cluster` lists what the [bootstrap](../../homelab/bootstrap.md#bootstrap-the-cluster) still has to create. Once the root Application exists, Argo CD owns the components, and the plan covers only the two bootstrap Secrets.

If one of them is lost, `fnox exec -- platformctl apply cluster` creates it again. If one is unusable, delete it with `kubectl` first.

## Apps

See [review and publish](../../homelab/README.md#review-and-publish).

## Approve a Kairos release

Dispatch **Approve Kairos OS update** from protected main when the selected digest is authorized for deployment. Supply the original build commit, run ID and attempt. Select generic for the generic image or rpi4 for the board image. A fresh dispatch creates a new approval sequence, so never dispatch to test connectivity. Check that the registry readback step succeeded. `platformctl describe hosts` then shows the new release as approved.

An approval is separate from installation media and from maintenance.

## Updates on the host

The update commands run on the host itself and belong to platform-agent, as decided in [ADR-016](../../adr/016-host-agent-and-shared-evidence.md). The timers in the image call them. `describe host` shows the window, the installed release and a pending one.

`apply host` starts the update journal of a new host. The agent verifies the build and deployment evidence of the installed image first and refuses if a journal exists. Never delete the journal to repeat this. If an update was interrupted or the machine booted its fallback slot, read the journal of the host before you write anything.
