# ADR-023 — Replace the dedicated edge with an OCI worker

Status: accepted

## Context

The public edge forwards traffic to a home node. When the streaming engine also runs at home, a local player receives video that has already crossed the residential uplink. Indexers must still see requests from the home connection. Splitting the engine from its parent would require replacing local socket handoff and session tracking.

## Decision

Join one Ampere A1 as an agent in the existing cluster. Keep the two servers and datastore at home. Move the public Envoy data plane and the intact streaming application to the agent. Keep NZB acquisition at home. Preserve the public address and remove the standalone edge once the agent serves the address.

Use two static WireGuard links initiated from home, with direct LAN traffic between servers. Keep Cilium VXLAN above this transport. Host networking must reach the API before the CNI starts. Use positive placement labels on an untainted worker. Replicate infrastructure controllers separately from application placement.

OpenTofu retains infrastructure ownership. The private inventory drives host configuration through platformctl and workload placement through GitOps. This replaces the standalone edge exception in [ADR-020](020-leap-hosts.md) and preserves [ADR-021](021-t4-datastore.md).

## Alternatives

- Split DNS avoids the detour for local clients but leaves remote playback dependent on home upload capacity.
- A separate remote engine introduces another authentication boundary and changes the upstream playback protocol.
- Cilium-managed WireGuard alone leaves the remote agent dependent on a network it needs the API to configure. The earlier IPv6 design relied on a separately reachable control plane.
- A mesh controller can manage changing peers. Two permanent links need only host configuration.

## Consequences

The cloud worker joins the cluster trust boundary and terminates public TLS. Its failure stops public ingress and streaming. Two operators improve controller availability but do not replicate the gateway. A WAN partition separates the gateway from home services. Explicit scheduling rules must cover third-party charts because the worker has no dedicated taint.

See the [worker specification](../specs/oci-worker.md) and [delivery epic](https://github.com/sphr2k/architecture/issues/91).
