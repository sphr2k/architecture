# Issue-Labels

In Repos mit der gemeinsamen Taxonomie genau **einen Typ, eine Priorität und einen Bereich** setzen. Bestehende Taxonomien anderer Repos nicht ungefragt ersetzen.

| Dimension | Labels | Auswahl |
| --- | --- | --- |
| Typ | `bug`, `feature`, `task`, `refactor`, `investigation`, `epic`, `documentation` | Art des Ergebnisses; `epic` nur für mehrere eigenständig lieferbare Ergebnisse. |
| Priorität | `P0`, `P1`, `P2`, `P3` | Kritischer laufender Vorfall; wichtiger Blocker; normale geplante Arbeit; zurückgestellt. |
| Bereich | `area:*` | Primäre fachliche Zuständigkeit, z. B. `area:governance`, `area:ci`, `area:cd`, `area:evidence`, `area:security`, `area:integrations`, `area:infrastructure` oder `area:operations`. |

`security` kann zusätzlich gesetzt werden; es ersetzt keine der drei Dimensionen. `needs-triage` nach Klassifizierung entfernen, sofern vorhanden. Keine Prioritätspräfixe im Titel und keine Statuslabels neben dem GitHub-Status. Neue Bereiche erst bei dauerhafter fachlicher Zuständigkeit hinzufügen.
