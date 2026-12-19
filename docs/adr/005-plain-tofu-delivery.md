# ADR-005 — Ein OpenTofu-Plan, eine Freigabe

Status: angenommen

OpenTofu ist die Change Engine für Cloud-Stacks. Der PR zeigt den mit Leserechten erstellten Plan; der Merge genehmigt genau diesen verschlüsselt gespeicherten Plan. Apply nutzt getrennte Schreibrechte. Ein veralteter Plan wird nicht stillschweigend neu berechnet und angewendet.

Ein zusätzlicher eigener Planvalidator würde OpenTofu duplizieren. Automatische Release-Pin-Rollouts dürfen nur die ausdrücklich erlaubten Release-Marker verändern; breitere Änderungen gehen über den PR-Pfad. Rückrolls ändern den Deployment-Pin, nicht den veröffentlichten Release-Kanal.
