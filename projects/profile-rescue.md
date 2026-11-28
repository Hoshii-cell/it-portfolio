# Windows-Profilrettung

[← Projektübersicht](../README.md)

Ein beschädigtes Windows-Benutzerprofil lässt sich oft erst nach der Prüfung mehrerer Signale zuverlässig einordnen. Das Werkzeug bündelt diese Prüfung und kann ausgewählte Dateien in ein funktionsfähiges Zielprofil übernehmen.

## Ablauf

1. **Diagnose** – Profilregistrierung, Ordner, Ereignisprotokolle und freien Speicher lesend prüfen.
2. **Planung** – Zielprofil und freigegebene Datenbereiche bestimmen. Bei verschlüsselten Dateien, unklarer Profilzuordnung oder fehlender Sicherung stoppt die Ausführung.
3. **Ausführung** – Registry-Sicherung erstellen, Dateien nach Positivliste kopieren und jeden abgeschlossenen Schritt protokollieren.
4. **Bericht** – Ergebnis als HTML oder JSON ausgeben. Unterbrochene Vorgänge lassen sich anhand ihres Status fortsetzen. Für Änderungen gibt es eine Rückrollmöglichkeit.

## Technische Entscheidungen

- Das Quellprofil bleibt erhalten. Die Übernahme beschränkt sich auf freigegebene Dateien und Ordner.
- Die Prüf- und Migrationslogik ist modular aufgebaut. WinForms-Oberfläche und CLI verwenden dieselben PowerShell-Module.
- Automatisierte Sicherheits- und Regressionstests decken ausgewählte Fehlerfälle mit synthetischen Daten ab.

## Mein Beitrag

Konzeption, Implementierung, Teststrategie und Dokumentation. Umgesetzt mit Windows PowerShell 5.1, WinForms und nativen Windows-Werkzeugen.
