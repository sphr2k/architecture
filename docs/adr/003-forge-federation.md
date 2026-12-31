# ADR-003 — Keep Forge authorization independent

Status: accepted

Forge exchanges verified workflow identity for short-lived, purpose-specific permissions. Grants default to deny and bind caller, workflow and target. Plan and apply receive separate permissions. Static credentials are never a fallback.

GitLab independently controls production releases, grants and broker deployment regardless of where the source lives. Neither a producer nor a deployment repository can grant itself production privileges. A Forge outage blocks privileged operations.

Forge runs as one instance of one binary, without a central core that signs internal identities for separate provider services. Every request already carries a signed identity that Forge verifies itself. Instances per provider were considered and rejected: they contain a fault in a single provider, but not a compromised shared workflow, personal login or dependency, which all instances would trust alike. Narrow grants limit those. Reconsider a separate instance if other people use Forge, or if a rollout of Forge interrupts the credentials of a running workload.

[ADR-017](017-trust-protected-main.md) defines how Forge recognizes shared workflows: by a protected `main` instead of a commit. This makes the `main` of `sphr2k/ci` part of the authorization.

[ADR-015](015-stack-state-and-identity.md#logins-and-issuers) lists which login serves which purpose.
