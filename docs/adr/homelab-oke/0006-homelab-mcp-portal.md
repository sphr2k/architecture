> Quelle: [`homelab-oke/docs/adr/0006-homelab-mcp-portal.md`](https://github.com/sphr2k/homelab-oke/blob/7397ffe793f244459d4f06464a90ff4ac641bf6a/docs/adr/0006-homelab-mcp-portal.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-0006: Dedicated Homelab MCP portal and private shared tunnel

Status: Accepted design; deployment and client cutover tracked in [#623](https://github.com/sphr2k/homelab/issues/623).

## Context

OpenAI-specific tunnels bind remote Homelab MCP access to one consumer. A
separate consumer portal already serves personal integrations; its tools,
credentials and deployment lifecycle must remain independent of cluster and
shell access. Local Codex retains the direct Kubernetes-issued Radar route.

## Decision

Use a dedicated Cloudflare MCP Portal with Cloudflare Access, private upstream
routing through Cloudflare Gateway, and one dedicated Cloudflare Tunnel. A
shared in-cluster connector reaches explicitly named MCP Services. Do not
publish the backends publicly or advertise the entire cluster CIDR.

Argo CD owns the cluster sources. Crossplane owns the new external resources. Wildbitca manages tunnel, DNS,
private routes and Access applications; provider-http manages MCP registrations
and the portal. Each external object has one writer.
The providers have no reference fields
for several generated IDs, so a small Crossplane Composition wires observed
tunnel and upstream identifiers into dependent resources. It
is not a new discovery controller or generic Worker deployment system.
Existing consumer resources have no competing writer. New managed external
resources omit Delete from management policies: removing Kubernetes objects
must not silently delete external access infrastructure. Retirement is an
explicit operation after verifying ownership and client cutover.

For the initial release, Portal Access and CiliumNetworkPolicy are the access
boundary for backends without native authentication. The connector is a trusted
shared principal. CNP permits its ServiceAccount only to the declared ports;
it does not isolate containers in a Pod or supply application authentication.
Existing browser/JWT ingress is retained and remains independently authenticated.
No extra Envoy auth sidecars or backend browser-OIDC flows are introduced.

Radar receives a fixed portal identity through configured upstream headers;
this is not individual user impersonation. Giant Swarm retains native bearer
authentication and its existing Kubernetes permissions. Local Shell retains
noauth behind private routing and CNP. Backend identity and Kubernetes RBAC
are distinct from the user's Cloudflare Access grant. Do not treat clientInfo
or User-Agent as an authenticated identity. A compromised shared connector can
reach its allowed backends; this trust is explicitly accepted initially.

## Failure and recovery

Loss of Crossplane stops external configuration reconciliation; it does not
remove existing Cloudflare resources. Loss of the connector interrupts all
portal backends, while the direct Radar JWT path remains independent of this
tunnel. Sensitive provider and upstream credentials use Secrets and the
existing secret supply chain. The tunnel's stable secret must be preserved
through recreation; replacing it requires a deliberate credential migration.

Build the new path alongside the OpenAI tunnels. Verify native MCP traffic,
negative access cases and client authorization before removing old connectors.
Replacing a ChatGPT connector creates a new app identity: disable that identity
in local Codex as part of cutover to avoid duplicate remote access. Client-side
OAuth completion is an external gate if it cannot be completed by the operator.

The initial CNP decision can be superseded by separate backend authentication
when a concrete requirement justifies the additional lifecycle and components.

## Provider bootstrap compatibility

Wildbitca v1.0.4 / Upjet v2.5.1 refreshes Terraform state before Create, while
Cloudflare's Terraform provider rejects empty computed IDs at read time. Each
new Wildbitca-managed external resource receives a deterministic provisional external name from
the composite UID and resource key. A valid-format missing ID produces 404,
which the Terraform provider removes from state before normal Create. After
creation, the Composition preserves the observed real external name; it never
replaces it with the provisional value. This is bootstrap compatibility, not
CLI provisioning or an externally prescribed final Cloudflare resource ID.

Connector network policy and its security profile are prerequisites of the
composite workload. A degraded or not-yet-ready portal must not prevent Argo
from applying the network configuration required for its own recovery.

## HTTP provider compatibility boundary

The pinned Wildbitca release does not pass the required caller-defined MCP IDs
to Terraform. An [upstream draft fix](https://github.com/wildbitca/provider-upjet-cloudflare/pull/37)
is independent of this deployment. Continuous provider-http Request resources
use explicit stable MCP IDs and Cloudflare CRUD endpoints until a released
provider can replace them. Do not deploy a custom provider fork. Drift checks
compare managed fields in the Cloudflare response and normalize portal server
membership; write-only upstream credentials are sent on create/update but are
not readable for comparison. Secret-only changes require a deliberate upstream
credential update; do not claim automatic detection of write-only credential drift.
Request payloads and headers contain Secret placeholders, not resolved credentials.

Portal clients authenticate through user OAuth and the existing reusable Access
policy “Jan”, referenced by the portal and each upstream Access application.
The Composition does not own or modify that shared policy. No inline legacy
policies, Service Auth grants or portal bot token are part of the desired state.
This supersedes the initial machine-token path: compatible bot clients use
OAuth as users. Backend credentials remain shared and independent of this
outer user authentication; `on_behalf: false` does not disable portal Access.
The previously provisioned bot token must be retired after its reconciler and
all policy references are removed; no orphaned token may retain portal access.

Local Shell keeps native noauth and its actual external UI origin as public base
URL. Cloudflare's upstream fetch does not preserve the custom Host override,
so the registration uses that allowed hostname over the private tunnel instead.
Private tunnel DNS bypasses the connector's OS hosts file and forwards DNS
packets to a resolver. A small CoreDNS process in the connector Pod therefore
rewrites only the declared private origin hostname to its Kubernetes Service
name, then forwards queries to cluster DNS. cloudflared uses this loopback
resolver for private DNS. Kubernetes resolves the Service IP dynamically;
A/AAAA answers stay consistent without IP pins or public DNS changes. This is
DNS translation, not an extra HTTP/auth gateway. Browser UI/download links
retain their external origin and DNS rebinding protection remains enabled.
The resolver reuses the platform's pinned CoreDNS binary and unprivileged
runtime preparation pattern; it adds no capabilities. The ordinary non-root
profile permits read-only image volumes, which carry container image content
without introducing host access or another root trust class. Volume-type
validation does not change effective Pod security hashes or restart consumers.

Do not late-initialize remote defaults into the remaining Wildbitca specs: the
Terraform schema accepts defaults which its own validation rejects for MCP
Access applications. Existing upstream Access objects are adopted under clean
managed resources using their observed external IDs; the former Kubernetes
owners orphan them. This removes invalid default fields while preserving Access
application IDs and policies, with no parallel external writers.

Cloudflare MCP server hostname and authentication type are create-time settings:
its update endpoint does not change them. Such a desired-state change requires
a controlled registration replacement under the same explicit ID; ordinary
field drift remains continuously reconciled. The already failing Local Shell
registration was replaced after its private-host configuration changed. This
operation touches the portal registration, not backend data or sessions.
