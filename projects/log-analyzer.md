# Offline-Loganalyse

[← Projektübersicht](../README.md)

Ein Browser-Werkzeug für die Fehlersuche in großen Logdateien. Es verbindet die Suche nach einzelnen Meldungen mit einer Zeitleiste, die den Zusammenhang zwischen Ereignissen sichtbar macht.

## Funktionen

- Volltext- und Regex-Suche, Filter nach Zeitraum und Quelle sowie Export von Treffern.
- Zwei unabhängige Ansichten für den direkten Vergleich von Zeitfenstern oder Logquellen.
- Zeitleisten, die eindeutige, mehrdeutige und fehlende Zuordnungen ausweisen.
- Lokales Öffnen einzelner Dateien und Einlesen von ZIP-Archiven.

## Technische Entscheidungen

- Web Workers verlagern das Parsen aus der Oberfläche. Eine virtualisierte Tabelle rendert nur die sichtbaren Zeilen.
- Erweiterbare Parser unterstützen unterschiedliche Logformate.
- Die Verarbeitung läuft lokal im Browser. Die Oberfläche behandelt Meldungen als Text und maskiert potenziell sensible Werte in der Anzeige.

## Mein Beitrag

Konzeption, Implementierung in JavaScript, automatisierte Browsertests und Dokumentation des Release-Ablaufs.
