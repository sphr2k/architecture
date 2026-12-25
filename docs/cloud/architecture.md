# Cloud deployment boundaries

The private cloud repository, formerly infra, owns OpenTofu stacks, deployment pins, provider writes and recovery. Each stack has independent state and lifecycle. A stack can consume a verified application release or manage infrastructure alone. [ADR-015](../adr/015-stack-state-and-identity.md) defines where state, shared resources and identity belong. See the [glossary](../../GLOSSARY.md).

## From producer to stack

Application repositories produce deterministic outputs. CI supplies reusable actions, tools, qualification, channel promotion and a narrow deployment notification. Producers publish immutable components, attestations and release records to GHCR. A channel can advance for discovery but deployment always pins a digest. The cloud consumer owns registry transfer and never rebuilds an application.

Renovate opens a PR when a stack pins an older release. The PR presents a read-only plan. Merge applies that exact saved plan. The PR merges on its own if the plan only replaces release markers. A changed component set fails the plan until the stack declares it. OpenTofu owns resource changes. Roll back by reverting the pin. Disable the update of that release in `renovate.json` in the same PR, until a fixed one exists, or Renovate brings it back.

## Trust and recovery

[Forge](../adr/003-forge-federation.md) checks GitHub OIDC identity, repository and workflow binding, event, ref and execution environment. Its independent GitLab policy controls plan and apply permissions. Confirm actual bindings there before any identity migration. A compatibility check in a caller cannot grant access. Administrators of `main` here and in `sphr2k/ci` are trusted to control workflow changes ([ADR-017](../adr/017-trust-protected-main.md)).

A repository can write its own packages with its job token. A consumer can read packages explicitly shared with its Actions workflows. Privileged cross-repository operations and provider access use short-lived Forge grants. On failure, stop and investigate the failing boundary without a static-token fallback.

Qualification verifies components before signing the record. Promotion and the consumer verify the record under their own policy, including main ancestry. Fetch verifies manifest and layer digests. Check the serving revision after rollout. A passing plan alone cannot confirm live state.

See [shared decisions](../adr/README.md), [delivery modules](delivery/README.md) and [stack operations](stacks/mcp-gateway/README.md).
