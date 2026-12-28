# OCI worker and public ingress

Agreed target under [ADR-023](../adr/023-oci-worker.md). The [epic](https://github.com/sphr2k/architecture/issues/91) shows the rollout status. This contract takes precedence over dedicated-edge provisions in the [inventory](homelab-inventory.md), [host lifecycle](homelab-nodes.md) and [ingress](homelab-ingress.md) specifications.

## Resource ownership

OpenTofu provisions one VM.Standard.A1.Flex in Frankfurt with 2 OCPUs, 12 GiB RAM and a 50 GB boot volume. Reuse the current state, VCN, subnet, internet gateway, routing, security list, image bucket and reserved IPv4. Preserve their resource identities and protect the address during replacement. Keep host secrets out of images and state.

The private inventory distinguishes provider, architecture, k3s role, management address, VNIC address, cluster address and public endpoint. platformctl exports ARM64 Leap QCOW2 media for an OCI agent, applies host files and configures WireGuard before k3s. The agent follows cluster upgrades and coordinated reboots. It never joins the datastore or runs a server. Argo CD owns Kubernetes resources.

## Transport and bootstrap

| Path | Contract |
| --- | --- |
| Home server to home server | Direct LAN, unchanged local API VIP |
| Each home server to OCI | Independent outbound WireGuard peer, UDP 51820, persistent keepalive 25 seconds |
| OCI to each server | Select the peer by its unique tunnel and LAN node addresses, each a /32 |
| Public clients to OCI | Reserved IPv4 mapped to the private VNIC, TCP and UDP 443 |

Use a separate tunnel range during migration. The agent advertises its tunnel IPv4 as InternalIP. Home servers keep their LAN InternalIPs. Pin source selection. Neither peer owns the floating API VIP. Exclude default routes, PodCIDRs and ServiceCIDRs from AllowedIPs. No transit through the other home server. A single link failure removes that direct path.

A cold agent must select a reachable server over the tunnel even when the preferred server is unavailable. The certificate of the API covers the name or addresses it uses for that. Keep the LAN VIP local. Do not expose Kubernetes, kubelet or VXLAN publicly.

Retain IPv4, Kubernetes IPAM, VXLAN, kube-proxy replacement and BPF masquerading. Use host WireGuard only. Check device selection for the VNIC and tunnel, including internet egress and service replies. Start with WireGuard MTU 1420 and Cilium Helm `MTU: 1420` for an expected IPv4 VXLAN route MTU of 1370.

## Scheduling

Node labels below use the `platform.sphr2k.io/` prefix. The platform role governs placement independently of the k3s process role.

| Node | role | location | ingress | streaming | storage-lvm |
| --- | --- | --- | --- | --- | --- |
| Pi | control-plane | home | false | false | false |
| XPS | worker | home | false | false | true |
| OCI | worker | oci | true | true | false |

The OCI agent has **no dedicated taint**. Apply home constraints before registration. Ordinary workloads require worker and home. Preserve existing control-plane constraints. Render `placement: streaming` as a required streaming label. Ingress and storage select their respective capabilities. Audit Helm charts, Jobs, operators, raw manifests and DaemonSets separately. The pods of NeonOps take no selector of their own. An admission policy keeps the `databases` namespace at home. Restricted workloads stay Pending when their eligible nodes disappear.

Run one Cilium agent per node. Run two Cilium operator replicas and two replicas each of the cert-manager controller, webhook and cainjector. Spread each pair across distinct hosts with leader election where applicable. Keep the two home servers eligible for these control-plane services, including the Pi toleration. Keep one-shot checks as Jobs. Provide local DNS on OCI.

## Traffic and failure boundaries

The gateway controller stays home. The shared Envoy proxy and IP intelligence sidecar run on OCI. Set the Service external IP to the private VNIC address and retain local external traffic policy. DNS advertises the reserved public address. Preserve source IP, TLS, HTTP/3, authentication, existing routes and authorization. Validate ARM64 support for every required image.

Only AIOStreams Core including its Rust child process moves to OCI. Player traffic and NNTP stay on the cloud side. AIOTV, Trakt, profile jobs, NZB adapter, Hydra and SABnzbd stay home. Keep service names, cache URLs, application credentials and the adapter ingress policy. No new public NZB endpoint or egress gateway. A cache miss uses SABnzbd at home. Indexer calls have no cloud fallback.

With both tunnels down, new home-dependent requests fail. Do not promise uninterrupted playback. Losing OCI leaves local cluster management available but stops public ingress.

## Transition

Switch directly. Downtime is fine. Use the result and fix what breaks.

1. Publish the home placement and the host support. Provision the A1 with a temporary public address.
2. Connect both home servers and join the agent.
3. Move the reserved IP, the peer endpoints, Envoy and AIOStreams Core in one step. Only one Core writes at a time.
4. Remove the old instance, its forwarding rules, tunnel, routing policy and the standalone host role. Retain the reserved address and the shared state. Update the operating guides.
