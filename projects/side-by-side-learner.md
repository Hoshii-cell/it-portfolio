# App für betreute Einarbeitung

[← Projektübersicht](../README.md)

Eine Desktop-Anwendung für betreute Einarbeitung. Eine Person teilt ihren Bildschirm und erklärt einen Ablauf. Die zweite Person kann direkt Rückfragen stellen oder Bereiche auf dem geteilten Bild markieren.

## Funktionen

- Bildschirmübertragung und wählbare Audioquellen.
- Markierungen, die nach einer einstellbaren Zeit ausgeblendet werden.
- Notizen und Textnachrichten in beiden Richtungen.
- Gemeinsamer Windows-Installer mit Auswahl der Rolle beim Start.

## Technische Entscheidungen

- Electron trennt Hauptprozess und Oberfläche. Eine typisierte Preload-Schnittstelle stellt der Oberfläche gezielt die benötigten Funktionen bereit.
- WebRTC überträgt Bild, Audio und Daten. Die Verbindungsanbahnung läuft lokal in der Anwendung.
- Ein Rust-Modul bindet die Windows-Audioschnittstelle WASAPI an. Vitest und Playwright kommen für Komponenten- und End-to-End-Tests zum Einsatz.

## Mein Beitrag

Konzeption, Architektur, Implementierung und Tests mit Electron, TypeScript, WebRTC und Rust.
