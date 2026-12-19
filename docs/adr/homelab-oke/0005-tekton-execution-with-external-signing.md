> Quelle: [`homelab-oke/docs/adr/0005-tekton-execution-with-external-signing.md`](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/docs/adr/0005-tekton-execution-with-external-signing.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-0005 — Execute CI in Tekton and retain external Buildkite signing

- **Status:** Accepted for implementation; deployed cutover acceptance belongs to
  [Issue #544](https://github.com/sphr2k/homelab/issues/544).
- **Decision owner:** Shared CI and platform desired state

## Context

The accepted Konflux spike proved the integrations but added Build, Integration
and Release service concepts around an existing working release model. The goal
is to replace Buildkite orchestration and its execution limit while retaining
homelab-ci selection, canonical builds, version ordering and Git publication
markers. Replacing those contracts would expand the migration unnecessarily.

## Decision

Tekton executes the existing homelab-ci plans. Pipelines as Code receives GitHub
App webhooks, starts reviewed pipeline definitions and reports GitHub Checks.
GitHub remains the repository and GHCR host; ordinary CI does not run through
Buildkite. All active consumers, including Group Buy Next, migrate before the
ordinary Buildkite triggers are retired.

Buildkite remains an API-triggered Public Fulcio/Rekor signing service. It
checks finished producer and mandatory-test Chains evidence, authenticated
requests from the trusted final publisher, deployment-owned source/image policy
and publication serialization. The caller verifies signatures and discoverable
OCI evidence before its existing stable promotions and successful Git markers.
The final packager remains trusted to assert candidate content; the signer does
not independently re-execute packaging. Provenance identifies Tekton execution,
not Buildkite compilation.

Immutable OCI execution outputs and signing request/response artifacts transport
work between jobs. They do not establish a new release-record authority. A
TaskRun-owned immutable ConfigMap authenticates a signing request and expires
with that TaskRun; it is not a durable approval ledger. Existing Git markers and
release ordering remain authoritative.

Extract the shared admission, cost forecast and Spot lifecycle into an
independent capacity component. It must not require the Buildkite controller
process or API. Preserve one fenced NodeClaim owner and existing cache ownership
through the handoff; running two competing capacity controllers is not an
acceptable migration mechanism.

## Consequences

We own a bounded execution adapter, external signing integration and GitHub App
configuration. Workload creation is trusted namespace authority, so privileged
pipeline definitions come from reviewed default-branch source. The separate
publisher identity and protected publication Lease constrain ordinary workers;
they do not turn the namespace into an untrusted-tenant sandbox.

Legacy and native publication locks are separate. Cutover must stop the old
publication trigger before enabling the corresponding native publisher. The
working old path remains available until its replacement is verified.

The accepted Konflux installation remains until the comparative decision and
its separate disposition. Broader readiness work is consulted selectively;
#533 is neither a required migration checklist nor an additional acceptance
gate. This decision adds no new general release controller or release index.
