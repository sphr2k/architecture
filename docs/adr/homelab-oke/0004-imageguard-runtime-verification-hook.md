> Quelle: [`homelab-oke/docs/adr/0004-imageguard-runtime-verification-hook.md`](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/docs/adr/0004-imageguard-runtime-verification-hook.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-0004 — Complete ImageGuard verification in the OCI create phase

- **Status:** Accepted for implementation (2026-11-09); rollout evidence is
  tracked in [Issue #546](https://github.com/sphr2k/homelab/issues/546).
- **Decision owner:** ImageGuard host runtime
- **Implementation contract:** HPC `docs/imageguard-verification-cache.md`

## Context

ImageGuard previously used a final NRI validator to initiate background
verification and rejected a cold-cache start with `VerificationPending`.
NRI's rejection protocol has no pending/retry classification. Kubelet can retry
creation, but consumers such as Tekton may terminate the workload first.
Healthy image verification must not depend on every consumer interpreting a
container-creation error as a normal intermediate state.

Waiting for registry and cryptographic operations inside NRI is unsuitable:
its short RPC deadline and lifecycle serialization would couple unrelated
container operations to a slow registry.

## Decision

ImageGuard's NRI adjustment installs an OCI `createRuntime` hook. Its required
final validator checks the exact hook executable, arguments and timeout;
missing or modified hooks reject creation. The executable is the protected,
immutable host agent binary. Arguments bind verification to CRI-O's resolved
repository/config/platform identity; mutable tags are not resolved again.

The OCI runtime executes the hook in host context before the container process
can run. Through a root-only Unix RPC, the hook requests a completed decision
from the existing host verifier. A cold cache waits outside NRI's locks.
Cancellation and a bounded deadline fail closed; policy/trust activation wakes
waiters and fences old in-flight completions. The configuration writer gains
neither access to this RPC nor authority to submit a verification result.

## Consequences and alternatives

Cold verification becomes part of the supported OCI create lifecycle instead
of an intentional first-start error. Warm and locally cached images use the
same gate. Missing/disconnected NRI still blocks through the existing required
plugin configuration; an unavailable agent or failed hook blocks execution.
The hook adds a host process and local RPC to container creation.

This changes where the runtime enforces the verdict, not the accepted proof,
publisher identity, policy authority or cache compatibility. Existing running
containers are not reverified or restarted by the change. Policy changes after
creation are not an immediate revocation mechanism for an existing container.

A Tekton-specific fork would leave the underlying integration assumption in
other consumers. Cache prewarming cannot guarantee correctness after cache
loss or policy changes. Increasing NRI timeouts introduces node-wide delays;
allowing pending images without a mandatory pre-execution gate is rejected.
