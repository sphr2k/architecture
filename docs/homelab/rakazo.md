# Rakazo operations

Rakazo is a self-hosted personal assistant: chat, scheduled tasks and a sandboxed computer per bot. This guide covers the single-user deployment from [Homelab issue 87](https://github.com/sphr2k/homelab/issues/87). The private [source](https://github.com/sphr2k/homelab/tree/main/kluctl/apps/20-rakazo) is the authority for what runs. Product behavior is in the upstream docs for [Kubernetes](https://github.com/elie222/rakazo/blob/main/docs/self-host-kubernetes.md), [accounts](https://github.com/elie222/rakazo/blob/main/docs/self-host-accounts.md), [storage](https://github.com/elie222/rakazo/blob/main/docs/self-host-storage.md), [backups](https://github.com/elie222/rakazo/blob/main/docs/self-host-backups.md) and [upgrading](https://github.com/elie222/rakazo/blob/main/docs/self-host-upgrading.md). Use the [cluster access guide](access.md) for `kubectl`. Run commands from the Homelab checkout.

## Overview

Namespace `rakazo` runs the web, API and worker Deployments and a PostgreSQL 18 StatefulSet, all on the storage worker. Namespace `rakazo-computers` holds the bot computers. Images come from `ghcr.io/elie222/rakazo` (`app` and `computer`) and Docker Hub (`postgres`), each pinned by digest in `settings.yaml`. They are unsigned, so [ImageGuard](imageguard.md) reports audit findings during development mode.

- A browser reaches `rakazo.<cluster.domain>` through the shared gateway, which runs the Cloudflare Access login first.
- The route forwards to the web pod. It proxies API calls and event streams to the API and computer screens to the computer pod. WebSocket upgrades and long streams are allowed on the route.
- The API and worker share the `rakazo-data` volume and use PostgreSQL as the job queue and store.
- To start a computer, the API or worker creates a pod in `rakazo-computers` through the Kubernetes API. The web, API and worker reach it on the screen ports.
- Model providers and MCP servers are reached over the internet on ports 80 and 443 only.

## Access and accounts

Two logins protect the app. The outer gate is the gateway's Cloudflare Access OIDC login. The inner login is Rakazo's own password login, with `SIGNUPS_ENABLED=false`, so nobody can register.

Only `/novnc/session/` skips the outer gate, through the route `rakazo-screen` and its SecurityPolicy `rakazo-screen-allow-unauthenticated`. The screen page runs in a CSP sandbox with an opaque origin, so its scripts and WebSocket carry no gateway cookies. Rakazo checks the signed screen capability in the path on every request and answers 403 without one. Keep this exemption limited to that prefix.

The Argo CD PostSync Job `rakazo-bootstrap` creates the owner account and workspace from `OWNER_EMAIL` and `OWNER_PASSWORD`. It runs on every sync and leaves a verified account unchanged. It is not a password rotation. Change the password in the app. The owner is also the server admin through `RAKAZO_ADMIN_EMAILS`.

All credentials sit in one Doppler key, `RAKAZO_CREDENTIALS` in `homelab/prd`, a JSON object. An ExternalSecret renders it into the Secret `rakazo`. The fields are `POSTGRES_PASSWORD`, `APP_DB_PASSWORD`, `ENCRYPTION_KEY`, `BETTER_AUTH_SECRET`, `SCREEN_PROXY_SECRET`, `OWNER_EMAIL` and `OWNER_PASSWORD`. Never change `ENCRYPTION_KEY`: it unwraps stored secrets and content. A changed database password does not reach an initialized database.

## Configuration

Plain settings are in the ConfigMap `rakazo-config`. Version pins are in `settings.yaml`. Publish changes through the [GitOps procedure](README.md#validate).

The owner configures models and MCP servers in the app under Settings, not in GitOps. The egress policy blocks private and LAN endpoints, so an MCP server must be reachable on a public address over 80 or 443.

Storage:

| Volume | Size | Class | Used by |
| --- | --- | --- | --- |
| `data-rakazo-postgres-0` | 20Gi | `openebs-lvm-retain` | PostgreSQL |
| `rakazo-data` | 30Gi | `openebs-lvm-shared-retain` | API and worker at `/data` |

OpenEBS LVM rejects a second mount of a ReadWriteOnce volume on the same node unless the class sets `shared: "yes"`. Only `openebs-lvm-shared-retain` does, and it also retains the volume. Use it only for cooperating pods. Both claims and both namespaces are `Prune=false,Delete=false`, so neither Argo CD nor a removed manifest deletes them.

## Operations

Check the rollout:

```sh
kubectl -n rakazo get pods,pvc
```

Argo CD runs two Jobs. The Sync hook `rakazo-migrate` (wave 18) applies migrations and the runtime database login on every sync. The PostSync hook `rakazo-bootstrap` follows a healthy sync. Read a failure from the Job logs.

```sh
kubectl -n rakazo logs job/rakazo-migrate
```

The worker drains running turns before it stops and may take up to 50 minutes to terminate. Wait for it instead of deleting the pod.

### Computer sandbox boundary

The API and worker use the ServiceAccount `rakazo-controller`. Its Role in `rakazo-computers` allows creating, getting and deleting pods and creating and getting `pods/exec`. Web, PostgreSQL and the Jobs have no API token. Inspect computers:

```sh
kubectl -n rakazo-computers get pods,resourcequota
```

Each layer bounds a computer independently.

- **Capacity.** A ResourceQuota allows one pod and 2 CPU and 3Gi memory in limits. A LimitRange supplies requests of 500m CPU, 1Gi memory and 2Gi ephemeral storage and limits of 2 CPU, 3Gi memory and 8Gi ephemeral storage. Do not set `KUBERNETES_SANDBOX_*_LIMIT`. The app then sets limits only, Kubernetes copies them into requests, and an 8Gi ephemeral request exceeds the quota.
- **Admission.** The ValidatingAdmissionPolicy `rakazo-computers` admits exactly one container from the `computerImage` in `settings.yaml` (or `previousComputerImage` during an upgrade). It denies volumes, init and ephemeral containers, host namespaces and ports, privilege, added capabilities, mounted tokens, Secret-based environment variables, and uid or gid other than 1000. Pod Security `baseline` is enforced and `restricted` audited.
- **Network.** Computers accept traffic only from the API, worker and web on ports 6080 and 6100-6199. They reach DNS and the internet on ports 80 and 443. RFC1918 ranges and `100.64.0.0/10` are denied. Node addresses and the Kubernetes API are not reachable.
- **Persistence.** A workspace has no volume. On an orderly stop the controller checkpoints the bot home through `pods/exec` into `/data/homes/<botId>` on `rakazo-data`. A crash or abrupt pod loss loses changes since the last checkpoint.

The API and worker themselves may also reach the Kubernetes API on port 6443 and the internet, with the same private ranges denied.

## Backup and recovery

The platform has no backup tool such as Velero or VolSync. Take a manual backup before every upgrade and after significant changes. Keep copies off the node, encrypted. Store these three items:

1. A PostgreSQL dump taken as the owner role `rakazo`. The runtime role `rakazo_app` sees only rows allowed by row-level security and produces an incomplete dump.
2. An archive of `/data` from the API pod.
3. `RAKAZO_CREDENTIALS` in Doppler. Without the matching `ENCRYPTION_KEY`, the database and archive are unreadable.

```sh
kubectl -n rakazo exec rakazo-postgres-0 -- pg_dump -U rakazo -d rakazo -Fc > rakazo.dump
```

```sh
kubectl -n rakazo exec deploy/rakazo-api -- tar -C /data -cf - . > rakazo-data.tar
```

Stop active computers first so their homes are checkpointed. Verify the dump and the archive list:

```sh
pg_restore --list rakazo.dump
```

```sh
tar -tf rakazo-data.tar
```

The `openebs-lvm-snapshot` VolumeSnapshotClass can snapshot the two claims. Its snapshots live in the node's volume group, so they protect against a bad change but not against losing the node. They also have a `Delete` deletion policy.

To recover, restore `RAKAZO_CREDENTIALS` first, then let Argo CD recreate the stack so the migrate Job builds the schema. Restore the database and the `/data` tree with the writers stopped, following the upstream [restore procedure](https://github.com/elie222/rakazo/blob/main/docs/self-host-backups.md#restore). Replace the pod and service names with the ones above. Use the owner role for `pg_restore` and run it as a single transaction. Then check the owner login, a chat history and a bot computer.

## Upgrade

1. Read the upstream [upgrade notes](https://github.com/elie222/rakazo/blob/main/docs/self-host-upgrading.md) for the target release, in particular migrations that rule out a rollback.
2. Back up as above.
3. In `settings.yaml`, set `appImage` and `computerImage` to the matching pair of one release, both by digest. Set `previousComputerImage` to the computer image that was running, so the policy still admits computers from before the change.
4. Publish through the [GitOps procedure](README.md#validate). The migrate Job runs as part of the sync.
5. Verify the owner login, a chat and a new computer. Check the migrate Job logs.
6. Set `RAKAZO_DEPLOYED_MIGRATIONS` in the ConfigMap `rakazo-migration-state` to the comma-joined directory names under `/app/packages/db/prisma/migrations` of the running image, once no old API or worker pods remain. Clear `previousComputerImage`. Publish again.

An empty `RAKAZO_DEPLOYED_MIGRATIONS` holds back deferred drops, which is the safe choice. Roll back only to a release whose schema is compatible with the migrated database, otherwise restore the backup. Restore the earlier `RAKAZO_DEPLOYED_MIGRATIONS` value with the image.

## Removal

1. Back up as above and confirm the copies restore.
2. Remove the Rakazo include from `kluctl/apps/deployment.yaml` and publish through the [GitOps procedure](README.md#validate). Argo CD removes the workloads, policies and route.
3. Namespaces and volume claims are `Prune=false,Delete=false`, so they remain. Delete the claims after the backup is confirmed. The classes use `Retain`, so also delete the released PersistentVolumes and then the LVM volumes on the node.
4. Delete both namespaces.
5. Remove `RAKAZO_CREDENTIALS` from Doppler last. It is the only copy of `ENCRYPTION_KEY`.

## Sizing

Measured on 2026-12-22 with v0.39.0. Idle memory is roughly 550 to 600Mi for the API, 270Mi for the worker, 145Mi for web and 125Mi for PostgreSQL, with under 60m CPU in total. An idle computer desktop used 210m CPU and 395Mi; browsing in it uses more. A running computer requests 500m CPU and 1Gi memory and is limited to 2 CPU and 3Gi. The quota allows one computer, so the worst case is the idle total plus one computer at its limit. With one computer running, the worker node had about 62% of its memory requested and 26% of its CPU.
