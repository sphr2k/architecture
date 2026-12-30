# ADR-024 — Provision T3OS on stock Ubuntu with cloud-init

Status: accepted

## Context

The coding agents need persistent workspaces and separate graphical sessions on an Ampere A1. The [upstream installer](https://github.com/pingdotgg/t3os/tree/main/stick) prepares an amd64 PC. Its disk layout, kernel selection and network setup assume ownership of the machine. Oracle Cloud Infrastructure (OCI) already supplies those parts of the guest.

## Decision

Start a dedicated VM from an unmodified Ubuntu Server 26.04 LTS ARM64 cloud image for OCI. On first boot, cloud-init installs the T3OS user environment from the upstream Git revision recorded by the `pingdotgg/t3os` submodule in cloud. The submodule gitlink is the sole version pin. Keep ARM64 patches beside the OpenTofu stack and apply them in a temporary working copy.

Keep the provider kernel, disk layout, cloud-init and network configuration. The stack owns its own state under [ADR-015](015-stack-state-and-identity.md). The host stays outside the cluster and independent of the [OCI worker](023-oci-worker.md).

## Alternatives

An ARM64 installer fork would also require maintaining boot media and hardware setup that the VM never uses. A prebuilt T3OS image would shorten first boot at the cost of a separate image pipeline. Installing T3 Code alone would omit the per-session desktops and desktop MCP integration.

## Consequences

First boot depends on upstream availability and ARM64 package support. The stack must detect incompatible upstream changes, support retries and verify a working desktop before declaring success. A separate display prevents input collisions, but agents sharing the host still share its trust boundary.

See the [provisioning specification](../specs/t3os-cloud-init.md).
