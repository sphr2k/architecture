> Quelle: [`homelab-oke/docs/adr/0003-platform-coredns-daemonset.md`](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/docs/adr/0003-platform-coredns-daemonset.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-0003 — Platform owns cluster DNS as a DaemonSet

- **Status:** Accepted
- **Decision owner:** Homelab platform
- **Acceptance:** [Homelab #512](https://github.com/sphr2k/homelab/issues/512)

## Context

The OKE CoreDNS workload repeatedly failed to bind a low DNS port on one worker
when running non-root without an effective NET_BIND_SERVICE capability. A
pod-local sysctl fixes the reproduced failure, but a high listener port avoids
both the capability and the sysctl. The operator chose one DNS instance per
eligible node rather than retaining provider-controlled replica autoscaling.

## Decision

A platform-owned DaemonSet provides full cluster DNS in the Pod network from an
early Wave 10 slice. Its complete security context is independent of later
admission webhooks. The platform owns the upstream chart/image lifecycle, RBAC,
Corefile and the existing DNS Service. Native admission blocks provider DNS
Deployments and their replacement Pods rather than converting object kinds.

The stable DNS Service IP remains the client contract. Named Service targets
allow old and new listener ports to coexist during a staged migration; the old
Corefile remains untouched. The workload can use Kubernetes API service IPs and
node upstream resolvers without depending on its own DNS Service to bootstrap.

## Consequences

DNS replica count follows eligible node membership. Scaling DNS independently
of nodes would require revisiting this choice. Cluster DNS traffic uses
the Service with a same-node preference and remote-node fallback through Cilium
service topology. This retains the Service dataplane and does not provide the
separate NodeLocal DNSCache architecture. Every instance maintains its own Kubernetes watches.

The platform now owns testing and updating CoreDNS rather than relying on OKE
image updates. Admission is prospective: the old DNS/autoscaler controllers must
be stopped explicitly only after the new DNS path is verified. Independent
Argo Applications in the same wave have no strict readiness ordering; cold-start
and recovery checks remain explicit operational gates.

See [rollout and recovery](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/docs/operations/oke-coredns.md) for the ownership and
migration invariants. Source merge is not evidence of a completed DNS rollout.
