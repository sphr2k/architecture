# Public Homelab ingress

Agreed target under [ADR-006](../adr/006-repository-boundaries.md) and [ADR-012](../adr/012-platform-yaml.md). This contract covers public ingress. Application migration is separate.

## Transport

Keep the existing OCI Micro VM outside Kubernetes. Homelab owns its OpenTofu stack under `infrastructure/00-oci-ingress`. Adopt the existing backend, state key, resource addresses, reserved IP and host identity. Require a no-change plan before independent changes. Keep one active state writer.

Forward TCP and UDP port 443 through the existing nftables DNAT and SNAT rules and a dedicated native WireGuard tunnel to one inventory-selected worker. Keep the tunnel separate from cluster networking. The worker behind NAT initiates outbound WireGuard traffic to the public edge endpoint and sets `PersistentKeepalive = 25` seconds on its edge peer. The edge learns the worker endpoint from authenticated packets. No inbound port forwarding at home is required. Verify automatic reconnection after worker reboot or NAT mapping loss and public reachability after idle periods. Preserve the edge tunnel address as the effective source. Original client IP visibility is deferred. Never treat client-supplied forwarding headers as verified identity.

Replace only the former Incus port forwarding. Validate Cilium service handling of the worker tunnel address via Service externalIPs first. Check interface selection, return traffic and actual source address for both transports. Keep the public address, TLS termination at Envoy Gateway and HTTP/3 behavior unchanged. Reject unintended listener exposure on other interfaces. A failed trial requires review before selecting a different path.

## Gateway and access

Reuse the former Kubernetes Homelab gateway, policies and Argo CD routing as a unit. Preserve Envoy OIDC, callbacks, trusted header handling, the second login through Dex, group mappings and authorization. Keep DNS ownership scoped. Read the base domain and deployment values from inventory.

Use one shared DNS-01 wildcard certificate at the gateway. Keep individual service names out of public certificates, including SANs and automatically generated per-route certificates. Require single-label service names under the wildcard. Verify renewal and the certificate actually served.

## Acceptance

From outside the LAN, verify HTTPS over TCP and HTTP/3 over UDP independently, including after worker reboot. Confirm the expected peer source, default denial for unknown hosts, both authentication stages, authorized and denied group behavior, and rejection of forged identity headers. Verify DNS cleanup on a disposable route. Keep a tested rollback for the worker handoff and preserve the edge during rollback.
