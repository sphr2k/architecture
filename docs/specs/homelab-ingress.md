# Public Homelab ingress

Agreed target under [ADR-006](../adr/006-repository-boundaries.md) and [ADR-012](../adr/012-platform-yaml.md). This contract covers public ingress. Application migration is separate.

## Kairos edge profile

The dedicated edge runs Kairos Core amd64 outside the cluster. OpenTofu owns the VM, networking, reserved address and public launch configuration. Platform builds a separate edge OCI image and boot disk with nftables and WireGuard support. Keep the image free of k3s, cluster credentials, private keys and environment-specific configuration.

Use the shared [host reconciliation](homelab-nodes.md) in platformctl. Read the edge name, model, image digest, SSH trust, tunnel peers, secret references and maintenance window from the private inventory. Inherit SSH defaults with an edge port override. Validate the OCI instance and reserved address before connecting through Rig. Apply common OEM stages followed by edge networking and nftables configuration. Validate new configuration before activation. A second apply must leave the tunnel and forwarding service running without a restart.

The edge follows the configured Kairos minor with its own signed approval, platform revision and local timer. Verify the edge profile and architecture independently of the [cluster release pair](homelab-updates.md). Never wait for the Kubernetes API, cordon a node or request a cluster reboot lease. Check the booted digest, SSH, WireGuard and the forwarding service locally. Probe public TLS separately so a cluster outage cannot trigger an edge rollback.

Adopt the running VM in place. Keep the existing updater until platformctl verifies the installed baseline and replacement approval path. Transfer timer ownership once, with no overlapping reboot authorities. Retire the legacy installer and release dependencies after the new path works.

## Transport

Keep the existing OCI Micro VM outside Kubernetes. Homelab owns its OpenTofu stack under `infrastructure/00-oci-ingress`. Adopt the existing backend, state key, resource addresses, reserved IP and host identity. Require a no-change plan before independent changes. Keep one active state writer.

The worker behind NAT initiates a dedicated WireGuard tunnel to the public edge and sets PersistentKeepalive to 25 seconds. The edge learns the endpoint from authenticated packets. No inbound port forwarding at home is required.

The edge forwards TCP and UDP 443 using IPv4 DNAT without SNAT. Accept only traffic to local public listeners, reject private and spoofed internal sources and allow replies for tracked flows. The edge holds no TLS keys. Envoy Gateway terminates TLS and QUIC in the cluster and uses the direct peer address. Ignore client-supplied forwarding headers for identity.

Cilium uses BPF host routing and IPv4 masquerading with local Service endpoints. Reverse NAT restores the tunnel Service address before route selection. Route packets from that address through a dedicated WireGuard table. Allow public client addresses on the authenticated worker peer without installing a default route in the main table. This trusts the edge to filter forwarded sources. Keep private networks out of the gateway listener policy. Recheck TCP and UDP return routing before changing the Cilium datapath.

## Gateway and access

Reuse the former Kubernetes Homelab gateway, policies and Argo CD routing as a unit. Preserve Envoy OIDC, callbacks, trusted header handling, the second login through Dex, group mappings and authorization. Keep DNS ownership scoped. Read the base domain and deployment values from inventory.

Use one shared DNS-01 wildcard certificate at the gateway. Keep individual service names out of public certificates, including SANs and automatically generated per-route certificates. Require single-label service names under the wildcard. Verify renewal and the certificate actually served.

## Acceptance

Test the reserved IP with the intended SNI before changing DNS. Verify HTTP/2 and HTTP/3, wildcard TLS, real client IP, unknown-host denial and the OIDC redirect. Transfer only the intended DNS records and confirm the public address. Check both authentication stages, group enforcement and rejection of forged identity headers. Keep the edge during worker rollback.
