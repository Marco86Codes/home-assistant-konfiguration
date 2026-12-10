# Dashboard – Netzwerk

Diese Dokumentation beschreibt die Ansicht **Netzwerk** im eigenen Home-Assistant-Dashboard. Sie fasst Batteriestände ausgewählter Geräte, den Status von Netzwerkgeräten, Informationen zur Freebox und den Stand der Datensicherungen zusammen.

Die Ansicht ist in `dashboard.yaml` als **Sections-Ansicht** mit dem Pfad `netzwerk` und dem Symbol `mdi:lan` eingerichtet.

## Aufbau

Die Ansicht enthält folgende Bereiche:

| Bereich | Inhalt | Darstellung |
|---|---|---|
| Kontaktsensoren | Batteriestände von Kontakt- und Radarsensoren | Flex Table Card |
| externe Thermostate | Batteriestände externer Thermostate | Flex Table Card |
| Heizkörperventile | Batteriestände von Heizkörperventilen | Flex Table Card |
| WLAN | Anwesenheitsstatus ausgewählter Netzwerkgeräte | Flex Table Card |
| Freebox | WLAN-Status, Datenraten, Temperaturen und Ventilator | Tile-Karten |
| Backups | Letztes Backup, nächster Termin und letzte Windows-Sicherung | Tile-Karten |

## Batteriestände

Die drei Batterietabellen werden automatisch aus vorhandenen Sensoren aufgebaut. Es müssen nicht für jedes Gerät eigene Tabellenzeilen angelegt werden.

| Gerätegruppe | Einbezogene Entitäten |
|---|---|
| Kontaktsensoren | `sensor.kontakt*_battery`, `sensor.radar*_battery` |
| externe Thermostate | `sensor.thermostat*_battery` |
| Heizkörperventile | `sensor.heizung*_battery` |

Die Tabellen zeigen den **Gerätenamen** und den **Batteriestand in Prozent**. Die Namen werden für die Anzeige bereinigt, um die Bezeichnungen `Kontakt`, `Thermostat` beziehungsweise `Heizung`, Unterstriche (durch Leerzeichen ersetzt) sowie die Endungen `Batterie` und `Battery`. Die Sortierung erfolgt nach dem Gerätenamen.

### Farbige Batteriewarnungen

Über `card-mod` werden die Zeilen beziehungsweise Werte anhand des Batteriestands hervorgehoben:

| Batteriestand | Darstellung |
|---|---|
| Unter 25 % | Roter Text (`#E74C3C`) in der gesamten Tabellenzeile |
| Ab 25 % und unter 50 % | Blauer Text (`#3498DB`) in der zweiten Tabellenspalte (Gerätename) |
| Ab 50 % | Normale Darstellung |

Die Schwellen sind Darstellungsregeln des Dashboards; sie lösen in dieser Konfiguration keine eigenständige Benachrichtigung aus.

## WLAN-Geräteliste

Die WLAN-Tabelle verwendet `device_tracker.*` zur Darstellung der erkannten Netzwerkgeräte. Nicht relevante oder anderweitig erfasste Tracker können über eine Ausschlussliste gezielt ausgeblendet werden. Auch der separat für die Home-Office-Erkennung verwendete Laptop wird ausgeblendet. Dadurch werden doppelte Einträge vermieden und die Netzwerkübersicht bleibt übersichtlich.

Die Tabelle zeigt **Gerätename** und **Status**:

| Tracker-Zustand | Anzeige |
|---|---|
| `home` | `Online` |
| Jeder andere Zustand | `Offline`, rot hervorgehoben |

Auch unbekannte oder nicht verfügbare Zustände erscheinen nach der aktuellen Kartenlogik als **Offline**. Die Anzeige ist daher eine vereinfachte Statusdarstellung und kein garantierter technischer Erreichbarkeitstest.
Bei Offline-Zuständen wird neben der Statusanzeige auch der Gerätename rot dargestellt.

Die WLAN-Tabelle ist nach Gerätenamen sortiert. Die Datenbasis sind die in Home Assistant verfügbaren `device_tracker`-Entitäten; die Freebox-Integration ist eine mögliche Quelle dieser Entitäten.

## Freebox-Status

Der Freebox-Bereich verwendet die folgenden Entitäten:

| Anzeige | Entität |
|---|---|
| WLAN | `switch.freebox_v8_r1_wlan` |
| Download | `sensor.freebox_v8_r1_download_geschwindigkeit` |
| Upload | `sensor.freebox_v8_r1_upload_geschwindigkeit` |
| Temperatur 1 | `sensor.freebox_v8_r1_temperature_1` |
| Temperatur 2 | `sensor.freebox_v8_r1_temperature_2` |
| Ventilator | `sensor.freebox_v8_r1_ventilateur_1` |

Die Werte stammen aus den jeweiligen Home-Assistant-Entitäten. Der WLAN-Schalter ist als Tile-Karte eingebunden. Die Karte dient der Statusanzeige; die Tippaktion ist deaktiviert. Bei aktivem WLAN wird die Karte gelb (`#F4D03F`) mit schwarzer Schrift dargestellt, andernfalls rot (`#E74C3C`).

## Backup-Übersicht

Der Backup-Bereich zeigt drei Informationen:

| Anzeige | Entität |
|---|---|
| Letztes Backup | `sensor.letztes_erfolgreiches_automatisches_backup_anzeige` |
| Nächstes Backup | `sensor.nachstes_geplantes_automatisches_backup_datum` |
| Letzte Sicherung | `sensor.letzte_windows_sicherung_anzeige` |

Für das letzte automatische Home-Assistant-Backup und die letzte Windows-Sicherung wird jeweils das Alter anhand des zugehörigen Zeitstempels berechnet.

- **Blau:** Mehr als 24 Stunden.
- **Rot:** Mehr als 48 Stunden.

Für das automatische Home-Assistant-Backup wird der Zeitstempel von `sensor.letztes_erfolgreiches_automatisches_backup_anzeige` verwendet. Bei der Windows-Sicherung dient `input_datetime.letzte_windows_sicherung` als Berechnungsgrundlage.

Ohne gültigen Zeitstempel wird kein Warnalter berechnet. Die Anzeige des nächsten Backups besitzt keine altersabhängige Farbwarnung.

## Gestaltung und Erweiterungen

Die Ansicht verwendet die Home-Assistant-**Sections**-Darstellung, Standardkarten wie `markdown` und `tile` sowie folgende benutzerdefinierte Erweiterungen:

- **Flex Table Card:** Dynamische Tabellen für Batteriestände und Netzwerkgeräte.
- **card-mod:** Transparente Karten, angepasste Abstände und zustandsabhängige Farben.

Die Flex Table Card filtert Entitäten anhand von Namensmustern, verändert Anzeigetexte und sortiert die Tabellen. Änderungen an Entitätsnamen oder den verwendeten Mustern können beeinflussen, welche Geräte angezeigt werden.

## Funktionsprüfung

Nach Änderungen am Dashboard prüfen, ob alle vier Tabellen erscheinen, die Batteriestände korrekt zugeordnet werden, die WLAN-Statusanzeige plausibel ist und die Freebox- und Backup-Entitäten Werte liefern. Außerdem die Farbgrenzen für Batterien und die Zeitwarnungen der Windows-Sicherung kontrollieren.

Die Darstellung hängt von den tatsächlich verfügbaren und aktivierten Entitäten ab. Eine leere Tabelle kann daher auch auf fehlende passende Entitätsnamen zurückzuführen sein.

## 🔗 Verwendung & Verknüpfungen

- [Dashboard](dashboard.md) – Übersicht der Dashboard-Ansichten und verwendeten Erweiterungen

---

[⬅️ Zurück zur Übersicht](../README.md)
