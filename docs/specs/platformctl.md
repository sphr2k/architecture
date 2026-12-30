# platformctl specification

Agreed design under [ADR-018](../adr/018-platformctl-objects.md), [ADR-022](../adr/022-router-in-platformctl.md) and [ADR-008](../adr/008-platformctl.md). Check the installed version's help and the [operator guide](../platform/README.md) before running commands.

See [Go layout and selective builds](platform-builds.md) for shared packages and artifact boundaries.

## Grammar

```text
platformctl VERB KIND [NAME...] [flags]
```

- Every verb works on every kind, except that `router` has no `export`.
- Without a name the command covers all objects of the kind. There is one cluster and one router, so `cluster` and `router` take no name.
- Singular and plural are the same command: `get host xps` and `get hosts`.
- `export` names the artifact, because each kind has at most one: `export media`, `export kubeconfig`, `export manifests`.
- A verb without a kind shows help and does nothing.

## Kinds

See the [glossary](../../GLOSSARY.md#homelab) for the terms. The [inventory](homelab-inventory.md) is `platform.yaml` in the Homelab checkout.

| | `host` | `cluster` | `app` |
| --- | --- | --- | --- |
| Object | Every machine under `hosts` | The cluster in the inventory | Every `NN-name` directory below `cluster/platform` and `cluster/apps`, without its number |
| Desired state | Inventory, `infrastructure/hosts` | Inventory, published bootstrap manifests | The directory, rendered with `schema/` |
| Observed state | The machine through SSH, its Node through the Kubernetes API | Kubernetes API | GitOps repository, Argo CD Application |

## Verbs that change objects

| | `host` | `cluster` | `app` |
| --- | --- | --- | --- |
| `plan` | Compare the machine with the inventory | List what the bootstrap still has to create | Render and compare with the published manifests |
| `apply` | Converge the machine | Create it | Publish to the GitOps repository |

`plan` reads, renders and compares. It changes nothing outside temporary files. `apply` runs the same planning, shows the plan and asks once. It then executes exactly the steps of that plan. An empty plan ends successfully without a question.

- `--yes` skips the question and nothing else. Without a terminal and without `--yes`, `apply` stops before the first change.
- A plan names every change and what is different, for example `Updates.Window.Worker 16:00 → 04:00`. It lists consequences such as a required restart as risks. Secrets appear by name only.
- A plan that must not run states why. `apply` refuses it, with `--yes` too.
- Steps run in order. The first failure stops the run. A second `apply` plans only what is still missing.

### Hosts

The [node lifecycle](homelab-nodes.md) defines the contract. The plan covers managed files, private files, programs, packages, the LVM volume group and the services.

- An existing private file is replaced only if it keeps its secrets, except for the Docker Hub login. If another secret is available and differs, the plan reports that it needs a separate rotation. An update never shows the content.
- `apply` never reboots a machine and never restarts a running k3s or T4 service. It reports that a restart is required.
- [Automatic updates](homelab-updates.md) run separately.

`platformctl` connects over SSH with keys from the agent and verified host keys, to the `address` in the inventory. The address of a node at Oracle is in the tunnel, so its connection goes through a server that has a tunnel. If one server does not get there, the next one is tried. Both hosts are verified: the server with `known_hosts`, the node with `sshHostKey` or, without it, `known_hosts`.

The first `apply host` installs the tunnel. The media cannot bring it, because its key is a secret. Until then, and if all tunnels are down, `plan host` and `apply host` take `--address IP:PORT` for one host. It names another way to SSH on that host, such as the local end of an OCI Bastion port forwarding. The host key and the name of the machine are checked as usual.

### Cluster

The plan reads the published GitOps revision and names its commit. It covers Cilium, CoreDNS, Argo CD, the two bootstrap Secrets and the root Application, in this order. Never seed local drafts. Resources whose API does not exist yet are left to Argo CD.

The root Application is the handoff. After it exists, Argo CD owns all components, and the plan covers only the two bootstrap Secrets.

`plan` and `apply` use the administrative access of the first server that answers over SSH, because no other access exists before the handoff. `get` and `describe` use the exported kubeconfig.

### Apps

`apply` renders once and publishes one commit with exactly the reviewed tree. It stops if the tree, the checkout or the remote branch changed after the plan. Uncommitted source edits are included. Local publication requires no CI run. Argo CD applies the result. The last step asks Argo CD to refresh the changed apps when a kubeconfig is available.

With names, only the files of these apps are published. Adding or removing an app changes the shared list of Applications and therefore needs `apply apps`.

In a terminal, `plan` and `apply` offer the complete diff in `$EDITOR` or VS Code. Closing the editor grants no permission. Temporary files are removed afterwards.

A plan that deletes more than 20 files is refused. `--allow-mass-deletions` overrides this for one run.

### Router

The kind `router` manages the IKEv2 accesses below `router.vpn` on the LANCOM router and nothing else. An access consists of an address pool, a network rule, an identity with the pre-shared key and a peer. `apply` also turns on the VPN module.

- `plan` reads the entries over SSH and compares the columns that it manages. A different key is reported as different, without its value.
- `apply` runs one LCOS command per entry, each over its own connection. The first failure stops it.
- Peers carry the comment `Managed by platformctl`. An access with this comment that is not in the inventory is deleted. Others are never touched.
- Every command needs the password of the router, also `plan` and `get`. The host key must be in `known_hosts`.
- `get` shows `Differs` if a plan would have changes, the version of LCOS and the number of open tunnels.

## Verbs that do not change objects

| | `host` | `cluster` | `app` |
| --- | --- | --- | --- |
| `get` | Role, state, operating system, Kubernetes version, address | State, version, ready nodes and apps | Sync, health, scope, wave, namespace |
| `describe` | System, updates, Kubernetes, ImageGuard | API, nodes, bootstrap, GitOps | Source, Argo CD, resources, images |
| `export` | `media`: disk image with the first-boot configuration | `kubeconfig`: local OIDC access | `manifests`: rendered YAML |

An unreachable object is shown with the state `Unknown` and the reason. It does not hide the others. Missing or outdated observations are named as such and never shown as success. ImageGuard coverage says that a rule exists, not that a signature was verified.

`export` writes local files and nothing else. `--to` selects the destination. An existing file with different content is never overwritten.

- `export media NAME` downloads the official image of openSUSE Leap, checks its signature and adds the first-boot configuration, without secrets. The inventory decides the format: `NAME.qcow2` for the import at Oracle, `NAME.img` for the SD card or USB device of a node. Upload and writing to a device are separate. We build no images of our own.
- `export kubeconfig` needs no secrets. It writes `~/.kube/projects/<context>.yaml`, which is the default for all other commands. The file has a context for the API address, for each other server and for the public route. It replaces its own earlier export, but no file with another user or a credential.

## Output

All commands use the [charmcli](https://github.com/sphr2k/charmcli) command and visual language. Kinds return data only.

- `-o` selects the format everywhere: `human`, `json` and `yaml`, for `get` also `wide` and `name`, for `export` also `name`.
- The result goes to stdout. The plan of an `apply`, progress, questions and errors go to stderr.
- Exit status: `0` success, `1` declined, `2` error, `130` cancelled.

## Secrets

The inventory names every secret by provider and key. `platformctl` reads the value from the environment variable of that key. Run commands that need values through fnox, for example `fnox exec -- platformctl apply host xps`. Plans work without values and compare them when they are present. Never put values in Git, manifests, arguments, logs or plan output.

## Cluster credential handoff

1. The inventory names the Doppler read-only service token and the Argo CD repository credentials with distinct references. Only the repository reference is rendered into an ExternalSecret.
2. `apply cluster` creates a missing `external-secrets/doppler-token` with the key `token`, and the GitHub App repository Secret with the repository label, Git type and exact inventory URL. Both start without controller ownership. Inputs are validated before writing. Existing Secrets are preserved. A foreign owner or another identity blocks the plan.
3. The ClusterSecretStore consumes the token. Never declare an ExternalSecret for it or grant ESO ownership.
4. Argo CD installs ESO, the ClusterSecretStore and the repository ExternalSecret. Only the repository Secret is adopted in place with `creationPolicy: Owner` and `deletionPolicy: Retain`. Protect the declaration from pruning. Redis and runtime credentials remain separate.

A missing or invalid token cannot repair itself through the store that depends on it. If a bootstrap Secret is missing, `apply cluster` creates it, also after the handoff. If it is unusable, delete it with `kubectl` first.

Rotate the service token with overlapping validity. Verify a fresh provider read before revoking the old token. ESO handles ongoing repository credential refresh.
