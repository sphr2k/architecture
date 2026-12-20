# Public Homelab ingress

Agreed target under [ADR-006](../adr/006-repository-boundaries.md) and [ADR-012](../adr/012-platform-yaml.md). This contract covers public ingress. Application migration is separate.

## Transport

Keep the existing OCI Micro VM outside Kubernetes. Homelab owns its OpenTofu stack under `infrastructure/00-oci-ingress`. Adopt the existing backend, state key, resource addresses, reserved IP and host identity. Require a no-change plan before independent changes. Keep one active state writer.

The worker behind NAT initiates a dedicated WireGuard tunnel to the public edge and sets PersistentKeepalive to 25 seconds. The edge learns the endpoint from authenticated packets. No inbound port forwarding at home is required.

Standalone Envoy accepts TCP 443 on the edge. It sends a PROXY v2 header followed by the unmodified TLS stream to the selected worker's WireGuard address on TCP 443. Remove legacy DNAT and SNAT. Keep UDP 443 closed and HTTP/3 disabled. The edge has no TLS key and never trusts incoming PROXY headers.

Cilium handles the Service external IP on the tunnel interface with local endpoints. Require PROXY protocol at Envoy Gateway and restrict the listener to the authenticated edge peer. Treat the reported client address as authoritative only on this path. Ignore client-supplied forwarding headers for identity.

## Gateway and access

Reuse the former Kubernetes Homelab gateway, policies and Argo CD routing as a unit. Preserve Envoy OIDC, callbacks, trusted header handling, the second login through Dex, group mappings and authorization. Keep DNS ownership scoped. Read the base domain and deployment values from inventory.

Use one shared DNS-01 wildcard certificate at the gateway. Keep individual service names out of public certificates, including SANs and automatically generated per-route certificates. Require single-label service names under the wildcard. Verify renewal and the certificate actually served.

## Acceptance

Test the reserved IP with the intended SNI before changing DNS. Verify wildcard TLS, real client IP, unknown-host denial and the OIDC redirect. Transfer only the intended DNS records and confirm the public address. Check both authentication stages, group enforcement and rejection of forged identity headers. Keep the edge during worker rollback.
