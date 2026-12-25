# ImageGuard operations

Use the [cluster access guide](access.md) and a CLI matching the installed
[operator and agent](../specs/platform-operator.md). Follow [ADR-014](../adr/014-platform-operator.md).
Check the deployed version before using hook diagnostics. A policy can exist
before a node supports verification.

## Inspect policy and coverage

Run these commands from the Homelab checkout.

```sh
mise run platformctl -- homelab describe imageguard
kubectl get imageguardpolicy default -o yaml
kubectl -n platform-operator get pods -o wide
```

Compare the desired generation with the cached generation and digest on each
node. Check the operator logs when observations are missing. An old agent,
unavailable socket or boot ID mismatch can prevent synchronization. A deleted
or rejected policy leaves the previous accepted snapshot in place.

The CLI groups Kubernetes image IDs by node. A signer match means a rule
exists. Only a successful verification proves the signature. An exception
covers one repository and SHA-256 digest. Investigate unresolved IDs on the
host. Kubernetes can display an alias when several names share a config.

## Seed a cluster node

Use a platformctl revision with ImageGuard OEM support. The source is
`cluster/platform/15-platform-operator/30-imageguard.yaml`.
The same singleton supplies Argo CD and the initial host snapshot.

```sh
mise run platformctl -- host oem diff <node>
mise run platformctl -- host oem apply <node>
mise run platformctl -- host oem diff <node>
```

Review all changes before applying. Stage `91-imageguard.yaml` installs
`/etc/platform-agent/imageguard-seed.json`. On first boot systemd-tmpfiles
copies it to `/var/lib/rancher/platform-agent/imageguard.json` only if absent.
A later OEM apply must preserve the accepted snapshot. Compare the seed
digest with the compiled policy at provisioning time. Subsequent policy
changes reach the agent through the operator. Refresh the seed before
provisioning replacement nodes.

The stage also installs `config-v3.toml.d/91-imageguard.toml` under the k3s
containerd configuration directory. Check that the generated configuration
imports this directory and the runtime supports the NRI default validator.
An unchanged OEM diff proves file delivery only. The runtime reads the
configuration on startup. Requiring the plugin blocks new container
creation when the plugin is absent, even with an audit policy.

## Upgrade the policy schema

If Argo CD reports undeclared fields during server-side comparison, sync
only the ImageGuard CRD from the intended GitOps revision. Confirm the new
fields in the live schema, then hard-refresh the application and verify the
policy generation, operator image and both agents' digests. A successful
selective sync alone does not establish that the policy changed.

## Review a new release

Edit the singleton in the Homelab operator slice. Use a named template and
exact signer identity. For GitHub private Sigstore, check the reusable
workflow and its ref (`refs/heads/main` of `sphr2k/ci`), calling repository, source ref, signed timestamp and SLSA predicate.
For Kubernetes promotion attestations require the promotion predicate.
For a public key verify the SPKI pin before rotation. Keep unsigned exceptions
out of signer namespaces. Never add an exception to resolve a failed signature.

Publish through the [GitOps procedure](README.md#validate). Check both node
observations after Argo sync. On an agent with container audit support, use
the full ID from the local runtime and check the returned repository,
manifest digest, config digest, policy digest and decision.

```sh
sudo k3s crictl ps -a --no-trunc
sudo /usr/lib/platform-agent audit-container <container-id>
sudo journalctl -b -t imageguard
```

## Gate enforcement and recover

Keep audit mode until both architectures pass the live checks. A connected
NRI plugin alone cannot guarantee enforcement. Verify the running containerd
configuration requires the plugin and the final OCI adjustment contains its
createRuntime hook. Test missing-plugin denial in an isolated runtime.
Check a new signed container and an unapproved digest on each node. Confirm
the denied container failed at the hook, before application code ran.
Existing containers continue running and do not prove admission behavior.

If admission fails unexpectedly, inspect the agent service and boot logs.
Check that the persistent state mount, accepted policy and trust material are
available. Restore the last reviewed policy via GitOps while the operator is
available. If the cluster cannot start, use host access to restore the
known-good agent and matching policy seed, then verify registration and
repeat the start checks. Preserve the cache for diagnosis.
