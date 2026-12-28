# Public Homelab ingress

> [ADR-023](../adr/023-oci-worker.md) and the [OCI worker specification](oci-worker.md) supersede the standalone edge design below. Retain the legacy details for migration and rollback.

Agreed target under [ADR-006](../adr/006-repository-boundaries.md) and [ADR-012](../adr/012-platform-yaml.md). This contract covers public ingress. Application migration is separate.

## Edge

The dedicated edge runs openSUSE Leap Immutable outside the cluster. OpenTofu owns the VM, networking and the reserved address. The [installation image](../homelab/bootstrap.md#replace-the-edge) contains no k3s, cluster credentials or private keys.

`platformctl` manages it like a [node](homelab-nodes.md) without k3s and platform-agent. Its name is `edge`. The WireGuard connection, forwarding rules and settings are managed files. SSH port, pinned SSH host key, tunnel peers and secret references come from the private inventory.

`transactional-update` installs updates at `updates.maintenanceWindow.edge` and restarts the host right away, because Kured needs a cluster. After the restart, `health-checker` checks the default gateway, the tunnel interface and the forwarding rules. It does not check the peer or public TLS, so an outage of the cluster cannot roll the edge back.

## Transport

Keep the edge outside Kubernetes. Its VM at Oracle has 1 GB of memory, too little for a node, and a public machine should not hold cluster credentials. Homelab owns the OpenTofu stack under `infrastructure/00-oci-ingress`. Keep one active state writer.

The worker behind NAT initiates a dedicated WireGuard tunnel to the public edge and sets PersistentKeepalive to 25 seconds. The edge learns the endpoint from authenticated packets. No inbound port forwarding at home is required.

The edge forwards TCP and UDP 443 using IPv4 DNAT without SNAT. Accept only traffic to local public listeners, reject private and spoofed internal sources and allow replies for tracked flows. The edge holds no TLS keys. Envoy Gateway terminates TLS and QUIC in the cluster and uses the direct peer address. Ignore client-supplied forwarding headers for identity.

Cilium uses BPF host routing and IPv4 masquerading with local Service endpoints. Reverse NAT restores the tunnel Service address before route selection. Route packets from that address through a dedicated WireGuard table. Allow public client addresses on the authenticated worker peer without installing a default route in the main table. This trusts the edge to filter forwarded sources. Keep private networks out of the gateway listener policy. Recheck TCP and UDP return routing before changing the Cilium datapath.

## Gateway and access

Reuse the former Kubernetes Homelab gateway, policies and Argo CD routing as a unit. Preserve Envoy OIDC, callbacks, trusted header handling, the second login through Dex, group mappings and authorization. Keep DNS ownership scoped. Read the base domain and deployment values from inventory.

Use one shared DNS-01 wildcard certificate at the gateway. Keep individual service names out of public certificates, including SANs and automatically generated per-route certificates. Require single-label service names under the wildcard. Verify renewal and the certificate actually served.

## Acceptance

Test the reserved IP with the intended SNI before changing DNS. Verify HTTP/2 and HTTP/3, wildcard TLS, real client IP, unknown-host denial and the OIDC redirect. Transfer only the intended DNS records and confirm the public address. Check both authentication stages, group enforcement and rejection of forged identity headers. Keep the edge during worker rollback.
