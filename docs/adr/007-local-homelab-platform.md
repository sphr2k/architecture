# ADR-007 — k3s auf Kairos mit lokaler Control Plane

Status: angenommen (Zielentscheidung; Betrieb nicht nachgewiesen)

Wir wählen k3s auf Kairos mit einer einzelnen Control Plane und SQLite auf dem Raspberry Pi 4. Der Pi bleibt bewusst als Kubernetes-Node sichtbar, ist aber für ausdrücklich freigegebene System-Workloads reserviert. Der XPS trägt die übrigen Workloads.

Gegenüber OKE entfällt die Abhängigkeit von einer Cloud-Control-Plane und dem Fabrik-Underlay. Gegenüber einem reinen k0s-Controller können ausgewählte System-Workloads auf dem Pi laufen. Dafür gibt es keine hochverfügbare Control Plane; Wiederherstellung ist wichtiger als automatische Übernahme.
