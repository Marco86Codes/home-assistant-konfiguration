# OwnTracks

Diese Dokumentation beschreibt die Einrichtung der **OwnTracks**-Integration in Home Assistant.

Die Integration empfängt die GPS-Standortdaten der eingebundenen Android- und iOS-Smartphones über HTTP und stellt sie als Geräte-Tracker bereit.

Die Standortdaten werden für die Anwesenheitserkennung und die Auswertung von Home-Assistant-Zonen verwendet.

## Einrichtung

Unter **Einstellungen → Geräte & Dienste → Integration hinzufügen** wurde die Integration **OwnTracks** ausgewählt und eingerichtet.

Für die Verbindung der Smartphones wird **HTTP** verwendet.

Bei der Einrichtung werden in einem Pop-up die benötigten Verbindungsdaten angezeigt:

- HTTP-URL
- Verschlüsselungsschlüssel

Diese Daten werden anschließend in der OwnTracks-App auf den jeweiligen Smartphones hinterlegt.

## Benutzer

Für die verwendeten Smartphones wurden zuvor entsprechende Benutzer in Home Assistant angelegt.

Die Benutzer werden bei der Einrichtung von OwnTracks auf den Mobilgeräten verwendet.

> [!WICHTIG]
> Die verwendeten Home-Assistant-Benutzer dürfen nicht auf lokalen Zugriff begrenzt sein, damit die Standortübertragung auch außerhalb des Heimnetzwerks funktioniert.

## Verwendung

OwnTracks übermittelt die GPS-Positionen der Smartphones an Home Assistant.

Die Integration stellt dafür entsprechende Geräte-Tracker bereit.

Beispiel für einen durch OwnTracks bereitgestellten Geräte-Tracker:

| Geräte-Tracker | Beschreibung |
|---|---|
| `device_tracker.person1_handy1owntracks` | GPS-Standort eines eingebundenen Smartphones |

Die Geräte-Tracker enthalten unter anderem GPS-Koordinaten, die GPS-Genauigkeit und das Attribut `in_zones`.

Das Attribut `in_zones` enthält die geografischen Zonen, denen Home Assistant den aktuellen Standort des Smartphones zuordnet.

In dieser Installation wird die Anwesenheit ergänzend über eine Radar-Erkennung ermittelt, da sich die Standortübertragung auf den eingesetzten iOS-Geräten in der Praxis als nicht durchgehend zuverlässig erwiesen hat.

## Funktionstest

Nach der Einrichtung wurden die OwnTracks-Geräte-Tracker in Home Assistant erkannt.

Die übertragenen Standortdaten enthalten GPS-Koordinaten und das Attribut `in_zones`.

Die Home-Zone wird über `zone.home` erkannt und von der Anwesenheits-Automation ausgewertet.

Die Standortübertragung über OwnTracks wurde erfolgreich getestet.

## Nützliche Links & Quellen

- [Home Assistant – OwnTracks](https://www.home-assistant.io/integrations/owntracks/) – offizielle Dokumentation der Integration
- [OwnTracks](https://owntracks.org/) – offizielle Website
- [OwnTracks – Dokumentation](https://owntracks.org/booklet/) – Dokumentation der mobilen Anwendungen

## 🔗 Verwendung & Verknüpfungen

- [Anwesenheitserkennung](../grundlagen/anwesenheitserkennung.md) – Anwesenheitserkennung über OwnTracks und Radar, Home-Office-Erkennung sowie normale, erweiterte und morgendliche Anwesenheits-Helfer
- [Aktualisierung OwnTracks Anwesenheit Home](../skripte/home-assistant/automationen/aktualisierung-owntracks-anwesenheit-home.yaml) – Aktualisiert die normalen und erweiterten Anwesenheits-Helfer anhand der Prüf-Sensoren und der Radar-Auswertung
- [Aktualisierung Radar Anwesenheit Home](../skripte/home-assistant/automationen/aktualisierung-radar-anwesenheit-home.yaml) – Aktualisiert den Radar-Anwesenheits-Helfer mit 1 beziehungsweise 30 Minuten Verzögerung
- [OwnTracks – Android](../externe-systeme/mobilgeraete/own-tracks-android.md) – Konfiguration der Standortübertragung auf Android-Smartphones
- [OwnTracks – iOS](../externe-systeme/mobilgeraete/own-tracks-ios.md) – Konfiguration der Standortübertragung auf iPhones

---

[⬅️ Zurück zur Übersicht](../README.md)
