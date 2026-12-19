> Quelle: [`homelab-incus/docs/adr/001-oci-runner-host.md`](https://github.com/sphr2k/homelab-incus/blob/69bd0c19335775fe61d1fcac4b84886a3a2a8a0f/docs/adr/001-oci-runner-host.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR 001: Eigene GitHub-Runner auf einem festen OCI-A1-Host mit Sysbox und actions/scaleset

- Status: angenommen
- Datum: 2026-12-17
- Epic: #523

## Kontext

Wir wollen zusätzliche GitHub-Actions-Runner für eigene Repos, getrennt vom bestehenden `ci-runner` (der Incus-Zugriff hat und bleibt). Kapazität ist der Always-Free-Pool von OCI Ampere A1: 4 OCPU, 24 GB, arm64. Eine Karte ist hinterlegt. Kleine Speicherkosten sind akzeptiert, Compute-Kosten nicht.

Anforderungen:

- Ephemere Ausführung: Nach jedem Job bleibt kein Zustand im Runner.
- Warme Caches für Go und Node über Jobs hinweg, ohne dass Müll liegen bleibt.
- Schneller Start, kein Kubernetes.
- Kein eingehender Port und keine Verbindung ins Heimnetz.

## Entscheidung

Ein fester A1-Host (Ubuntu 24.04 aarch64, die ganzen 4 OCPU / 24 GB) mit Docker und Sysbox. Darauf läuft ein eigener Controller `scaleset-runner` in Go auf Basis von [`actions/scaleset`](https://github.com/actions/scaleset):

- Der Controller hält eine dauerhafte Message Session zum Runner-Scale-Set und legt pro verfügbarem Job einen JIT-Runner an.
- Jeder Runner ist ein Sysbox-Container (`--runtime=sysbox-runc`) mit systemd. Er wird nach dem Job verworfen.
- Caches liegen auf einem XFS-Datenvolume (`reflink=1`) unter `/data/cache` und sind gleichzeitig und beschreibbar in alle Runner gemountet. Jeder Job bekommt `/data/work/<job>` als eigenen Workspace, ein zweiter Bind-Mount desselben Dateisystems. Der Controller löscht ihn nach dem Job.
- Der Cache wirkt ohne `actions/cache` und ohne Zutun der Workflows: Das Runner-Image setzt `GOMODCACHE`, `GOCACHE`, `BUN_INSTALL_CACHE_DIR` und für pnpm `npm_config_store_dir` fest auf die Cache-Pfade. Go und Bun schreiben neue Einträge direkt in den gemeinsamen Cache. Die Einträge sind inhaltsadressiert und kommen nur hinzu, parallele Jobs verlieren keine Updates.
- Pakete gelangen per Reflink (Copy-on-Write, über Bind-Mounts desselben Dateisystems seit Linux 5.18) aus dem Cache in den Workspace, nicht per Hardlink. Das kostet nur Metadaten, und ein Job, der in `node_modules` schreibt, verändert den Cache nicht. Hardlinks scheiden aus: Sie gehen nicht über Mount-Grenzen und würden den Cache mit dem Workspace teilen.
- Aufräumen nach Zugriffsalter und Größe, getrennt vom Job.
- Kein Container bekommt den Docker-Socket des Hosts.
- Images baut ein zentrales, rootless `buildkitd` in einem eigenen Sysbox-Container. Die Runner sprechen es über `docker buildx` mit Remote-Treiber an, über einen als Verzeichnis gemounteten Unix-Socket, ohne TCP-Port. BuildKit verwaltet den Build-Cache, auch bei parallelen Builds.
- Für `services:`, `container:`, Docker-Container-Actions und `docker run` in Tests hat jeder Runner einen eigenen `dockerd`. Er läuft rootless, falls das im Sysbox-Container stabil geht (#525). Sonst läuft er als Container-root, den Sysbox auf einen unprivilegierten Host-User abbildet. Er startet per Socket Activation nur bei Bedarf und ist nirgends exponiert.
- Der Zustand kommt aus Docker-Labels und der Scale-Set-API. Eine eigene Datenbank gibt es nicht.
- Kein Warm Pool zum Start: Ein Container ist in Sekunden bereit. Nachrüsten nur, wenn die Messung (#532) es verlangt.

Infrastruktur: `infrastructure/00-oci-runners` (OpenTofu). Eigenes Compartment, Netz nur mit Egress, Quota (Compute nur A1 4/24, Block Storage bis 300 GB), Budget-Alarm.

## Verworfene Alternativen

- **GARM mit `garm-provider-oci`, eine VM pro Job:** sauber isoliert, aber 1,5 bis 3 Minuten Startzeit. Persistente Caches bräuchten je VM ein selbst angehängtes Block Volume (Instance Principal, Mutex über die Attachments). GARM braucht außerdem einen öffentlichen Callback-Pfad ins Heimnetz.
- **GARM mit eigenem Docker/Sysbox-Provider:** Die Provider-Schnittstelle (Create, Delete, Get, List, Start, Stop) ist auf Compute-Instanzen zugeschnitten. Unser Objekt ist ein kurzlebiger Container mit Cache außerhalb seiner Lebensdauer. Wir hätten GARM plus eigenen Code betrieben.
- **GARM mit `garm-provider-incus` auf dem A1-Host:** ohne eigenen Code, aber Docker in Incus-Containern (`security.nesting`) ist weniger glatt als in Sysbox. Der öffentliche Callback bleibt.
- **gVisor:** bessere Isolation des Kernels, aber eingeschränkte Linux-Kompatibilität und Docker-in-Docker. Kann später als zusätzliche Sandbox für einzelne Workloads dienen.
- **ARC:** braucht Kubernetes. `actions/scaleset` ist der aus ARC herausgelöste Client.

## Folgen

- **Sicherheit:** Alle Runner teilen sich den Host-Kernel und die Caches. Das ist nur für eigene Repos vertretbar. Für fremde PRs reicht es nicht, dort bräuchte es einen getrennten Pool ohne Cache oder stärkere Isolation. Der Host hat keine Verbindung ins Heimnetz und keine Home-Secrets. Einziges Secret ist der Private Key der GitHub App, die nur Runner verwalten darf.
- **Erreichbarkeit:** Es gibt keinen eingehenden Port. Admin-Zugriff erfolgt über OCI Bastion oder die serielle Konsole.
- **Betrieb:** Der Host ist ersetzbar, Caches sind verzichtbar. Änderungen an Image und cloud-init wirken erst bei einem bewussten Neubau. Unattended-upgrades startet den Host nachts neu, laufende Jobs brechen dann ab.
- **Wartung:** Controller, Runner-Image und Sysbox-Version pflegen wir selbst. `actions/scaleset` ist Public Preview, ARC nutzt es selbst.
- **Kapazität:** höchstens so viele parallele Jobs, wie die Container-Limits in 4 OCPU / 24 GB passen.
