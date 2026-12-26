# Platform operator

Agreed target under [ADR-014](../adr/014-platform-operator.md). No live migration is implied.

See [Go layout and selective builds](platform-builds.md) for shared packages and artifact boundaries.

## Public API

Use `platform.sphr2k.io/v1alpha1`. All kinds are cluster-scoped. Ship structural schemas, CEL constraints and generated Go types with the operator in platform. Install CRDs in the operator slice before instances. Reject unknown policy fields and invalid references before activation.

| Kind | Desired state and writer | Observed state |
| --- | --- | --- |
| ImageGuardPolicy | Argo CD owns the singleton `default` from the Homelab policy manifest. | The operator pod on each node writes its own entry in `status.nodes`: cached generation and digest, mode, connection, last failure and current problem. |
| NodeUpdatePolicy | Argo CD owns the singleton `default`. Render version lines, enablement and role windows from inventory. Initially allow one unavailable node. | The operator pod on each node writes the Kairos, k3s, agent and operator version to its own entry in `status.nodes`. The coordinator owns all other status fields, including target release, active node and conditions. |
| NodeConfigPolicy | Argo CD owns any number of policies. Each one selects nodes by label and lists files with absolute paths. | The operator pod on each selected node writes its own entry in `status.nodes`: generation, `Applied` or `Failed`, and the first failed file with a message. |

All policies live in Git. Keep runtime state out of rendered YAML. Update-related reboots are part of update reconciliation. Standalone maintenance is out of scope.

## Execution

Run one platform-operator pod on every managed node including the control plane. Separate watch, policy compilation, host synchronization and maintenance into COSI controllers. Use local COSI resources for intermediate results. Share validation and domain packages with platformctl. No CLI process watches the cluster.

Only the control-plane coordinator writes the maintenance fields of NodeUpdatePolicy status. The DaemonSet identity is read-only except for patching the status of the policies and writing events in its own namespace. Its status entries are observations for people and never grant maintenance. Mount coordinator credentials only from a protected host path provisioned exclusively on the control plane. A role check inside a shared privileged DaemonSet is insufficient. Workers read policy status and report local evidence through node-scoped channels. Keep one writer per status field.

Bake platform-agent into Kairos as the boot version and fallback. Authenticate local calls over a Unix socket by container, not by UID: resolve the peer process through its pidfd and cgroup, and accept only the operator and installer containers that containerd reports over NRI. This holds when the operator runs in a user namespace. Cache accepted ImageGuard policy and trust material for offline verification. Keep COSI state in memory. Bootstrap supplies a seed from the same policy source before protected workloads start. API loss preserves local verification and blocks new maintenance grants.

## Agent updates

Update the agent through its image digest in GitOps, without a Kairos image or a reboot. The operator DaemonSet runs the platform-agent image in a second unprivileged container, `agent-installer`, which asks the agent over the socket to install that image and keeps the connection open.

The agent resolves the calling container to its image and requires the platform-agent repository and a `verified` signature under the cached policy, even in audit mode. It reads the binary from the local containerd content store and compares it with the running one. The caller never supplies a binary, and the agent needs no network access. A different binary goes to `/run/platform-agent/next` and the agent exits.

systemd always starts the agent from the Kairos image, which executes `next` once. If the new version exits, the agent from the image runs again until the installer retries. After a reboot, the installer installs the declared version again. Changes to the systemd unit still need a Kairos image.

Take operator and agent from one release and change both digests together. When their versions differ for 10 minutes, the operator logs a warning and records an `AgentVersionMismatch` event on its pod.

Sync the ImageGuard policy before the DaemonSet. The installer fails until the agent has a policy that accepts its image, so a policy that waits for a healthy DaemonSet never arrives.

## Node configuration

NodeConfigPolicy is for settings that may arrive after the cluster is up. The kernel, packages and everything k3s needs before it starts stay in the image. Disks, network, SSH and joining the cluster stay with `platformctl apply host`. A setting has one owner. Only a value in the image may be overridden on purpose.

```yaml
apiVersion: platform.sphr2k.io/v1alpha1
kind: NodeConfigPolicy
metadata:
  name: base
spec:
  nodeSelector: {}
  files:
    - path: /run/sysctl.d/50-inotify.conf
      content: |
        fs.inotify.max_user_instances = 1024
    - path: /run/systemd/system/example.service.d/50-memory.conf
      content: |
        [Service]
        MemoryMax=1G
      restart: example.service
```

The operator sends the files of all matching policies to the agent on every change and once a minute. The agent compares them with the host and starts the transient unit `platform-node-config.service` only if something differs. That unit runs the binary of the current agent, so changes to this logic arrive with agent updates.

| Path | On change | On removal |
| --- | --- | --- |
| `/run/sysctl.d/*.conf` | Set the listed values. Glob patterns are not supported. | Restore the values from before the first change. |
| `/run/modules-load.d/*.conf` | Load the modules by their real names. Aliases and options from `modprobe.d` are not supported. | Modules stay loaded until the next reboot. |
| `/run/systemd/system.conf.d/*.conf` | Re-execute systemd. | Re-execute systemd. |
| `/run/systemd/system/` | Reload systemd. | Reload systemd. |

`restart` names a unit to restart after a change or removal of any file. A unit restarts once per change. A failed restart stays in the status until the unit is active.

- **Allowed paths:** the agent argument `--node-config-policy-allowed-paths` takes a comma-separated list and defaults to `/run`. Other paths, and links that lead out of an allowed path, are rejected. This prevents mistakes and does not protect against an administrator.
- **Conflicts:** if several policies set the same path on a node, the policy whose name sorts first wins. The others report `Failed` and name it.
- **Failures:** a failed file does not stop the others. The status names the first failed file. The journal of the agent lists all of them.
- **API outage:** the host keeps its files.
- **Reboot:** files and the record of applied changes are gone. The operator applies the policies again.

## Image verification

Start in audit mode. Support named templates, signers with one level of inheritance and explicit unsigned digest exceptions. Match repository patterns deterministically and reject ambiguous matches. Configure issuer, identity, trust root, transparency log and certificate transparency checks per signer. A failed verification never falls through to an unsigned exception.

Resolve HTTPS key references with persistent first-use trust or an explicit SPKI pin. Require explicit rotation on key changes. Validate and atomically activate a complete revision. A missing, deleted or invalid policy retains the last valid revision and reports degradation. Use public registries without Forge credentials.

Before enabling enforcement, demonstrate trustworthy image identity, mandatory plugin presence and hook execution in an isolated containerd spike. Keep registry and signature work outside the NRI callback.

## Maintenance and transition

Kubernetes owns all durable coordination state. No local operation journal, replay log or persistent COSI database. Use the [maintenance protocol](homelab-updates.md) and derive progress from current observations.

Keep existing timers authoritative during observation. Confirm hosts are idle, import verified release baselines into Kubernetes and disable the old cluster execution path before enabling operator grants. Never run two reboot authorities. The [edge](homelab-ingress.md) stays independent.
