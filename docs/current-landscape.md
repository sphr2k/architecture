# Betriebsarchitektur

Dokumentierter Stand, kein Live-Readback. Deployments und Berechtigungen sind an ihren jeweiligen Quellen zu prüfen.

- **Cloud:** Das private [cloud](https://github.com/sphr2k/cloud) (vormals `infra`) verwaltet Cloud-Stacks mit eigenem OpenTofu-State. Producer bauen über [ci](https://github.com/sphr2k/ci) und veröffentlichen Artefakte in GHCR. Der Cloud-Consumer bindet qualifizierte Digests in seine Pläne ein. [Release-Vertrag](adr/002-release-contract.md) · [Cloud-CD](adr/004-central-cd.md) · [Plan/Apply](adr/005-plain-tofu-delivery.md).
- **Autorisierung:** Forge vermittelt zeitlich begrenzte Rechte; GitLab verwaltet Produktions- und Grant-Autorität unabhängig. [Trust Boundary](adr/003-forge-federation.md).
- **Homelab:** [homelab](https://github.com/sphr2k/homelab) verwaltet das lokale k3s-Inventar und die GitOps-Quellen. Der Renderer veröffentlicht in den [GitOps-Zielbranch](https://github.com/sphr2k/homelab-gitops/tree/k3s). Argo CD synchronisiert die Manifeste. Die [Plattformabnahme](https://github.com/sphr2k/architecture/issues/1) bleibt separat.

Das [Zielbild](target-landscape.md) beschreibt Änderungen an diesen Grenzen.
