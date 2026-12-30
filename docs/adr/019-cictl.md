# ADR-019 — Run delivery with cictl and share Go evidence verification

Status: accepted

## Context

The workflows in `sphr2k/ci` release Platform itself. Requiring a published Platform binary to start those workflows couples changes in the build tool to the product it builds. The decision logic is currently spread across workflows and scripts. Local tests need the same decisions as a hosted run. Hosts and CI also need the same interpretation of signed evidence, even though each decides independently what to trust.

## Decision

[CI](https://github.com/sphr2k/ci) owns a Go module with a thin `cmd/cictl` entry point. Go packages implement selection, versioning, qualification, publication, recovery, Forge integration and deployment decisions. They serve the CLI and the workflows. [Tooling rules](../../agents/shared/tooling.md) apply to the code and its tests. The [delivery pattern](../specs/delivery-pattern.md) defines the caller contract.

- Build or obtain `cictl` from the exact trusted CI revision running the job (`job.workflow_sha`). A clean bootstrap requires neither an earlier cictl release nor a published platformctl. Isolate the toolchain and dependencies from the consumer checkout. A privileged job cannot depend on an executable supplied by an untrusted build.
- GitHub Actions owns events, runners, job boundaries, permissions, approvals and signing identities. The [protected main rule](017-trust-protected-main.md) still applies. Pin third-party integrations and preserve the actual workflow revision in signed records.
- [Platform](https://github.com/sphr2k/platform) retains `platformctl` for operating hosts, clusters and apps. A deployment can still invoke the pinned operator tool for those operations. Neither CLI embeds the other. The environment repository owns desired state and rollout.
- The separate Go module `github.com/sphr2k/ci/evidence` owns registry access and verification through Go libraries. Tag it as `evidence/vX.Y.Z`. `cictl` uses the module of its own commit. Platform pins a tagged version. The module depends on neither CLI nor host or cluster state. Its callers supply trust inputs, receive verified claims and enforce their own acceptance rules. Keep the [evidence contract](../ci/evidence.md), independent final verification and [Kairos approvals](011-kairos-updates.md) intact.
- A local plan is reproducible with a repository, event and recorded inputs. Tests inject fake clients. A plan confers no authority. The hosted workflow rechecks source and release state before publication. [Forge](003-forge-federation.md) retains independent authorization.

This amends the single-binary scope of [ADR-008](008-platformctl.md) and extends the shared package in [ADR-016](016-host-agent-and-shared-evidence.md) to CI. [ADR-018](018-platformctl-objects.md) continues to define the operator interface. There is no `platformctl ci` command.

## Alternatives

Putting CI in `platformctl` would keep one command name and couple its dependencies and bootstrap to Platform releases. Keeping separate verifiers would allow different interpretations of the same evidence. Rolling out one producer at a time would require maintaining two execution paths and coordinating their writes to the same release state.

## Consequences

The module acquires a versioned API and needs compatibility tests in both repositories. Changes to verification can affect both hosts and publication. Measure the cost of obtaining cictl on clean and warm runners.

Prepare the module, callers and tests independently. Switch the supported workflows together in one protected CI merge and retire the old implementations. Callers on `@main` change together, so check historical records, in-flight work and rollback compatibility first. Reverting a workflow cannot undo a publication or deployment.

[Implementation and rollout evidence](https://github.com/sphr2k/architecture/issues/68) are tracked separately from this decision.
