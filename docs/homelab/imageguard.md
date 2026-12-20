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

## Review a new release

Edit the singleton in the Homelab operator slice. Use a named template and
exact signer identity. For GitHub private Sigstore, check the pinned reusable
workflow, calling repository, source ref, signed timestamp and SLSA predicate.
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
