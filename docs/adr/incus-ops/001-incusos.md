> Quelle: [`incus-ops/docs/adr/001-incusos.md`](https://github.com/sphr2k/incus-ops/blob/f2d996cfbecde2e5ee61f9e63142854fa4acbca1/docs/adr/001-incusos.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-001 — Incus auf einem Single Host

**Status:** Zielbetrieb bestätigt.

**Kontext:** Kubernetes wird hauptsächlich für die eigene Plattform betrieben, die eigentlichen Dienste benötigen nur wenig lokale Infrastruktur. HAOS braucht VM, andere Dienste OCI/LXC. IncusOS bietet immutable/API-only Host.

**Entscheidung:** Der Zielhost verwendet Debian 13 mit Kairos und Incus 7.7. Der Incus-Daemon läuft direkt auf dem Host. Reconciler, Broker und OCI-Workloads laufen als native Incus-Instanzen. HAOS erhält eine VM. Das Setup verwendet lokalen Storage auf einem einzelnen Host. IncusOS bleibt ein separater Kompatibilitäts- und Abnahmepfad. Die drei Rollen verwenden die native Incus-API und benötigen weder Host-Hooks noch zusätzliche Host-Pakete.

**Alternativen:** Raspberry Pi 4 (vorhanden, begrenzter RAM/ARM-Kompatibilität), klassisches Debian/Podman/libvirt (flexibel, mehr Host-Betrieb), erneutes Kubernetes (unnötig), HAOS bare metal (weniger universell).

**Folgen:** Installation und Recovery werden für den Kairos-Zielhost dokumentiert. Der Update-Pfad für den Zielhost ist in [ADR-024](024-kairos-host-updates.md) festgelegt. IncusOS-spezifische Eigenschaften werden separat auf einem tatsächlichen IncusOS-System geprüft. Lokale Daten benötigen externe Backups.
