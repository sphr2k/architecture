# ADR-008 — Eine modulare Go-CLI für CI, Cloud und Homelab

Status: angenommen

CI, Cloud und Homelab müssen dieselben Artefakte anhand ihrer Digests erkennen und Release Records konsistent auswerten. Drei nach Repository getrennte CLIs würden dafür gemeinsame Bibliotheken und zusätzlich drei eigene Aufruf- und Versionsverträge brauchen. Verteilen wir die Entscheidungen auf Workflow-Schritte, lässt sich ein Fehler oft erst auf GitHub reproduzieren.

Wir bündeln die eigene Plattformlogik in fachlich getrennten Go-Paketen in `platform` und liefern zunächst ein gemeinsames Binary `platformctl`. Die Aufgaben von `homelabctl` gehen darin auf. Separate `cictl` und `cloudctl` entfallen. Bash und Python scheiden als Implementierungssprachen für eigene Plattformlogik aus. Aus `homelab-ci` übernehmen wir gezielt passende Funktionen und Tests. Maßgeblich sind die heutigen Verträge. Die alte Pipeline-Steuerung und ihre Konfigurationsschichten übernehmen wir nicht.

## Lokal prüfbare Entscheidungen

Lokal und auf dem Runner führt dieselbe CLI mit expliziten Eingaben dieselben fachlichen Schritte aus. GitHub Actions steuert Ereignisse, Jobs, Matrizen, Berechtigungen und Freigaben. Die Go-Pakete müssen ohne GitHub-Ereignis, Runner oder Produktionszugang testbar sein. Wir bauen dafür keinen lokalen Nachbau von GitHub Actions.

Für Operationen, deren Ergebnisse wir weiterverarbeiten oder gegen eigene Regeln prüfen, bevorzugen wir Go-Module. So können wir OCI-Deskriptoren direkt mit `oras-go` verarbeiten. Für Signaturprüfungen gilt dieselbe Präferenz, sofern die Bibliothek die geforderte Identitäts- und Vertrauensprüfung vollständig abbildet. Ein eigenständiges Werkzeug darf einen abgeschlossenen Schritt direkt ausführen, wenn sein Aufruf lokal reproduzierbar ist und keine eigene Entscheidungslogik im Workflow zurückbleibt. Ein Go-Wrapper, der nur Argumente durchreicht, bringt hier keinen Vorteil.

## Folgen

Ein Binary koppelt Release-Zyklen und bündelt Abhängigkeiten. Wir akzeptieren das für eine gemeinsame Bedienung und halten die Fachpakete unabhängig vom CLI-Einstieg. Bei Bedarf können daraus getrennte Binaries entstehen. Verbraucher pinnen ihre Version unabhängig voneinander.

Die gemeinsame Implementierung verleiht keine gemeinsamen Rechte. Der Producer qualifiziert den [Release Record](002-release-contract.md), der [private Consumer](004-central-cd.md) prüft ihn gegen seine eigene Policy und verantwortet den Rollout. [Forge](003-forge-federation.md) bleibt ein eigener Dienst mit unabhängiger GitLab-Autorität. Die CLI enthält nur den Client. Lokale Tests ersetzen weder eine Workflow-Identität noch die [Freigabe eines konkreten Plans](005-plain-tofu-delivery.md).
