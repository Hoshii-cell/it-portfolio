# Windows-Lüfterprogramm

[← Projektübersicht](../README.md)

**Stand: technischer Entwurf**

Die Anwendung soll eigene temperaturabhängige Lüfterkurven für einen Windows-Desktop ermöglichen. CPU-, Gehäuse- und GPU-Lüfter können dabei unterschiedliche Hardwareschnittstellen erfordern.

## Geplanter Aufbau

- **Hardware erfassen:** Verfügbare Temperatur- und Drehzahldaten zunächst lesend prüfen und den jeweiligen Lüftern zuordnen.
- **Schnittstellen trennen:** In einem Diagnoseprototyp mit C# und .NET die Möglichkeiten für Mainboard- und GPU-Lüfter getrennt bewerten.
- **Lüfterkurven anwenden:** Aktive Steuerung pro Lüfter erst vorsehen, sobald Temperatursensor, Drehzahlrückmeldung und steuerbare Schnittstelle für die jeweilige Hardware geklärt sind.

## Mein Beitrag

Ich habe das Problem am eigenen PC eingegrenzt und die Architektur für Diagnose und spätere Steuerung ausgearbeitet. Der dokumentierte Stand umfasst die Konzeption und den Diagnoseplan.
