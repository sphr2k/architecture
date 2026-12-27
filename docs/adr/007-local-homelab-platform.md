# ADR-007 — Run k3s on Kairos with a local control plane

Status: accepted. [ADR-020](020-leap-hosts.md) replaces Kairos with openSUSE Leap. [ADR-021](021-t4-datastore.md) replaces SQLite and makes the XPS a second server.

A Raspberry Pi 4 runs one k3s server with SQLite. It remains a visible Kubernetes node reserved for selected system workloads. The XPS runs the other workloads.

This removes the OKE control plane and Fabrik underlay. Unlike a dedicated k0s controller, the Pi can run selected system pods. We accept the lack of control-plane high availability and prioritize tested recovery over automatic failover.
