> Quelle: [`homelab-oke/docs/adr/0002-host-transport-survives-api-loss.md`](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/docs/adr/0002-host-transport-survives-api-loss.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-0002 — Host transport retains last accepted state through API loss

- **Status:** Accepted (existing Fabrik V3 behavior, documented 2026-11-02)
- **Decision owner:** Fabrik host runtime
- **Evidence:** [Fabrik V3 operating contract](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/docs/operations/fabrik-v3.md),
  [Fabrik deployment](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/kluctl/platform/10-fabrik/deployment.yaml),
  [related open trust issue](https://github.com/sphr2k/homelab/issues/401)

## Context

The cluster spans OKE, external cloud workers and a persistent local host.
Host transport/management access must not depend on the health or lifetime
of the Pod/controller that sends plans. Conversely, immediate centralized
revocation cannot be guaranteed while a worker is disconnected from
Kubernetes.

## Decision

Fabrik keeps a privileged systemd-managed **host dataplane** independent
of its unprivileged Kubernetes **control Pod**. The Pod observes
membership/Lease authority and publishes plans over authenticated Unix
RPC; the host owns identity, TUN, route reconciliation and protected
COSI state. During control-plane or API outages, the host continues
using its **last accepted** valid plan rather than deleting routes or
expiring the dataplane merely because its observer disappeared.

Status and observation APIs are **evidence**, not a separate routing
authority. Host-service crash/restart is not equivalent to a no-impact
control-Pod restart.

## Consequences and trade-offs

- Local availability survives ordinary Kubernetes API/controller failure.
  A disconnected node may remain able to use stale authorized peer
  information until independent isolation/recovery; this favors
  availability over instantaneous revocation.
- Identity and writer fencing, emergency isolation and controlled host
  recovery are distinct operational/security concerns. Do not claim the
  outstanding scenarios in the related GitHub Issues were tested because
  this ADR was written.
- New transport features must preserve explicit authorizations and
  last-valid-state ownership. Avoid duplicating actual kernel routes,
  addresses, unit configurations or binary digests in prose.

## Alternatives not selected

Clearing host routes whenever a controller Pod disappears would couple
data-plane continuity to control-plane availability. Introducing a
second independent cluster-side writer would weaken ownership/fencing.
