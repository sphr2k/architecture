# Home Assistant OS on KubeVirt

Agreed M4 target under [ADR-007](../adr/007-local-homelab-platform.md) and [ADR-012](../adr/012-platform-yaml.md). Planning does not authorize deployment or cutover. Start after platform acceptance and working local LVM Thin storage.

## Ownership and persistence

Keep the full HAOS appliance for Supervisor, add-ons and guest-managed updates. Accept downtime on worker maintenance. Local storage and physical radios tie this VM to one worker. No live migration, software emulation, custom VM controller or generic VM CLI.

Render KubeVirt, CDI and Multus under numbered platform deployments and the VM, storage claim and routes under apps. Argo CD reconciles plain YAML. Read environment values and device assignments from private inventory. Keep credentials out of Git.

Select the amd64 worker with KVM, the local volume and all assigned devices. Start with 2 vCPUs, 4 GiB RAM, UEFI without Secure Boot and Always run strategy. Import the verified official HAOS QCOW2 once via CDI into a separate expandable 32 GiB openebs-lvm-retain claim. Verify the pinned download checksum before import. Keep disk ownership independent of VM deletion and GitOps pruning. Reconciliation must never reimport over existing data. Stop on ambiguous disk identity. HAOS owns subsequent guest updates.

## LAN and devices

Reuse the previous Multus CRDs and workload with k3s CNI paths and Cilium coexistence verified. Keep the primary pod network for Service access. Attach a secondary [bridge network](https://kubevirt.io/user-guide/network/interfaces_and_networks/) through a NetworkAttachmentDefinition and a Kairos-managed LAN bridge. The previous macvlan attachment is incompatible with KubeVirt bridge binding. Preserve worker management access and routing. Reserve a stable guest MAC and DHCP address. Verify LAN discovery via mDNS and SSDP, IPv6 for Thread and the return path to the Service.

Pass Zigbee, Bluetooth, Z-Wave and Thread USB hardware directly to HAOS. Require exclusive, unambiguous assignment across reboots. Never rely on transient USB bus and device numbers. If identical adapters cannot be distinguished safely, block assignment. Missing radios block acceptance and must be reported without substituting another device. Verify actual communication on each protocol after restart.

## Access and maintenance

Reuse [Envoy ingress](homelab-ingress.md) and the existing wildcard certificate. Separate browser OIDC followed by HA login from a dedicated device listener requiring verified client certificates and native HA tokens. Keep LAN login native. No public bypass or third-party HA authentication plugin. Verify WebSocket upgrades, Companion App reconnect and rejection of missing or invalid credentials.

Integrate with [coordinated maintenance](homelab-updates.md). Record prior running state, prevent automatic recreation during drain, request graceful guest shutdown and wait for disk and USB release. On timeout abort the reboot. After worker readiness restore only previously running guests and check disk identity, radios and application readiness. Ensure Argo reconciliation cannot undo the temporary stop. A deliberately stopped guest stays stopped.

## Cutover

Validate with isolated guest state first. Identify the authoritative HA data source and an operator-approved fallback before switching traffic. Keep only one active automation instance. Verify existing integrations and automations, browser, device and LAN access. On failure stop the new instance before returning radio ownership and traffic to the fallback. No unrelated app migration.
