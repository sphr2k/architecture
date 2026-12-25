# ADR-008 — One modular Go CLI for Homelab, Cloud and CI

Status: accepted

## Context

Operators and workflows must identify artifacts and verify their provenance consistently. Separate CLIs could ship independently but would require multiple invocation contracts. Logic embedded across workflow steps is difficult to reproduce locally.

## Decision

[Platform](https://github.com/sphr2k/platform) ships one Go CLI, `platformctl`. Domain packages are testable independently of the CLI and GitHub Actions. Required `homelabctl` behavior moves into this binary. Cloud and CI will follow Homelab as separate domains in the same CLI.

Each domain defines its own resources. For declarative resources, `plan` previews effects and `apply` converges the state within the resource's authority. Boot configuration is part of managing a Homelab node. It needs no general host domain.

[Environment repositories](006-repository-boundaries.md) own desired state and rollout. A Homelab operator can render, inspect and publish directly to the GitOps target locally. After cluster bootstrap, Argo CD alone synchronizes managed resources. This enables fast iteration without CI and prevents competing writers.

## Consequences

One binary couples releases and dependencies. Consumers pin versions independently. Other domains must work without a Kubernetes cluster or Homelab inventory.

Identical inputs use the same rules locally and in workflows. GitHub Actions controls events, jobs, permissions and approvals. Keep platformctl domain logic in Go packages. Reuse relevant functions and tests from homelab-ci selectively. Follow the [tooling language rules](../../agents/shared/tooling.md) for Go integrations and automation outside the CLI.

Shared code grants no common authority. The producer qualifies a [release record](002-release-contract.md). The [consumer](004-central-cd.md) enforces its own policy. [Plan approval](005-plain-tofu-delivery.md) remains binding. [Forge](003-forge-federation.md) remains a separate service.

[ADR-016](016-host-agent-and-shared-evidence.md) moves host execution to platform-agent and adds a separate OpenTofu provider.

[ADR-018](018-platformctl-objects.md) replaces the domains with three kinds of object and five common verbs. The rest of this decision remains in force.

See the [target specification](../specs/platformctl.md).
