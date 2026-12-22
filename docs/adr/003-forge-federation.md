# ADR-003 — Keep Forge authorization independent

Status: accepted

Forge exchanges verified workflow identity for short-lived, purpose-specific permissions. Grants default to deny and bind caller, workflow and target. Plan and apply receive separate permissions. Static credentials are never a fallback.

GitLab independently controls production releases, grants and broker deployment regardless of where the source lives. Neither a producer nor a deployment repository can grant itself production privileges. A Forge outage blocks privileged operations.

The same authority owns the [identity root](015-stack-state-and-identity.md#identity-root) that Forge logins depend on.
