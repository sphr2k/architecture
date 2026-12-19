> Quelle: [`incus-ops/docs/adr/011-init-contract.md`](https://github.com/sphr2k/incus-ops/blob/f2d996cfbecde2e5ee61f9e63142854fa4acbca1/docs/adr/011-init-contract.md). Status und Inhalt beziehen sich auf diese Revision.

# ADR-011 — Init-Wrapper mit strukturiertem Launch Contract

**Status:** Accepted-for-design, PoC-gated.

**Entscheidung:** Native OCI `oci.entrypoint` auf statischen Wrapper setzen. Originales argv als strukturierter Contract; erhalten USER, CWD, Env, Argumente, exec-Semantik; no shell. Contract/Wrapper read-only; versioniertes Init-Volume. Begrenztes Retry-Budget, fehlende Secrets verhindern App-Start. Env-only im MVP.

**Alternativen:** Sidecar allein (garantiert keine Reihenfolge und Env-Injection in andere Prozesse unmöglich); Image-Rebuild (Zwang zur Pflege eigener Images); permanent laufender Supervisor (mehr Prozess-/Signal-Komplexität); rohes Shell-Quoting (Semantik-/Injection-Risiko).

**Folgen:** Incus-String-Entrypoint muss gegen Originalmetadaten/Source validiert werden. Bei nicht verlustfreiem Roundtrip strukturierte OCI Config lesen bzw. explizites argv verlangen. Mount-Order und non-root prüfen. Secret-Werte im App-Environment sichtbar, nicht vor App selbst schützen.
