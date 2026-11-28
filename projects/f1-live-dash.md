# F1 Live Dash

[← Projektübersicht](../README.md)

Ein Desktop-Dashboard für F1 2025. Während einer Session empfängt die Anwendung die UDP-Telemetrie des Spiels und stellt Renndaten live dar.

## Was die Anwendung verarbeitet

- Runden- und Sessiondaten sowie Fahrerinformationen.
- Fahrzeugtelemetrie mit Messwerten wie Geschwindigkeit und Pedalstellung.
- Fahrzeugstatus, Schäden und Setup-Daten aus den jeweiligen Pakettypen.

## Technischer Aufbau

Ein Node.js-Prozess nimmt die UDP-Pakete entgegen. Eine Telemetrie-Bibliothek dekodiert die verschiedenen Pakettypen. Die Electron-Oberfläche zeigt die aufbereiteten Werte und den Empfangsstatus an. Der konfigurierbare Empfang lässt sich an die Telemetrieeinstellungen des Spiels anpassen.

## Mein Beitrag

Ich habe das Dashboard mit Codex entwickelt und den Datenempfang am Windows-PC mit Spieltelemetrie geprüft. Bei der Fehlersuche habe ich zwischen einem gestarteten Empfänger und tatsächlich eingehenden Paketen unterschieden. So ließ sich die Konfiguration auf Spiel- und App-Seite gezielt abgleichen.
