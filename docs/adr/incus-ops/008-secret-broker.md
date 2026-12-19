> Quelle: [`incus-ops/docs/adr/008-secret-broker.md`](https://github.com/sphr2k/incus-ops/blob/f2d996cfbecde2e5ee61f9e63142854fa4acbca1/docs/adr/008-secret-broker.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-008 — Zentrales Doppler-Credential und provideragnostischer Broker

**Status:** Accepted-for-design. Die Platzierung des Credentials ist durch [ADR-032](032-central-material-delivery.md) ersetzt: Das Token liegt beim Reconciler, der Broker hält kein Provider-Credential (umgesetzt in #440).

**Entscheidung:** Read-only Service Token im privaten Broker-Volume; Scope ein Project/Config. Provider-Interface `Resolve(ctx, keys)`; Request nur autorisierte Keys, keine Workload-Token/Secret-Store-Kopie. Doppler-Werte bei jedem Init neu holen, fail-closed. Kein persistenter Offline-Cache, keine Live-Rotation im MVP.

**Alternativen:** Doppler CLI in jedem Image (Bootstrap-Tokens und Image-Modifikation); Host Pre-Start-Hook (IncusOS unpassend); Provider-Werte in Incus Config (Leak in API/Backup); zentraler statischer Export (Staleness und Exposure).

**Folgen:** Broker-Kompromittierung betrifft gesamten Config-Scope, bewusster Host-level Trust. Doppler-Outage verhindert neue secret-bound App-Starts; HAOS nicht vom Broker abhängig. Token-Rotation administrativ; laufende Env-Secrets ändern sich nur durch Prozessneustart.



ADR-015 extends the online-only baseline with a proposed encrypted offline cache.
