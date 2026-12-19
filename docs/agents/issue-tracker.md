# GitHub Issues und Epics

GitHub Issues führen geplante Arbeit und Abnahme. PRs, CI und Laufzeitprüfungen liefern Nachweise, keine parallele Aufgabenliste.

## Issue anlegen

1. Offene und geschlossene Issues und PRs nach vorhandener Arbeit durchsuchen.
2. Issue beim fachlichen Besitzer anlegen: Cluster und dedizierte Edge in `homelab`, Cloud-Stacks in `infra`, Workflow-Bausteine in `ci`, Tool- und Image-Quellen in `platform`. Repoübergreifende Epics gehören nach `architecture`. Forge-Produktionspolitik bleibt in GitLab. Keine privaten Details in öffentliche Issues kopieren.
3. **Ergebnis und Grund**, **Scope und Ausschlüsse**, **prüfbare Abnahme** beschreiben. Bei Bedarf ADR, Quellpfad oder Blocker verlinken. Nach [Typ, Priorität und Bereich](triage-labels.md) klassifizieren.

## Epic oder einzelnes Issue?

Ein Epic gruppiert mehrere **eigenständig lieferbare Ergebnisse**, die gemeinsam ein größeres Ergebnis ergeben. Ein einzelner überschaubarer Change braucht kein Epic. Das Epic beschreibt übergreifendes Ergebnis, Grenzen und seine eigene Abnahme. Die konkreten Ergebnisse und Nachweise stehen in nativen GitHub-Sub-Issues der jeweiligen Besitzer. Abhängigkeiten über native Blocker-Beziehungen abbilden, sonst eindeutig verlinken. Repoübergreifende Bezüge als `OWNER/REPO#NUMBER` oder URL angeben.

## PR, Rollout und Abschluss

- `Refs OWNER/REPO#NUMBER`, wenn Merge allein nicht genügt; `Closes OWNER/REPO#NUMBER` nur, wenn Merge alle Kriterien erfüllt und die Verknüpfung das Issue tatsächlich schließen kann.
- CI, Merge, Veröffentlichung und Live-Nachweis getrennt belegen. Bei offenen Gates nächsten Schritt festhalten und Issue offen lassen.
- Als **completed** mit Nachweis schließen; **not planned** mit Grund und ggf. Nachfolger. Ein Epic erst schließen, wenn erforderliche Kinder **und** die gemeinsame Abnahme erfüllt sind.
