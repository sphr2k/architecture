# Platform operator

Agreed target under [ADR-014](../adr/014-platform-operator.md). No live migration is implied.

## Public API

Use `platform.sphr2k.io/v1alpha1`. All three kinds are cluster-scoped. Ship structural schemas, CEL constraints and generated Go types with the operator in platform. Install CRDs in the operator slice before instances. Reject unknown policy fields and invalid references before activation.

| Kind | Desired state and writer | Observed state |
| --- | --- | --- |
| ImageGuardPolicy | Argo CD owns the singleton `default` from the Homelab policy manifest. | Each agent records active generation and digest locally. Export per-node readiness and errors as metrics. |
| NodeUpdate | The coordinator creates one object per node UID and approved release sequence. Immutable spec binds node, release, approval and model-specific digest. | Coordinator records verified post-boot evidence, observed version, boot ID and conditions. |
| RebootRequest | The coordinator creates one immutable request per operation, including standalone maintenance. Bind operation ID, node UID, current boot ID, reason and optional NodeUpdate UID. | Coordinator records drain, permit, execution and completion or blockage. |

Only policy belongs in Git. Render roles, version lines and maintenance windows from [inventory](homelab-inventory.md). Runtime requests and observations stay outside Argo pruning and self-healing. Never use a persistent reboot boolean. A standalone reboot grants no installation rights.

## Execution

Run one platform-operator pod on every managed node including the control plane. Separate watch, policy compilation, host synchronization and maintenance into COSI controllers. Use local COSI resources for intermediate results. Share validation and domain packages with platformctl. No CLI process watches the cluster.

Only the control-plane coordinator writes maintenance objects and their status. Use a read-only DaemonSet identity. Mount coordinator credentials only from a protected host path provisioned exclusively on the control plane. A role check inside a shared privileged DaemonSet is insufficient. Workers read requests and report local evidence through node-scoped channels. Keep one writer per status subresource.

Bake platform-agent into Kairos. Authenticate local calls over a peer-checked Unix socket. Persist accepted policy, trust material and operation journal across restarts. Bootstrap supplies a seed from the same policy source before protected workloads start. API loss preserves local verification and blocks new maintenance grants.

## Image verification

Start in audit mode. Support named templates, signers with one level of inheritance and explicit unsigned digest exceptions. Match repository patterns deterministically and reject ambiguous matches. Configure issuer, identity, trust root, transparency log and certificate transparency checks per signer. A failed verification never falls through to an unsigned exception.

Resolve HTTPS key references with persistent first-use trust or an explicit SPKI pin. Require explicit rotation on key changes. Validate and atomically activate a complete revision. A missing, deleted or invalid policy retains the last valid revision and reports degradation. Use public registries without Forge credentials.

Before enabling enforcement, demonstrate trustworthy image identity, mandatory plugin presence and hook execution in an isolated containerd spike. Keep registry and signature work outside the NRI callback.

## Maintenance and transition

Preserve [release checks, ordering and recovery](homelab-updates.md). Confirm the control plane first, then process workers serially. All reboot reasons share one queue. The coordinator owns cordon, drain and uncordon. Issue one short-lived permit bound to operation, target UID, boot ID and coordinator boot. Recheck the window and permit before starting. The agent independently verifies update approval and journals consumption before mutation.

A changed boot ID invalidates a request for execution. Confirm completion only from matching health and boot evidence. A repeated watch event, object recreation, deletion or expired permit cannot authorize a second attempt. Block unresolved operations until reconciled. Preserve unrelated cordons.

Keep existing timers authoritative during observation. Reconcile outstanding journals and disable the old cluster execution path before enabling operator grants. Never run two reboot authorities. The [edge](homelab-ingress.md) stays independent.
