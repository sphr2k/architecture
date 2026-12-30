# ADR-024 — Provision T3OS on stock Ubuntu with cloud-init

Status: accepted

## Context

The coding agents need persistent workspaces and separate graphical sessions on an Ampere A1. The [upstream installer](https://github.com/pingdotgg/t3os/tree/main/stick) prepares an amd64 PC. Its disk layout, kernel selection and network setup assume ownership of the machine. Oracle Cloud Infrastructure (OCI) already supplies those parts of the guest.

## Decision

Start a dedicated VM from an unmodified Ubuntu Server 26.04 LTS ARM64 cloud image for OCI. The product repository `t3os-remix` builds what the host installs. Its `pingdotgg/t3os` submodule records the sole upstream revision, and its Python project uses `uv` and `ast-grep-py` to compose a bootstrap archive from an explicit selection of upstream files, pinned ast-grep rules for ARM64 changes and a thin overlay for additional files. The reviewed plan pins the resulting archive by digest. On first boot, cloud-init verifies and installs that archive.

The remix builder owns upstream compatibility, structural transformations, product tests and deterministic packaging. Local development and CI invoke the same locked build. Go tooling retains qualification and publication under [ADR-019](019-cictl.md). A merge that changes the archive releases it. OpenTofu in cloud owns deployment and only pins the release, so cloud builds nothing and plans the stack only for a new pin. The guest needs no build environment.

Keep the provider kernel, disk layout, cloud-init and network configuration. The stack owns its own state under [ADR-015](015-stack-state-and-identity.md). The host stays outside the cluster and independent of the [OCI worker](023-oci-worker.md).

## Alternatives

An ARM64 installer fork would also require maintaining boot media and hardware setup that the VM never uses. A prebuilt T3OS image would shorten first boot at the cost of a separate image pipeline. Installing T3 Code alone would omit the per-session desktops and desktop MCP integration.

Building the remix inside cloud was tried first. Every change of a rule planned the stack, every pull request in cloud built the archive, and a release had to be started by hand.

Line patches depend on surrounding text. Structural rules can tolerate formatting changes and reject ambiguous matches before rollout.

## Consequences

CI depends on upstream availability. First boot depends on archive delivery and ARM64 package availability. The stack must detect incompatible upstream changes, support retries and verify a working desktop before declaring success. A separate display prevents input collisions, but agents sharing the host still share its trust boundary.

See the [provisioning specification](../specs/t3os-cloud-init.md) and the [operations guide](../cloud/stacks/t3os/README.md).
