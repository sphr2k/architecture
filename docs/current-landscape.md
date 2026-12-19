# Betriebsarchitektur

Dokumentierter Stand, kein Live-Readback. Deployments und Berechtigungen sind an ihren jeweiligen Quellen zu prüfen.

- **Cloud:** Das private [infra](https://github.com/sphr2k/infra) verwaltet Cloud-Stacks mit eigenem OpenTofu-State. Producer bauen über [ci](https://github.com/sphr2k/ci) und veröffentlichen Artefakte in GHCR. Der Cloud-Consumer bindet qualifizierte Digests in seine Pläne ein. [Release-Vertrag](adr/002-release-contract.md) · [Cloud-CD](adr/004-central-cd.md) · [Plan/Apply](adr/005-plain-tofu-delivery.md).
- **Autorisierung:** Forge vermittelt zeitlich begrenzte Rechte; GitLab verwaltet Produktions- und Grant-Autorität unabhängig. [Trust Boundary](adr/003-forge-federation.md).
- **Homelab:** [homelab-incus](https://github.com/sphr2k/homelab-incus) bleibt die Quelle für den Incus-Betrieb bis zum nachgewiesenen Cutover. Das neue [homelab](https://github.com/sphr2k/homelab) ist ein getrenntes Vorhaben, kein Nachweis einer Ablösung.

Das [Zielbild](target-landscape.md) beschreibt Änderungen an diesen Grenzen.
