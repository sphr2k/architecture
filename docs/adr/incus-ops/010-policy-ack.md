> Quelle: [`incus-ops/docs/adr/010-policy-ack.md`](https://github.com/sphr2k/incus-ops/blob/f2d996cfbecde2e5ee61f9e63142854fa4acbca1/docs/adr/010-policy-ack.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-010 — Persistente nicht geheime Broker-Policy und separates ACK-Volume

**Status:** Proposed.

**Entscheidung:** Reconciler schreibt vollständiges atomisches Policy-Bundle, Broker liest RO und publiziert ACK getrennt; monotone Generation/Epoch/Hash, persisted high-water. Bei Revocation Listener zuerst sperren, offene Fetches abbrechen; ACK vor Start. Broker hält gültige letzte Policy auch ohne Git, aber keine Secret-Werte persistent.

**Alternativen:** Broker liest selbst Git (mehr Credentials, doppelte Interpretation); Broker liest Incus Admin API (unnötige Privilegien); TCP control endpoint (auth/management protocol); alles in einem Prozess (schlechtere Fehler-/Credential-Grenzen).

**Folgen:** Zwei kleine control volumes, atomare Publish-/Recovery-Semantik. Offline Git verzögert neue Policy-Revocations, aber verhindert nicht Start mit existierender bestätigter Policy. Korruptes/älteres Bundle blockiert. Restore/Epoch-Wechsel explizit autorisieren.
