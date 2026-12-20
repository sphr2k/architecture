# Gemeinsame Agentenregeln verteilen

Die lokale `AGENTS.md` nennt die Verantwortung, die unverzichtbaren Schutzregeln und pro Aufgabe den passenden Einstieg. Für Dokumentation und Schnittstellen auf [Dokumenttypen](architecture.md) verweisen, für Planung und Abnahme auf den [Issue-Workflow](issue-tracker.md). Der Workflow führt zur [Klassifizierung](triage-labels.md). Eigene Anleitungen, etwa zum Clusterzugang, liegen beim Betreiber.

Diese drei verlinkten Dateien sind die gemeinsame Quelle in `architecture`. Ihre eingecheckten Kopien funktionieren auch in isolierten und öffentlichen Checkouts. Wer eine allgemeine Regel ändert, prüft zuerst alle drei Texte auf öffentliche Eignung. Interne Adressen, Betriebsdetails und Zugangsdaten bleiben privat.

1. Im Checkout der freigegebenen Quellrevision die Zielpfade angeben. `check` meldet fehlende oder abweichende Dateien mit Exitcode 1.
2. Vor `sync` lokale Änderungen prüfen und eigene Regeln in den lokalen Einstieg oder einen eigenen Leitfaden übernehmen. `sync` überschreibt ausschließlich die drei benannten Dateien. Es erstellt keine Commits.
3. Pro Ziel den Diff und die relativen Links prüfen, über den dortigen PR-Prozess übernehmen und die Quellrevision im PR vermerken. Nach der Übernahme gegen die Zielstände erneut prüfen. Erfolg bedeutet Exitcode 0 ohne Abweichungen.

```sh
scripts/agent-docs check ../platform ../ci ../cloud ../homelab
scripts/agent-docs sync  ../platform ../ci ../cloud ../homelab
scripts/agent-docs check ../platform ../ci ../cloud ../homelab
```

Die Pfade sind Beispiele. Für Worktrees die tatsächlichen Verzeichnisse einsetzen. Das generierte GitOps-Ziel bleibt außerhalb der Verteilung.
