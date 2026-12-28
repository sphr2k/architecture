# OCI worker and public ingress

Agreed target under [ADR-023](../adr/023-oci-worker.md). [Delivery evidence](https://github.com/sphr2k/architecture/issues/91) determines rollout status. This contract takes precedence over dedicated-edge provisions in the [inventory](homelab-inventory.md), [host lifecycle](homelab-nodes.md) and [ingress](homelab-ingress.md) specifications.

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

Use a separate tunnel range during migration. The agent advertises its tunnel IPv4 as InternalIP. Home servers keep their LAN InternalIPs. Pin source selection and check both directions after reboot. Neither peer owns the floating API VIP. Exclude default routes, PodCIDRs and ServiceCIDRs from AllowedIPs. No transit through the other home server. A single link failure removes that direct path.

A cold agent must select a reachable server over the tunnel even when the preferred server is unavailable. Verify certificate names, registration, subsequent k3s server discovery and Cilium startup against both direct API endpoints. Keep the LAN VIP local. Do not expose Kubernetes, kubelet or VXLAN publicly.

Retain IPv4, Kubernetes IPAM, VXLAN, kube-proxy replacement and BPF masquerading. Use host WireGuard only. Check device selection for the VNIC and tunnel, including internet egress and service replies. Start with WireGuard MTU 1420 and Cilium Helm `MTU: 1420` for an expected IPv4 VXLAN route MTU of 1370. Verify path MTU, large TCP and UDP transfers, DNS, service routing and cross-node policy before cutover.

## Scheduling

Node labels below use the `platform.sphr2k.io/` prefix. The platform role governs placement independently of the k3s process role.

| Node | role | location | ingress | streaming | storage-lvm |
| --- | --- | --- | --- | --- | --- |
| Pi | control-plane | home | false | false | false |
| XPS | worker | home | false | false | true |
| OCI | worker | oci | true | true | false |

The OCI agent has **no dedicated taint**. Apply home constraints before registration. Ordinary workloads require worker and home. Preserve existing control-plane constraints. Render `placement: streaming` as a required streaming label. Ingress and storage select their respective capabilities. Audit Helm charts, Jobs, operators, raw manifests and DaemonSets separately. Test rescheduling with each eligible node unavailable. Restricted workloads stay Pending when their eligible nodes disappear.

Run one Cilium agent per node. Run two Cilium operator replicas and two replicas each of the cert-manager controller, webhook and cainjector. Spread each pair across distinct hosts with leader election where applicable. Keep the two home servers eligible for these control-plane services, including the Pi toleration. Check resource headroom and admission availability during restarts. Keep one-shot checks as Jobs. Provide local DNS on OCI and verify external resolution during a partition.

## Traffic and failure boundaries

The gateway controller stays home. The shared Envoy proxy and IP intelligence sidecar run on OCI. Set the Service external IP to the private VNIC address and retain local external traffic policy. DNS advertises the reserved public address. Preserve source IP, TLS, HTTP/3, authentication, existing routes and authorization. Validate ARM64 support for every required image.

Only AIOStreams Core including its Rust child process moves to OCI. Player traffic and NNTP stay on the cloud side. AIOTV, Trakt, profile jobs, NZB adapter, Hydra and SABnzbd stay home. Keep service names, cache URLs, application credentials and the adapter ingress policy. No new public NZB endpoint or egress gateway. A cache miss uses SABnzbd at home. Indexer calls have no cloud fallback.

With both tunnels down, new home-dependent requests must fail. Record behavior of existing streams, DNS, xDS, node conditions and pod eviction during a sustained partition. Do not promise uninterrupted playback. Losing OCI leaves local cluster management available but stops public ingress.

## Transition and rollback

1. Publish host support and home placement constraints. Provision the A1 in parallel with temporary public connectivity. Keep the old public endpoint active.
2. Establish both peers, join the agent and test cold bootstrap with each server independently. Validate scheduling, controller failover, images, DNS and Cilium in both directions.
3. Stage an isolated gateway test without publishing competing DNS records. Exercise TLS, QUIC, media ranges, client IP and a home backend. Avoid concurrent production writers.
4. Coordinate the reserved IP transfer, peer endpoint changes, gateway selection and application move. Expect a short interruption. Verify DNS, tunnels, routes and observed egress.
5. On failure, restore the former IP association, peer endpoints, workload placement and gateway service together. Keep the legacy tunnel and return routing available through rollback rehearsal and rolling restart tests.
6. After acceptance, retire the old instance, forwarding rules, legacy tunnel, routing policy and standalone host role. Retain the reserved address and shared state. Update operator and recovery guides.
