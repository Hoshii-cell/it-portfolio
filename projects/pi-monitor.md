# Netzwerkmonitor für Raspberry Pi

[← Projektübersicht](../README.md)

Ein PowerShell-Werkzeug zur langfristigen Überwachung eines Raspberry Pi. Es erfasst den Zustand bei kurzzeitigen Ausfällen, damit die spätere Fehlersuche auf Messwerten aufbauen kann.

## Funktionen

- Prüft die Erreichbarkeit in regelmäßigen Abständen und bestätigt Ausfälle durch Wiederholungsprüfungen.
- Protokolliert bei einem Ausfall die lokale Netzwerkdiagnose auf dem Windows-Rechner.
- Erstellt regelmäßig Diagnose-Snapshots per SSH. Protokolle und Statusdateien landen am selben Ablageort, unabhängig vom Arbeitsverzeichnis.

## Technische Entscheidungen

Validierte PowerShell-Parameter steuern Prüf- und Wiederholungsintervalle. Die Diagnose auf dem Raspberry Pi nutzt Bash über SSH. Die Übergabe des Skripts über die Standardeingabe hält die Ausführung auch bei Sonderzeichen und Leerzeichen zuverlässig.
