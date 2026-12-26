# Homelab inventory

M1 target under [ADR-012](../adr/012-platform-yaml.md). One private `platform.yaml` describes one cluster. Both [node management](homelab-nodes.md) and GitOps consume the same validated revision. This contract includes planned fields. Check the installed CLI before changing live inventory.

The [dedicated edge](homelab-ingress.md#edge) shares the host inventory. It stays outside Kubernetes membership and coordinated cluster releases.

## JSON Schema

The platformctl inventory package owns `platform.schema.json` (JSON Schema Draft 2020-12). Define structure, required fields, types, enums and role-specific requirements once in the schema. Reject duplicate YAML keys before conversion. Go checks cross-field rules such as address uniqueness, provider resolution and image compatibility.

Embed the schema with `go:embed`. Local plan, apply, rendering and CI use the same offline validator. Publish the identical file with each CLI release. Pin the YAML language server directive in the private inventory to that release asset for completion and diagnostics. Update the pin together with the CLI.

## Required inputs

| Path | Contract |
| --- | --- |
| `platform.os` | Distribution `leap` and the quoted version, which must match the running hosts. |
| `platform.kubernetes` | Distribution `k3s` and the quoted major.minor version that charts are rendered for. The exact version is in the plans of the system-upgrade-controller. |
| `platform.updates` | Explicit boolean enabled. maintenanceWindow requires an IANA timezone and controlPlane and worker starts in local HH:MM. Each lasts one hour. Worker starts at least one hour later on the same day. An edge needs its own start `edge`. |
| `cluster` | Nonempty name, context and apiServerHost. For M1 the API host is the control-plane LAN address on port 6443. |
| `cluster.gitops` | HTTPS repository URL, revision and credentials reference for the repository GitHub App. |
| `cluster.externalSecrets.token` | Bootstrap-only reference to the read-only service token (`DOPPLER_TOKEN`) when enabling the [credential handoff](platformctl.md#cluster-credential-handoff). |
| `secrets.providers.<id>` | Doppler type, project and config. Each reference has the form `{secretRef: {provider: <id>, key: <key>}}`. |
| `hosts.defaults.ssh` | User, port and nonempty authorizedKeys list of public keys. Shared by all hosts. M1 has no per-host SSH override. |
| `hosts.<name>` | Unique Kubernetes-compatible name other than `edge`, role, private IPv4 address, architecture and k3s inputs. Reserve defaults for shared settings. |
| `gateway.wireguardPrivateKey` | Reference to the key of the worker that ends the tunnel of the edge. |
| `edge` | Architecture, WireGuard key reference and the values of the VM at Oracle. Its name is always `edge`. |
| `hosts.<name>.network` | Requires MAC, prefix, gateway and DNS. Match a single physical adapter and a usable address and gateway on the same subnet. |

Exactly one control-plane and zero or more workers. The role and the name select the [managed files](homelab-nodes.md#managed-files).

The control-plane k3s block requires serverToken, agentToken, oidcIssuer and oidcClientID references. A worker receives only the secure agentToken reference. Keep server credentials off workers. Distinguish the initial agent password from the CA-bound join token.

## Validation and projection

Reject duplicate keys, unknown fields in the managed schema, duplicate addresses or MACs, malformed versions, invalid windows and unresolved provider names before side effects. Report field paths without values. Check references structurally offline. Resolve values only for the consuming operation.

Derive topology, RBAC, API endpoints and bootstrap targets from the same model. Keep runtime status outside the file. Directories in `cluster/` select components. Adding a worker changes inventory alone for membership and generated permissions. Test a rename and a second worker across both consumers, including a render with no provider credentials.
