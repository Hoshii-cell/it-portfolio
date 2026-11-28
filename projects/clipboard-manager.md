# Windows-Zwischenablage

[← Projektübersicht](../README.md)

Eine Windows-Anwendung für häufig verwendete Texte und Bilder. Der Verlauf lässt sich durchsuchen, Einträge können als Favoriten markiert und per Tastatur in die vorherige Anwendung eingefügt werden.

## Funktionen

- Suchbarer Verlauf für Text und Bilder mit Favoriten und Tastenkürzeln.
- Tray-Menü zum Pausieren der Aufzeichnung, Löschen des Verlaufs und Öffnen der Einstellungen.
- Konfigurierbare Ausschlüsse für Anwendungen mit sensiblen Zwischenablageinhalten.

## Technische Entscheidungen

- AES-GCM schützt gespeicherte Einträge. Windows DPAPI bindet den Schlüssel an das lokale Benutzerkonto.
- Ein Migrationsschritt überführt ältere Verlaufsdaten in das verschlüsselte Format.
- Ein MSI-Paket ermöglicht die Installation pro Benutzer. PowerShell-Skripte unterstützen Build und Versionierung.

## Mein Beitrag

Anwendungsentwurf und Implementierung mit C#, .NET und WPF sowie Paketierung mit WiX und Pflege des Release-Ablaufs.
