# ADR-018 — Three objects and five verbs in platformctl

Status: accepted

## Context

[ADR-008](008-platformctl.md) gave `platformctl` one domain per area and let each domain define its own resources. The Homelab domain grew commands instead of a model. `gitops` was a resource although it is a way of working. The dedicated edge had its own commands although it is a host like the others. Update state and ImageGuard state were resources although they describe a host. `node` and `cluster` wrapped a second command tree below `host`.

Every command also printed its own text. Only the GitOps commands used the shared `charmcli` plan, confirmation and output. `apply node` and `apply edge` wrote to a machine without showing a plan or asking.

`kubectl` stays predictable for the opposite reason. It has a small set of types, and the general verbs work on all of them. `kops` applies the same grammar to machines and clusters.

## Decision

`platformctl` manages three kinds of object. Each one runs on the one before it.

| Kind | Is | Desired state | Observed state |
| --- | --- | --- | --- |
| `host` | A machine, inside or outside the cluster | Inventory and managed files | The machine |
| `cluster` | The k3s cluster | Inventory and bootstrap manifests | Kubernetes API |
| `app` | One component under `cluster/` | Its source directory | GitOps repository and Argo CD |

Five verbs work on every kind. `plan` and `apply` change objects. `get`, `describe` and `export` do not.

- **No level between program and verb.** The command is `platformctl get hosts`. A new area adds a kind, not a domain. This replaces the domains of ADR-008.
- **Each verb exists once in the code.** It owns the plan view, the confirmation, progress and output formats through `charmcli`. A kind returns data and the steps of a change. It cannot print, prompt or skip the confirmation.
- **No special commands.** Work that does not fit a verb is either part of a plan or belongs to another tool.

`host` is the name because the edge is a machine outside the cluster and therefore no **node**. It also keeps `kubectl get nodes` distinct.

## Alternatives

- **Keep the domains and clean up below them.** `homelab` is the only domain. Cloud delivery and CI live in `sphr2k/ci` and need no operator CLI today.
- **`node` for cluster members and `edge` for the rest.** Two kinds with the same operations, code and update mechanism.
- **Custom resources and `kubectl` only.** Hosts and the bootstrap exist before the Kubernetes API does.

## Consequences

The command line changes in one release without aliases. Callers in `homelab` and `ci` change with it.

`observe l7` ends. It relied on a job that turned Argo CD synchronization back on after a crash, and that job no longer exists. Recording a restore proof ends because the inventory sets `setupWithoutRestore`.

[ADR-019](019-cictl.md) assigns delivery to a separate Go CLI. Workflow use of `platformctl` follows the same object and verb model as interactive use.

[ADR-022](022-router-in-platformctl.md) adds the kind `router`.

See the [specification](../specs/platformctl.md).
