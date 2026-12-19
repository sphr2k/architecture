# Dokumenttypen und Zuständigkeit

| Dokumenttyp | Leitfrage | Maßgebliche Quelle |
| --- | --- | --- |
| Architektur | Wie ist das System aufgebaut? Wer besitzt Zustand, Schnittstellen und Vertrauensgrenzen? Wie verhält es sich bei Ausfall? | Gemeinsames Bild hier; öffentliche Komponentenarchitektur beim Code. Ist- und Zielbild klar unterscheiden. |
| ADR | Welche Entscheidung haben wir aus welchen Gründen getroffen, und welche Folgen nehmen wir in Kauf? | Gemeinsame Entscheidungen im [zentralen ADR-Katalog](../adr/README.md); komponentenlokale beim Code. |
| Vertrag / Referenz | Was dürfen Verbraucher voraussetzen, welche Eingaben und Ausgaben sind gültig? | Schema, API, Tests und öffentliche Referenz beim Code. Pins, Konfiguration und Inventare verlinken statt abschreiben. |
| Runbook | Wie führe ich einen betrieblichen Vorgang sicher aus und woran erkenne ich Erfolg oder nötigen Rückfall? | Beim zuständigen Betriebsrepo; mit Voraussetzungen, Probe und Recovery. |
| Glossar | Was bedeutet ein Begriff in diesem Kontext? | [Gemeinsames Glossar](../../GLOSSARY.md) oder Glossar beim fachlichen Besitzer. Keine Aufgabenlisten. |
| Plan / Abnahme | Was liefern wir in welcher Abhängigkeit, und welcher Nachweis fehlt? | [GitHub Issue oder Epic](issue-tracker.md). Längere Entwürfe dürfen verlinkt werden, aber kein zweiter Tracker. |

## Wann ist es ein ADR?

Ein ADR hält eine Entscheidung fest, die **schwer umkehrbar**, **ohne Kontext nicht selbstverständlich** und **Ergebnis eines echten Trade-offs** ist. Beispiele: wer schreiben darf, warum wir eine Control Plane so betreiben oder wo eine Vertrauensgrenze liegt. Ein ADR benennt Entscheidung, Gründe und Konsequenzen; Alternativen nur, wenn sie den Trade-off erklären. Reihenfolge, Phasen, Abnahmekriterien, Routinefixes und Versionspins gehören nicht hinein.

Neue **gemeinsame** ADRs unter `docs/adr/` fortlaufend nummerieren und im Index eintragen. Status: **vorgeschlagen**, **angenommen**, **verworfen** oder **ersetzt** (mit Nachfolger). Angenommen bedeutet entschieden, nicht ausgerollt. Bei einer geänderten Entscheidung den Nachfolger verlinken; alte Links und Herkunft erhalten. Aus Vorgängersystemen nur weiterhin geltende Entscheidungen übernehmen. Keine Spiegelung komponentenlokaler ADRs; verlinke die Quelle beim Code.

Vor Änderungen die relevanten ADRs und tatsächliche Implementierung lesen. Nach Änderungen nur betroffene Entscheidungen und Verträge aktualisieren. Private Details bleiben privat. GitLab bleibt unabhängige Forge-Produktions- und Grant-Autorität; ein ADR erteilt keine Berechtigung.
