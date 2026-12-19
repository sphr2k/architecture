# ADR-004 — Der Cloud-Consumer besitzt den Rollout

Status: angenommen

Öffentliche Producer bauen und qualifizieren Artefakte. Das private Cloud-Repo besitzt Sollzustand, Deployment-Pins und Schreibzugriff auf Zielsysteme. Jeder Stack hat einen unabhängigen State und Lebenszyklus. Reine Infrastruktur braucht keinen Anwendungs-Release-Record.

Der Cloud-Consumer deployt geprüfte Artefakte nach Digest, ohne sie neu zu bauen. Falls der Zielanbieter eine eigene Registry verlangt, gehört der Transfer ebenfalls zum Consumer. Der konkrete Cloudflare-Container-Pfad und seine Rechte sind vor Nutzung zu prüfen; die Zuständigkeit ist keine Aussage über einen bestehenden Rollout.
