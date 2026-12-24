# Anwesenheitserkennung

Diese Dokumentation beschreibt die Anwesenheitserkennung der Home-Assistant-Installation.

Ziel ist es, die Anwesenheit der eingebundenen Personen zuverlässig und zentral zu erfassen, um diese Informationen für Automationen und insbesondere für die Raumklimasteuerung verwenden zu können.

Die Standorterkennung erfolgt über **OwnTracks** auf den Smartphones. Home Assistant verarbeitet die Standortdaten und aktualisiert entsprechende Anwesenheits-Helfer.

## Konzept

Die Anwesenheitserkennung besteht aus mehreren getrennten Komponenten:

```text
Smartphones / OwnTracks             Radar-Präsenzsensor
          │                                  │
          ▼                                  ▼
Home-Assistant-Personen          Radar-Automation (1 / 30 Min.)
          │                                  │
          ▼                                  ▼
Anwesenheits-Prüfsensoren        Radar-Anwesenheits-Helfer
          │                                  │
          └───────────┬──────────────────────┘
                      ▼
          OwnTracks-Anwesenheits-Automation
                      │
             ┌────────┴────────┐
             ▼                 ▼
     Normale Anwesenheit   Erweiterte Anwesenheit
             │                 │
             └────────┬────────┘
                      ▼
              Raumklimasteuerung
```

Die Erkennung und die nachfolgende Verwendung der Anwesenheitsinformationen bleiben voneinander getrennt. Für eine Person ergänzt ein Radar-Präsenzsensor die Standorterkennung.

## Warum OwnTracks verwendet wird

Die Standorterkennung über die Home-Assistant-Companion-App erwies sich insbesondere bei der Hintergrundortung als nicht ausreichend zuverlässig.

Auf iOS-Geräten wurden Standortwechsel teilweise verzögert oder nicht zuverlässig erkannt. Auf Android-Geräten führte die Standorterkennung teilweise zu häufigen Aktualisierungen. Daher wurde für beide Plattformen eine einheitliche Standortübertragung über OwnTracks gewählt.

Aus diesem Grund wird **OwnTracks** als eigenständige Anwendung für die Standortübertragung verwendet.

OwnTracks übermittelt die GPS-Koordinaten der Smartphones über HTTP an Home Assistant.

Die Standorterkennung funktioniert damit unabhängig von der Home-Assistant-Companion-App.

## OwnTracks-Integration

In Home Assistant wird die **OwnTracks-Integration** verwendet.

Sie empfängt die Standortmeldungen der Smartphones und stellt für jedes eingebundene Gerät einen eigenen Geräte-Tracker bereit.

Die Verbindung erfolgt über HTTP.

Die Einrichtung der Integration und die Konfiguration der Smartphones sind in den jeweiligen Dokumentationen beschrieben.

## Home-Assistant-Zonen

OwnTracks liefert Standortinformationen, die Home Assistant den Personen und geografischen Zonen zuordnet. Die Anwesenheits-Prüfsensoren bilden daraus die für die Automationen benötigten Zustände.

Neben der normalen Home-Zone wird eine erweiterte Zone berücksichtigt.

| Prüf-Sensor-Zustand | Bedeutung |
|---|---|
| `home` | Person befindet sich innerhalb der normalen Home-Zone |
| `Home_Erweitert` | Person befindet sich außerhalb der normalen Home-Zone, aber innerhalb der erweiterten Zone |
| `not_home` | Person befindet sich außerhalb beider relevanter Zonen |

Die verwendeten OwnTracks-Geräte-Tracker enthalten das Attribut `in_zones`.

Dieses Attribut gibt an, in welchen Home-Assistant-Zonen sich das jeweilige Smartphone befindet.

Die Anwesenheits-Prüfsensoren werten die daraus resultierende Zuordnung aus und stellen die drei oben aufgeführten Zustände bereit. Die Zustände `unknown` und `unavailable` gelten als ungültige Werte und werden von der Anwesenheits-Automation nicht zur Aktualisierung der Helfer verwendet.

## Anwesenheits-Helfer und Prüf-Sensoren

In der produktiven Home-Assistant-Konfiguration werden für jede Person zwei reguläre `input_boolean`-Anwesenheits-Helfer verwendet:

- Ein normaler Anwesenheits-Helfer für die Anwesenheit innerhalb der Home-Zone.
- Ein erweiterter Anwesenheits-Helfer für die Anwesenheit innerhalb der Home-Zone oder der erweiterten Zone.

Die Helfer speichern den jeweiligen Status (`on` oder `off`) und stehen nachfolgenden Automationen zur Verfügung.

Zusätzlich wird für jede Person ein eigener Morgen-Anwesenheitsmerker verwendet. Dieser speichert den für die morgendliche Heizungssteuerung maßgeblichen Anwesenheitsstatus. Er wird unabhängig von den beiden regulären Anwesenheits-Helfern durch eine separate Automation aktualisiert.

Für die Mittagspausensteuerung wird zusätzlich ein eigener Mittagspausen-Anwesenheitsmerker verwendet. Dieser bildet einen zeitlich begrenzten Anwesenheitsstatus ab und wird durch eine separate Automation gesetzt und zurückgesetzt.

Die GitHub-Datei `mobilgeraete.yaml` enthält aus Gründen der Übersichtlichkeit jeweils nur ein repräsentatives Beispiel für die normalen, erweiterten, morgendlichen und mittagspausenbezogenen Anwesenheits-Helfer.

Zusätzlich wird in der produktiven Konfiguration für jede Person ein Template-Sensor zur Anwesenheitsprüfung verwendet. Dieser wertet den Zustand der zugehörigen `person.*`-Entität aus. Die GitHub-Datei enthält hierfür ebenfalls nur ein Beispiel.

| Zustand der Person | Prüf-Sensor |
|---|---|
| Innerhalb der Home-Zone | `home` |
| Innerhalb der erweiterten Zone | `Home_Erweitert` |
| Außerhalb beider Zonen | `not_home` |
| `unknown` oder `unavailable` | Sensor nicht auswertbar |

Die Anwesenheits-Automation aktualisiert die beiden Helfer anhand dieser Zustände. Bei ungültigen Sensorwerten bleiben die bisherigen Helferzustände erhalten.

Die Zuordnung der Personen zu den Helfern ist in der veröffentlichten YAML-Dokumentation anonymisiert (`Person 1` bis `Person 5`).

Für die Person mit zusätzlicher Radar-Erkennung wird außerdem ein separater Radar-Anwesenheits-Helfer verwendet. Dieser speichert den zeitverzögert ausgewerteten Radarstatus.

## Home-Office-Erkennung

Ergänzend zur Anwesenheitserkennung über OwnTracks wird der Home-Office-Status einer Person anhand des WLAN-Geräte-Trackers ihres Laptops ermittelt.

Der Geräte-Tracker `device_tracker.laptop_person2_wlan` zeigt an, ob sich der Laptop im Heimnetz befindet. Die Automation **Aktualisierung Status Home Office** überträgt diesen Zustand auf den Helfer `input_boolean.home_office_person2`.

Der Home-Office-Helfer ist in `mobilgeraete.yaml` definiert und wird durch die Home-Office-Automation aktualisiert. Das Dashboard verwendet dieselbe Helfer-Entität zur Anzeige des Home-Office-Status.

| Zustand des Laptop-Trackers | Home-Office-Helfer |
|---|---|
| `home` | `on` |
| `not_home` | `off` |
| `unknown` oder `unavailable` | Letzten Status beibehalten |

Die Automation wird bei Zustandsänderungen des Laptop-Trackers und beim Start von Home Assistant ausgeführt.

Die Home-Office-Erkennung ist unabhängig von der Standorterkennung über OwnTracks. Sie stellt einen separaten Status bereit, der zusätzlich zu den OwnTracks-Anwesenheitsinformationen ausgewertet werden kann. Die konkrete Verwendung in der Raumklimasteuerung ist in der dazugehörigen Steuerungslogik festgelegt.

> [!WICHTIG]
> Die Home-Office-Erkennung erfolgt anhand des WLAN-Geräte-Trackers eines ausschließlich für das Home Office verwendeten Laptops. Da dieser Laptop nicht anderweitig genutzt wird, kann seine Anwesenheit im Heimnetz als Indikator für den Home-Office-Status verwendet werden.

## Automatische Aktualisierung der Anwesenheit

Die Automation **Aktualisierung OwnTracks Anwesenheit Home** reagiert auf Änderungen der fünf Anwesenheits-Prüfsensoren, des Radar-Anwesenheits-Helfers und des Radar-Präsenzsensors sowie auf den Start von Home Assistant.

Für die vier Personen ohne zusätzliche Radar-Auswertung werden der normale und der erweiterte Anwesenheits-Helfer direkt anhand des jeweiligen Prüf-Sensors aktualisiert:

| Prüf-Sensor | Normaler Anwesenheits-Helfer | Erweiterter Anwesenheits-Helfer |
|---|---|---|
| `home` | `on` | `on` |
| `Home_Erweitert` | `off` | `on` |
| `not_home` | `off` | `off` |
| `unknown` oder `unavailable` | Bisherigen Zustand beibehalten | Bisherigen Zustand beibehalten |

### Ergänzende Radar-Erkennung

Aufgrund der Problematik, dass iOS-Geräte ihre Standortdaten nicht immer zuverlässig übertragen, wird die Anwesenheitserkennung für eine Person zusätzlich durch einen **HOBEIAN ZG-204ZK (24-GHz-Präsenzsensor)** unterstützt. Die Automation **Aktualisierung Radar Anwesenheit Home** aktualisiert den separaten Radar-Helfer mit Verzögerung:

| Radarsensor | Verhalten |
|---|---|
| `on` | Radar-Helfer nach 1 Minute ununterbrochener Erkennung einschalten |
| `off` | Radar-Helfer nach 30 Minuten ununterbrochener Nichterkennung ausschalten |
| `unknown` oder `unavailable` | Radar-Helfer nicht verändern |

Wechselt der Sensor während der Wartezeit den Zustand, wird die laufende Verzögerung durch `mode: restart` abgebrochen und die neue Situation ausgewertet.

Die übergeordnete OwnTracks-Anwesenheits-Automation verwendet bei verfügbarem Radarsensor (`on` oder `off`) den **gespeicherten Radar-Helfer**, um den normalen Anwesenheits-Helfer der betreffenden Person zu aktualisieren. Ist der Radarsensor `unknown` oder `unavailable`, greift sie auf den zugehörigen Anwesenheits-Prüfsensor zurück, sofern dieser `home`, `Home_Erweitert` oder `not_home` liefert.

Der erweiterte Anwesenheits-Helfer dieser Person wird unabhängig von der Radar-Auswertung anhand des OwnTracks-Prüfsensors aktualisiert:

| OwnTracks-Prüfsensor | Erweiterter Anwesenheits-Helfer |
|---|---|
| `home` | `on` |
| `Home_Erweitert` | `on` |
| `not_home` | `off` |
| `unknown` oder `unavailable` | Bisherigen Zustand beibehalten |

Ist der Radarsensor `on` oder `off`, wird der normale Anwesenheits-Helfer anhand des gespeicherten Radar-Helfers aktualisiert.

Steht der Radar-Helfer dabei nicht auf `on`, wird der normale Anwesenheits-Helfer ausgeschaltet.

Ist der Radarsensor `unknown` oder `unavailable`, verwendet die Automation den OwnTracks-Prüfsensor als Rückfallquelle. Bei ungültigen Werten dieses Prüfsensors bleibt der bisherige Anwesenheitszustand erhalten.

> [!WICHTIG]
> Die Radar-Auswertung verwendet bei verfügbarem Radarsensor den verzögerten Radar-Helfer und nicht unmittelbar den aktuellen Zustand des Sensors.
>
> Nach einem Home-Assistant-Neustart wird der aktuelle Radarzustand erneut geprüft und die entsprechende Verzögerung von 1 beziehungsweise 30 Minuten neu gestartet. Eine zuvor bereits abgelaufene Wartezeit wird dabei nicht berücksichtigt.

## Morgendliche Anwesenheit für die Heizungssteuerung

Für die morgendliche Heizungssteuerung wird zusätzlich zu den regulären Anwesenheits-Helfern ein separater Morgen-Anwesenheitsmerker verwendet. Er beeinflusst das effektive Ende der Nachtabsenkung in den Raumsteuerungssensoren.

Die Automation verwaltet den Merker abhängig vom individuellen Raumklima-Anwesenheitsmodus:

- **22:00 Uhr:** Der Morgen-Anwesenheitsmerker wird eingeschaltet, wenn der zugehörige Raumklima-Modus `Automatik` ist. Bei `Anwesend` oder `Abwesend` wird er ausgeschaltet.
- **Home-Assistant-Neustart zwischen 22:00 und 04:00 Uhr:** Dieselbe Zuordnung wird anhand des aktuellen Modus vorgenommen.
- **Änderung des Anwesenheitsmodus zwischen 22:00 und 04:00 Uhr:** Bei `Automatik` wird der Merker eingeschaltet, bei jedem anderen Modus ausgeschaltet.
- **Änderung des Anwesenheitsmodus zwischen 04:00 und 08:00 Uhr:** Der Merker wird nur eingeschaltet, wenn der Modus `Automatik` und der aktuelle Prüf-Sensorzustand `home` ist. Andernfalls wird er ausgeschaltet.
- **Änderung des Anwesenheits-Prüfsensors zwischen 04:00 und 08:00 Uhr:** `home` schaltet den Merker ein, sofern der zugehörige Modus `Automatik` ist. Jeder andere Sensorzustand schaltet den Merker aus.
- **08:00 Uhr:** Alle Morgen-Anwesenheitsmerker werden ausgeschaltet.

| Auslöser zwischen 04:00 und 08:00 Uhr | Voraussetzung | Morgen-Anwesenheitsmerker |
|---|---|---|
| Prüf-Sensor wechselt auf `home` | Modus `Automatik` | `on` |
| Prüf-Sensor wechselt auf `home` | Modus nicht `Automatik` | Keine Änderung durch diesen Statuszweig; der Moduswechsel schaltet den Merker aus. |
| Prüf-Sensor wechselt auf `not_home`, `Home_Erweitert`, `unknown` oder `unavailable` | beliebiger Modus | `off` |
| Raumklima-Modus ändert sich | Modus `Automatik` und Prüf-Sensor aktuell `home` | `on` |
| Raumklima-Modus ändert sich | alle anderen Kombinationen | `off` |

Die Zustände `Home_Erweitert`, `unknown` und `unavailable` werden in dieser morgendlichen Auswertung somit wie eine Abwesenheit behandelt. Das unterscheidet sich bewusst von der allgemeinen OwnTracks-Anwesenheitsautomation, bei der `unknown` oder `unavailable` den zuletzt gespeicherten Zustand erhalten können.

Beim Erreichen von 04:00 Uhr erfolgt keine zusätzliche automatische Prüfung eines bereits bestehenden Sensorzustands. Eine Aktualisierung erfolgt erst durch eine Änderung des Prüf-Sensors oder des Raumklima-Modus oder durch einen Home-Assistant-Neustart innerhalb des Zeitfensters. Ein Home-Assistant-Neustart zwischen 04:00 und 08:00 Uhr setzt den Merker anhand des aktuellen Modus und des aktuellen Prüf-Sensorzustands: Nur `Automatik` zusammen mit `home` führt zu `on`.

Die Raumklimasteuerung verwendet den Morgen-Anwesenheitsmerker zur Berechnung des effektiven Endes der Nachtabsenkung. Ist an einem Nicht-Wochenendtag kein Morgen-Merker aktiv, wird die Nachtabsenkung bis zum abweichenden Ende (`nacht_ende_wochenende`) verlängert.

## Mittagspausen-Anwesenheit für die Heizungssteuerung

Für eine Person wird zusätzlich zu den regulären und morgendlichen Anwesenheits-Helfern ein separater Mittagspausen-Anwesenheitsmerker verwendet. Dieser verändert weder den normalen noch den erweiterten OwnTracks-Anwesenheits-Helfer. Er stellt ausschließlich einen zeitlich begrenzten Status für die Raumklimasteuerung bereit.

Die Automation **OwnTracks Anwesenheit Mittagspause** arbeitet werktags von Montag bis Freitag nach folgendem Ablauf:

- Um 11:00 Uhr wird der Merker eingeschaltet, sofern der individuelle Raumklima-Anwesenheitsmodus auf `Automatik` steht.
- Um 12:30 Uhr wird die Anwesenheit geprüft. Bei `not_home` oder `Home_Erweitert` wird der Merker ausgeschaltet.
- Zwischen 12:30 und 13:30 Uhr führen entsprechende Änderungen des Anwesenheits-Prüfsensors ebenfalls zum Ausschalten des Merkers, sofern der Merker noch aktiv und der Anwesenheitsmodus weiterhin `Automatik` ist.
- Um 13:30 Uhr wird ein noch eingeschalteter Merker unabhängig vom Anwesenheitsstatus ausgeschaltet.

Ein Wechsel des Anwesenheitsmodus löst selbst keine erneute Anwesenheitsprüfung aus. Wird der Modus nach einer zwischenzeitlichen Abweichung wieder auf `Automatik` gestellt, erfolgt eine erneute Prüfung erst bei der nächsten Zustandsänderung des Anwesenheits-Prüfsensors. Die automatische Abschaltung um 13:30 Uhr bleibt davon unberührt.

Der Mittagspausen-Merker wird in der Raumklimasteuerung je nach Raum unterschiedlich berücksichtigt: In gemeinsam genutzten Räumen kann die betreffende Person während der Mittagspause aus der normalen Anwesenheitsauswertung ausgeschlossen werden. Im eigenen Raum kann der Merker zusätzlich zur regulären Anwesenheit als Anwesenheit gewertet werden.

## Warum separate Anwesenheits-Helfer verwendet werden

Die Steuerung des Raumklimas soll nicht direkt von den Standortmeldungen einzelner Smartphones abhängig sein.

Die Verwendung separater Helfer bietet mehrere Vorteile:

- **Zentrale Auswertung:** Die Standortdaten werden an einer Stelle verarbeitet.
- **Einheitliche Zustände:** Nachfolgende Automationen verwenden ausschließlich `on` und `off`.
- **Unabhängigkeit:** Die verwendete Standort-App kann ausgetauscht werden, ohne sämtliche nachfolgenden Automationen anzupassen.
- **Fehlerbehandlung:** Bei `unknown` oder `unavailable` bleibt der zuletzt gespeicherte Anwesenheitsstatus erhalten.
- **Getrennte Zonen-Auswertung:** Die normale und die erweiterte Anwesenheit können von nachfolgenden Automationen unabhängig voneinander verwendet werden.

Damit bilden die Anwesenheits-Helfer die zentrale Schnittstelle zwischen der Standorterkennung und der Raumklimasteuerung.

## Verwendung in der Raumklimasteuerung

Die Anwesenheits-Helfer bilden eine zentrale Grundlage für die Raumklimasteuerung.

Die Raumklimasteuerung kann anhand der normalen Anwesenheits-Helfer feststellen, ob sich relevante Personen innerhalb der Home-Zone befinden. Über die erweiterten Anwesenheits-Helfer kann zusätzlich berücksichtigt werden, ob sich Personen innerhalb der erweiterten Zone aufhalten.

Zusätzlich kann der separat erfasste Home-Office-Status berücksichtigt werden, um die Anwesenheit im Zusammenhang mit einem Arbeitstag auszuwerten.

Die konkrete Steuerungslogik wird unabhängig von der Standorterkennung umgesetzt.

Änderungen an OwnTracks oder den Geräte-Trackern müssen dadurch nicht unmittelbar in der Raumklimasteuerung nachvollzogen werden.

## 🔗 Verwendung & Verknüpfungen

- [Aktualisierung OwnTracks Anwesenheit Home](../skripte/home-assistant/automationen/aktualisierung-owntracks-anwesenheit-home.yaml) – Aktualisiert die normalen und erweiterten Anwesenheits-Helfer anhand der Prüf-Sensoren und der Radar-Auswertung
- [Aktualisierung OwnTracks Anwesenheit Mittagspause](../skripte/home-assistant/automationen/aktualisierung-owntracks-anwesenheit-mittagspause.yaml) – Aktiviert den Mittagspausen-Anwesenheitsmerker werktags um 11 Uhr bei Raumklima-Modus `Automatik`, prüft ab 12:30 Uhr die Anwesenheit und deaktiviert den Merker bei Abwesenheit; spätestens um 13:30 Uhr wird er ausgeschaltet
- [Aktualisierung OwnTracks Anwesenheit Morgens](../skripte/home-assistant/automationen/aktualisierung-owntracks-anwesenheit-morgens.yaml) – Setzt die Morgen-Anwesenheitsmerker um 22 Uhr, bei Moduswechseln und bei Home-Assistant-Neustarts abhängig vom individuellen Raumklima-Modus. Zwischen 04 und 08 Uhr werden zusätzlich Prüf-Sensoränderungen berücksichtigt; um 08 Uhr werden alle Merker ausgeschaltet
- [Aktualisierung Radar Anwesenheit Home](../skripte/home-assistant/automationen/aktualisierung-radar-anwesenheit-home.yaml) – Aktualisiert den Radar-Anwesenheits-Helfer mit 1 beziehungsweise 30 Minuten Verzögerung
- [Aktualisierung Status Home Office](../skripte/home-assistant/automationen/aktualisierung-status-home-office.yaml) – Aktualisiert den Home-Office-Helfer anhand des WLAN-Geräte-Trackers eines Laptops
- [Freebox](../apps/freebox.md) – Einbindung der Freebox zur Überwachung von Netzwerkgeräten
- [Mobilgeräte – Anwesenheits- und Home-Office-Helfer](../skripte/home-assistant/sensoren/mobilgeraete.yaml) – Anonymisierte Beispieldefinitionen der normalen, erweiterten, morgendlichen und mittagspausenbezogenen Anwesenheits-Helfer, des Radar-Helfers, eines Home-Office-Helfers und eines Anwesenheits-Prüfsensors
- [OwnTracks](../apps/own-tracks.md) – Einrichtung der OwnTracks-Integration für die Standortübertragung
- [OwnTracks – Android](../externe-systeme/mobilgeraete/own-tracks-android.md) – Konfiguration der Standortübertragung auf Android-Smartphones
- [OwnTracks – iOS](../externe-systeme/mobilgeraete/own-tracks-ios.md) – Konfiguration der Standortübertragung auf iPhones
- [Raumklimasteuerung](raumklima.md) – Raumbezogene Heizungssteuerung mit Zeitfenstern, morgendlicher, mittagspausenbezogener und tageszeitabhängiger Anwesenheit, Fensterkontakten und Midea Portasplit einschließlich Ablaufdiagramm der Heizungsregelung

---

[⬅️ Zurück zur Übersicht](../README.md)
