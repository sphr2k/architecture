# platformctl operator reference

`platformctl` manages three kinds of object: the **hosts**, the **cluster** and its **apps**. The same five verbs work on all of them. The [specification](../../specs/platformctl.md) defines the behavior. `platformctl VERB KIND --help` lists the flags.

Run it in the private [homelab checkout](https://github.com/sphr2k/homelab), which contains the inventory `platform.yaml`.

| You want to | Command |
| --- | --- |
| see whether everything runs | `platformctl get hosts`, `get cluster`, `get apps` |
| look at one machine or app | `platformctl describe host xps`, `describe app radar` |
| know what a change would do | `platformctl plan hosts`, `plan cluster`, `plan apps`, `plan router` |
| make the change | `platformctl apply host xps`, `apply cluster`, `apply apps`, `apply router` |
| get a local file | `platformctl export kubeconfig`, `export media`, `export manifests` |

Without a name, a command covers all objects of the kind. `-o json` and `-o yaml` return the same data for scripts.

## Access

- **SSH.** Hosts need an SSH agent and a `known_hosts` file with independently verified keys. A node at Oracle brings its key in the inventory and is reached [through a server](../../specs/platformctl.md#hosts).
- **Kubernetes.** Write the kubeconfig once with `mise run kubeconfig`, which also signs in. See [cluster access](../../homelab/access.md).
- **Secrets.** Only an `apply` that writes a missing secret needs values. The plan names them. Then run the command through fnox: `fnox exec -- platformctl apply host xps`.

## Hosts

`plan host` compares the [managed files](../../specs/homelab-nodes.md#managed-files), private files, programs, packages, volume group and services with the Homelab repository.

`apply host` never reboots a machine and never restarts a running k3s or T4 service. If a change needs a restart, the plan says so. A private file is replaced if its secret stays the same. With another secret it stays as it is and needs a separate rotation. Only the Docker Hub login is always replaced, and it needs no restart. Run `plan host` through fnox too to see such a difference.

The `network` of a host needs `mac` (the wired adapter), `prefix`, `gateway` and `dns`. `apply host` writes changed connections but does not activate them. They apply after a restart of the host.

`describe host` shows the running snapshot, the update timer and whether a restart is due.

The [first installation](../../homelab/bootstrap.md) of a machine starts with `platformctl export media NAME`, which writes a complete disk image.

## Cluster

`plan cluster` lists what the [bootstrap](../../homelab/bootstrap.md#bootstrap-the-cluster) still has to create. Once the root Application exists, Argo CD owns the components, and the plan covers only the two bootstrap Secrets.

If one of them is lost, `fnox exec -- platformctl apply cluster` creates it again. If one is unusable, delete it with `kubectl` first.

## Apps

See [review and publish](../../homelab/README.md#review-and-publish).

## Router

`fnox exec -- platformctl plan router` compares the VPN accesses in the inventory with the LANCOM router, and `apply router` creates or changes them. Every router command needs the password from fnox and the host key of the router in `known_hosts`. Settings outside these accesses are not touched.

To give a second device its own access, add another entry below `router.vpn`. After a reset or exchange of the router, set up the internet connection and the password first, then run `apply router`.

## Updates

All hosts [update themselves](../../specs/homelab-updates.md).
