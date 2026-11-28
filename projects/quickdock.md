# Toolleiste für Windows

[← Projektübersicht](../README.md)

Eine kompakte Leiste für häufig verwendete Programme, Dateien und Textbausteine. Profile und Kategorien helfen dabei, die passenden Einträge über Suche oder Favoriten wiederzufinden.

## Funktionen

- Vertikale Sidebar oder horizontale Leiste mit Profilen, Kategorien und Favoriten.
- Kopierbare Textbausteine und direkter Zugriff auf freigegebene Programme und Dateien.
- Zugriff über das Tray-Menü.

## Technische Entscheidungen

- Eine feste Startregel beschränkt die Leiste auf freigegebene Ziele. Anwendungen starten erst nach einer eindeutigen Benutzeraktion.
- Die ursprüngliche Variante verwendet PowerShell und WPF. Eine zweite Variante setzt auf C# und WinForms mit Profilverwaltung und lokalen Einstellungen.
- Eine dokumentierte Standardkonfiguration legt fest, welche Einträge angelegt und gestartet werden können.

## Mein Beitrag

Konzeption, Implementierung und Prüfung der Startregeln und Voreinstellungen.
