# Telefonassistenz mit lokaler KI

[← Projektübersicht](../README.md)

**Stand: Architekturentwurf und Entwicklungsroadmap**

Das Konzept sieht einen Telefonassistenten für wiederkehrende Anfragen vor, etwa Öffnungszeiten, Bestellannahme oder einen Rückrufwunsch. Für konkrete Abläufe sind definierte Eingaben, Bestätigungsschritte und eine Weitergabe an das zuständige Team vorgesehen.

## Architektur

- Ein Telefonie-Gateway verbindet das Gespräch mit Spracherkennung und Sprachausgabe. Ein Sprachmodell unterstützt das Verstehen der Anfrage.
- Die Ablaufsteuerung verarbeitet die Eingaben nach den Regeln des jeweiligen Anwendungsfalls. Bestellungen oder Rückrufwünsche werden strukturiert an nachgelagerte Systeme übergeben.
- Das Backend verwaltet getrennte Mandanten und versionierte Einstellungen. Eine lokale Modelllaufzeit ist als Ausbaustufe vorgesehen.

## Mein Beitrag

Anwendungsfälle, Systemgrenzen und eine Roadmap ausgearbeitet. Die erste Ausbaustufe konzentriert sich auf einen klar abgegrenzten Gesprächsablauf, anhand dessen sich die Komponenten gemeinsam erproben lassen.
