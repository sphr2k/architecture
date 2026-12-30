# OCI worker and public ingress

Implemented under [ADR-023](../adr/023-oci-worker.md). The [inventory](homelab-inventory.md), [host lifecycle](homelab-nodes.md) and [ingress](homelab-ingress.md) specifications cover the general rules. To replace the machine, see [bootstrap](../homelab/bootstrap.md#replace-the-worker-at-oracle).

## Resource ownership

OpenTofu provisions one VM.Standard.A1.Flex in Frankfurt with 2 OCPUs, 12 GiB RAM and a 50 GB boot volume. That is half of the account's free budget of 4 OCPUs and 24 GiB, which all its VMs share. Reuse the VCN, subnet, internet gateway, routing, security list, image bucket and reserved IPv4. Preserve their resource identities and protect the address during replacement. Keep host secrets out of images and state.

The private Homelab repository holds the stack in `stacks/oci/tofu`. It follows the [stack contract](../ci/stack-cd.md#stacks): a pull request shows the plan, the merge applies it with credentials from [Forge](forge-access.md), and the state is `oci/terraform.tfstate` in the shared bucket. Everything at Oracle lies in one compartment of its own, the only one that the jobs of this repository may read or change. The Forge deployment owns the compartment and its policy.

The stack reads the SSH port and the private address from the inventory. A change of `platform.yaml` alone starts no plan, because k3s and T4 updates change this file all the time. Change these two values together with a file of the stack.

The private inventory distinguishes provider, architecture, k3s role, management address, VNIC address, cluster address and public endpoint. platformctl exports ARM64 Leap QCOW2 media for an OCI agent, applies host files and configures WireGuard before k3s. The agent follows cluster upgrades and coordinated reboots. It never joins the datastore or runs a server. Argo CD owns Kubernetes resources.

## Transport and bootstrap

| Path | Contract |
| --- | --- |
| Home server to home server | Direct LAN, unchanged local API VIP |
| Each home server to OCI | Independent outbound WireGuard peer, UDP 51820, persistent keepalive 25 seconds |
| OCI to each server | Select the peer by its unique tunnel and LAN node addresses, each a /32 |
| Public clients to OCI | Reserved IPv4 mapped to the private VNIC, TCP and UDP 443 |
| platformctl to OCI | SSH to the tunnel address [through a home server](platformctl.md#hosts) |
| Operator to OCI without a tunnel | SSH through an OCI Bastion in the subnet of the worker |

The security list admits TCP and UDP 443 and WireGuard from the internet. It admits the SSH port only from the subnet, where the bastion is the only other member. A bastion session needs an Oracle login and the SSH key of the operator.

The agent advertises its tunnel IPv4 as InternalIP. Home servers keep their LAN InternalIPs. Pin source selection. Neither peer owns the floating API VIP. Exclude default routes, PodCIDRs and ServiceCIDRs from AllowedIPs. No transit through the other home server. A single link failure removes that direct path.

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
