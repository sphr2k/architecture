# ADR-008 — Eine modulare Go-CLI für Homelab, Cloud und CI

Status: angenommen

## Kontext

Die privaten Umgebungen und die Workflow-Bibliothek benötigen gemeinsame
Operationen wie die Prüfung von Artefakten und ihrer Herkunft. Separate
CLIs ließen sich unabhängig veröffentlichen, müssten aber dieselben Regeln und
mehrere Aufrufverträge konsistent halten. Verteilen wir die Regeln auf
Workflow-Schritte, lassen sich Fehler lokal nur schwer reproduzieren.

## Entscheidung

[Platform](https://github.com/sphr2k/platform) liefert ein gemeinsames
Go-Binary `platformctl`. Die Fachlogik liegt in getrennten Go-Paketen,
die sich unabhängig von der Kommandozeile und von GitHub Actions testen
lassen. Die benötigten Funktionen von `homelabctl` gehen darin auf.
Wir führen keine separaten `cloudctl` oder `cictl` ein.

Die erste Domäne ist `homelab`. **Cloud und CI folgen als eigene Domänen.**
Jede Domäne benennt ihre Ressourcen selbst. Wo ein deklarativer Sollzustand
existiert, zeigt `plan` die Auswirkungen und `apply` stellt den Zustand im
Verantwortungsbereich der Ressource her. Ein Homelab-Node gehört zum Cluster.
Die Verwaltung seiner Bootkonfiguration begründet keine allgemeine
Host-Domäne.

Die [Umgebungs-Repositories](006-repository-boundaries.md) behalten die
Hoheit über Sollzustand und Rollout. Im Homelab darf ein Betreiber lokal
rendern, prüfen und direkt ins GitOps-Ziel veröffentlichen. Nach dem
Cluster-Bootstrap synchronisiert ausschließlich Argo CD die verwalteten
Ressourcen. Das ermöglicht kurze lokale Iterationen ohne CI-Lauf und
verhindert konkurrierende Schreibpfade.

## Folgen

Ein Binary koppelt Releases und bündelt Abhängigkeiten. Verbraucher pinnen
ihre Version unabhängig voneinander. Neue Domänen bringen keine implizite
Abhängigkeit von einem Kubernetes-Cluster oder dessen Inventar mit.

Lokal und im Workflow gelten bei gleichen Eingaben dieselben fachlichen
Regeln. GitHub Actions steuert Ereignisse, Jobs, Berechtigungen und
Freigaben. Wir bevorzugen Go-Module für die eigene Logik und übernehmen
gezielt passende Funktionen und Tests aus `homelab-ci`. Externe Werkzeuge
können abgeschlossene Schritte ausführen. Eigene Entscheidungslogik in
Shell- und Python-Skripten wandert in die Fachpakete.

Ein gemeinsames Werkzeug verleiht keine gemeinsamen Rechte. Der Producer
qualifiziert den [Release Record](002-release-contract.md), der
[Cloud-Consumer](004-central-cd.md) prüft seine eigene Policy.
[Planfreigaben](005-plain-tofu-delivery.md) bleiben verbindlich.
[Forge](003-forge-federation.md) bleibt ein eigener Dienst mit
unabhängiger GitLab-Autorität.

Die [Zielspezifikation](../specs/platformctl.md) konkretisiert die
Domänengrenzen und das Verhalten der CLI.
