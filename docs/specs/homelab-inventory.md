# Homelab inventory

> [ADR-023](../adr/023-oci-worker.md) and the [OCI worker specification](oci-worker.md) supersede the standalone edge design below. The legacy details apply until the edge is gone.

M1 target under [ADR-012](../adr/012-platform-yaml.md). One private `platform.yaml` describes one cluster. Both [node management](homelab-nodes.md) and GitOps consume the same validated revision. This contract includes planned fields. Check the installed CLI before changing live inventory.

The [dedicated edge](homelab-ingress.md#edge) shares the host inventory. It stays outside Kubernetes membership and coordinated cluster releases.

## JSON Schema

The platformctl inventory package owns `platform.schema.json` (JSON Schema Draft 2020-12). Define structure, required fields, types, enums and role-specific requirements once in the schema. Reject duplicate YAML keys before conversion. Go checks cross-field rules such as address uniqueness, provider resolution and image compatibility.

Embed the schema with `go:embed`. Local plan, apply, rendering and CI use the same offline validator. Publish the identical file with each CLI release. Pin the YAML language server directive in the private inventory to that release asset for completion and diagnostics. Update the pin together with the CLI.

## Required inputs

| Path | Contract |
| --- | --- |
| `platform.os` | Distribution `leap` and the quoted version, which must match the running hosts. |
| `platform.kubernetes` | Distribution `k3s`, its exact version such as `v1.36.8-k3s1` and the digest of its image. The upgrade plans refer to them. Charts are rendered for the minor version. |
| `platform.kubernetes.*` | References that all servers share: `serverToken`, `agentToken`, `oidcIssuer` and `oidcClientID`. |
| `platform.datastore` | Optional. Distribution `t4`, exact version, digest, the S3 endpoint and bucket with their credentials, and the certificate that the servers share. Without it, k3s uses SQLite, which serves one server only. |
| `platform.dockerHub` | Optional. Username and token of a Docker Hub account for registries without anonymous pulls, such as `dhi.io`. The kubelet and ImageGuard get it [on the node](homelab-nodes.md#managed-files). Use a token that can only read and does not expire. |
| `platform.updates` | Explicit boolean enabled. maintenanceWindow requires an IANA timezone and the start `nodes` in local HH:MM. An edge needs its own start `edge`. |
| `cluster` | Nonempty name, context and apiServerHost. The API host is the LAN address of a server, on port 6443. With several servers it can also be an address that no node has and that keepalived moves between them. |
| `cluster.gitops` | HTTPS repository URL, revision and credentials reference for the repository GitHub App. |
| `cluster.externalSecrets.token` | Bootstrap-only reference to the read-only service token (`DOPPLER_TOKEN`) when enabling the [credential handoff](platformctl.md#cluster-credential-handoff). |
| `secrets.providers.<id>` | Doppler type, project and config. Each reference has the form `{secretRef: {provider: <id>, key: <key>}}`. |
| `hosts.defaults.ssh` | User, port and nonempty authorizedKeys list of public keys. Shared by all hosts. M1 has no per-host SSH override. |
| `hosts.<name>` | Unique Kubernetes-compatible name other than `edge`, role, private IPv4 address and architecture. Reserve defaults for shared settings. |
| `hosts.<name>.role` | `server` or `agent`, as in k3s. |
| `hosts.<name>.taints` | Optional. Keeps ordinary pods away, for example `node-role.kubernetes.io/control-plane:NoSchedule`. |
| `hosts.<name>.joinToken` | Only for an agent. The token with the checksum of the cluster CA. |
| `gateway.wireguardPrivateKey` | Reference to the key of the node that ends the tunnel of the edge. This node has no taint. |
| `edge` | Architecture, WireGuard key reference and the values of the VM at Oracle. Its name is always `edge`. |
| `router` | Optional. Private IPv4 address, user and password reference of the LANCOM router. |
| `router.vpn.<name>` | One IKEv2 access: `hostname` as the identity of the router, `clientID` in the form of an email address, `clientPool` as `first-last`, the reachable `networks` and the `psk` reference with 20 to 64 letters, digits, `-` or `_`. One device uses an access at a time. |
| `hosts.<name>.oci` | Only for an agent at Oracle, instead of `network`. The `privateAddress` of the network card, `sshPort`, and, once the machine exists, its `publicAddress` and `sshHostKey`. SSH uses the public address. `hosts.<name>.address` is then the one in the tunnel. |
| `hosts.<name>.wireguard` | One end of the static tunnels to Oracle: `publicKey`, the `privateKey` reference and, at home, the `address` in the tunnel. [Managed files](homelab-nodes.md#managed-files) of every host can name `wireguard.<name>.address`, `.nodeAddress`, `.publicKey` and `.publicAddress`, and their own `host.wireguardPrivateKey`. |
| `hosts.<name>.network` | Required at home. MAC, prefix, gateway and DNS. Match a single physical adapter and a usable address and gateway on the same subnet. |

Two independent properties describe a node:

- **The role** says what k3s runs there. A `server` runs the API and, with `platform.datastore`, T4. An `agent` only runs pods.
- **The taints** say which pods may run there. A server without a taint takes ordinary pods as well.

At least one server is required. More than one needs `platform.datastore`. The role and the name select the [managed files](homelab-nodes.md#managed-files).

An agent receives only its `joinToken`. Keep server credentials off agents. `agentToken` is the password that the servers accept. The join token contains it together with the checksum of the CA.

## Validation and projection

Reject duplicate keys, unknown fields in the managed schema, duplicate addresses or MACs, malformed versions, invalid windows and unresolved provider names before side effects. Report field paths without values. Check references structurally offline. Resolve values only for the consuming operation.

Derive topology, RBAC, API endpoints and bootstrap targets from the same model. Keep runtime status outside the file. Directories in `cluster/` select components. Adding an agent changes inventory alone for membership and generated permissions. Test a rename and a second agent across both consumers, including a render with no provider credentials.
