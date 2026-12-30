# Public Homelab ingress

Agreed target under [ADR-006](../adr/006-repository-boundaries.md) and [ADR-012](../adr/012-platform-yaml.md). This contract covers public ingress. Application migration is separate.

## Transport

The [worker at Oracle](oci-worker.md) serves the public address. Homelab owns its OpenTofu stack under `stacks/oci`. Only the deploy workflow writes the state.

Oracle maps the reserved address to the private address of the worker, which is the external IP of the gateway Service. Envoy Gateway terminates TLS and QUIC there and uses the direct peer address. Ignore client-supplied forwarding headers for identity. The security list of Oracle admits TCP and UDP 443 and WireGuard from the internet, nothing else. [SSH](oci-worker.md#transport-and-bootstrap) stays private.

## Gateway and access

Reuse the former Kubernetes Homelab gateway, policies and Argo CD routing as a unit. Preserve Envoy OIDC, callbacks, trusted header handling, the second login through Dex, group mappings and authorization. Keep DNS ownership scoped. Read the base domain and deployment values from inventory.

Use one shared DNS-01 wildcard certificate at the gateway. Keep individual service names out of public certificates, including SANs and automatically generated per-route certificates. Require single-label service names under the wildcard. Verify renewal and the certificate actually served.

## Acceptance

Test the reserved IP with the intended SNI before changing DNS. Verify HTTP/2 and HTTP/3, wildcard TLS, real client IP, unknown-host denial and the OIDC redirect. Transfer only the intended DNS records and confirm the public address. Check both authentication stages, group enforcement and rejection of forged identity headers. The [OCI worker specification](oci-worker.md) covers the machine and the transport.
