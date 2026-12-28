# Home Assistant Konfiguration

Dokumentation und Konfiguration meiner persönlichen Home-Assistant-Installation.

Dieses Repository dokumentiert den Aufbau meines Smart Homes mit Home Assistant. Neben der eigentlichen Konfiguration werden verwendete Apps, Integrationen, Automationen, eingesetzte Hardwarekomponenten und besondere technische Lösungen dokumentiert. Die veröffentlichten YAML-Dateien enthalten je nach Bereich vollständige Konfigurationsteile oder anonymisierte, repräsentative Beispiele.

## System

- **Home Assistant:** Home Assistant OS
- **Plattform:** Generic x86-64
- **Hardware:** Lenovo ThinkCentre M715q Gen 2
- [Hardware & Geräte](hardware.md) – Übersicht der eingebundenen Hardware und ihrer Einbindungsart

## Dokumentation

### Grundlagen

- [Anwesenheitserkennung](grundlagen/anwesenheitserkennung.md) – Anwesenheitserkennung über OwnTracks und Radar, Home-Office-Erkennung sowie normale, erweiterte, morgendliche und mittagspausenbezogene Anwesenheits-Helfer
- [Backups](grundlagen/backups.md) – Backup-Strategie, zusätzliche Windows-Sicherung und Synchronisierung mit Proton Drive
- [Dashboard](grundlagen/dashboard.md) – Übersicht der Dashboard-Ansichten und verwendeten Erweiterungen
- [Dashboard – Netzwerk](grundlagen/dashboard_netzwerk.md) – Überwachung von Netzwerkgeräten, Freebox und Backup-Status
- [Dashboard – Raumklima](grundlagen/dashboard-raumklima.md) – Grundrissdarstellung, Temperaturvorgaben mit Raumanzahl je Vorgabe, ungültige Steuerungszustände, Heizungszustände, Entlüftungsmodus und Anwesenheitsübersicht
- [Dashboard – Solar](grundlagen/dashboard-solar.md) – Visualisierung der Zendure-Geräte, Leistungswerte und Energieflüsse
- [Home-Assistant-Konfiguration](grundlagen/konfiguration.md) – Aufbau der `configuration.yaml`, YAML-Einbindungen, Home-Assistant-Packages und Frontend-Themes
- [Raumklimasteuerung](grundlagen/raumklima.md) – Raumbezogene Heizungssteuerung mit Temperaturstufen, manuellen Anwesenheitsmodi, morgendlicher und mittagspausenbezogener Anwesenheit, Entlüftungsmodus, Fensterkontakten und Midea Portasplit
- [Solarsteuerung](grundlagen/solarsteuerung.md) – Dynamische AC-Leistungsregelung und wetterabhängige Mindest-SoC-Steuerung

### Apps & Integrationen

- [File editor](apps/file-editor.md) – Bearbeitung von YAML-Konfigurationsdateien, insbesondere auf Mobilgeräten
- [Freebox](apps/freebox.md) – Einbindung der Freebox zur Überwachung von Netzwerkgeräten
- [Integration Midea](apps/midea.md) – Einrichtung und Einbindung der Midea Portasplit in Home Assistant
- [Mosquitto broker](apps/mosquitto-broker.md) – Zentraler MQTT-Broker für die Kommunikation zwischen MQTT-Komponenten
- [MQTT](apps/mqtt.md) – Home-Assistant-Integration für die MQTT-Kommunikation
- [OwnTracks](apps/own-tracks.md) – Einrichtung der OwnTracks-Integration für die Standortübertragung
- [Samba share](apps/samba-share.md) – Bereitstellung des Backup-Verzeichnisses im lokalen Netzwerk
- [Shelly](apps/shelly.md) – Einbindung des Shelly 3EM zur Messung der Netzleistung
- [Studio Code Server](apps/studio-code-server.md) – Bearbeitung und Verwaltung der Home-Assistant-Konfiguration im Browser
- [Zendure](apps/zendure.md) – Einbindung der SolarFlow 800 Plus mit lokaler MQTT-Kommunikation
- [Zigbee2MQTT](apps/zigbee2mqtt.md) – Einbindung von Zigbee-Geräten über MQTT

### Dashboard-Tools

- [Button Card](dashboard-tools/button-card.md) – Individuell gestaltbare Dashboard-Karten mit zustandsabhängiger Darstellung und Aktionen
- [card-mod](dashboard-tools/card-mod.md) – Individuelle Gestaltung der Dashboard-Karten und farbliche Statusanzeigen
- [Config Template Card](dashboard-tools/config-template-card.md) – Dynamische Farbbereiche in den Batterie-Rundinstrumenten anhand des eingestellten und geplanten Mindest-SoC
- [Easy Floorplan Card](dashboard-tools/easy-floorplan-card.md) – Grafische Grundrissdarstellung mit zugeordneten Geräten, Sensoren und Betriebszuständen
- [Flex Table Card](dashboard-tools/flex-table-card.md) – Tabellarische Darstellung von Entitätsinformationen im Dashboard
- [Home Flow Card](dashboard-tools/home-flow-card.md) – Grafische Darstellung der Energieflüsse zwischen PV, Batterien, Haus und Netz

### Externe Systeme

- [DHCP-Zuweisungen in der Freebox](externe-systeme/freebox/dhcp-zuweisungen.md) – feste DHCP-Zuweisungen für die beteiligten Netzwerkgeräte
- [OwnTracks – Android](externe-systeme/mobilgeraete/own-tracks-android.md) – Konfiguration der Standortübertragung auf Android-Smartphones
- [OwnTracks – iOS](externe-systeme/mobilgeraete/own-tracks-ios.md) – Konfiguration der Standortübertragung auf iPhones
- [Windows-Backup-Synchronisation](externe-systeme/windows/backup-synchronisation.md) – automatische Übertragung der Backups auf einen Windows-PC und Synchronisierung mit Proton Drive

## Skripte und Konfigurationen

### Home Assistant

**Dashboard**

- [Dashboard](grundlagen/dashboard.md) – Allgemeiner Aufbau und Übersicht der Dashboard-Ansichten
- [Dashboard – Netzwerk](grundlagen/dashboard_netzwerk.md) – Überwachung der Netzwerkgeräte und des Backup-Status
- [Dashboard – Raumklima](grundlagen/dashboard-raumklima.md) – Darstellung und Bedienung der Raumklimasteuerung einschließlich Temperaturvorgaben mit Raumanzahl, Entlüftungsmodus und Anwesenheitsübersicht
- [Dashboard – Solar](grundlagen/dashboard-solar.md) – Überwachung der Solaranlage mit Statusanzeigen, Wetterinformationen und Energieflussdiagramm

**Automationen**

- [Aktualisierung OwnTracks Anwesenheit Home](skripte/home-assistant/automationen/aktualisierung-owntracks-anwesenheit-home.yaml) – Aktualisiert die normalen und erweiterten Anwesenheits-Helfer anhand der Prüf-Sensoren und der Radar-Auswertung
- [Aktualisierung OwnTracks Anwesenheit Mittagspause](skripte/home-assistant/automationen/aktualisierung-owntracks-anwesenheit-mittagspause.yaml) – Aktiviert den Mittagspausen-Anwesenheitsmerker werktags um 11 Uhr bei Raumklima-Modus `Automatik`, prüft ab 12:30 Uhr die Anwesenheit und deaktiviert den Merker bei Abwesenheit; spätestens um 13:30 Uhr wird er ausgeschaltet
- [Aktualisierung OwnTracks Anwesenheit Morgens](skripte/home-assistant/automationen/aktualisierung-owntracks-anwesenheit-morgens.yaml) – Aktiviert die Morgen-Anwesenheitsmerker um 22 Uhr und bei einem Home-Assistant-Neustart zwischen 22 und 04 Uhr nur im Modus `Automatik`. Zwischen 04 und 08 Uhr werden die Merker anhand des OwnTracks-Prüf-Sensors und des individuellen Raumklima-Anwesenheitsmodus aktualisiert. Um 08 Uhr werden alle Morgen-Anwesenheitsmerker ausgeschaltet.
- [Aktualisierung Radar Anwesenheit Home](skripte/home-assistant/automationen/aktualisierung-radar-anwesenheit-home.yaml) – Aktualisiert den Radar-Anwesenheits-Helfer mit 1 beziehungsweise 30 Minuten Verzögerung
- [Aktualisierung Status Home Office](skripte/home-assistant/automationen/aktualisierung-status-home-office.yaml) – Aktualisiert den Home-Office-Helfer anhand des WLAN-Geräte-Trackers eines Laptops
- [Aktualisierung des Windows-Sicherungszeitstempels](skripte/home-assistant/automationen/aktualisierung-windows-sicherung-zeitstempel.yaml) – Aktualisiert den Zeitpunkt der letzten erfolgreichen Windows-Sicherung
- [Heizung – Entlüftungsmodus (Beispiel)](skripte/home-assistant/automationen/heizung-enlueftungsmodus.yaml) – Deaktiviert die mit dem Label `heizung` gruppierten Raumheizungsautomationen zum Entlüften, setzt die Thermostat-Solltemperaturen auf 30 °C und die Ventilöffnungsgrade auf 100 %; aktiviert die Raumsteuerungen beim Beenden wieder.
- [Heizung – Geräteeinstellungen extern (Beispiel)](skripte/home-assistant/automationen/heizung-geraeteeinstellungen-extern_beispiel.yaml) – Beispiel zur Thermostatkonfiguration bei externer Temperaturmessung
- [Heizung – Geräteeinstellungen intern (Beispiel)](skripte/home-assistant/automationen/heizung-geraeteeinstellungen-intern-beispiel.yaml) – Beispiel zur Thermostatkonfiguration bei interner Temperaturmessung
- [Heizung – Raum (Beispiel)](skripte/home-assistant/automationen/heizung_raum_beispiel.yaml) – Beispiel einer raumbezogenen Heizungssteuerung
- [Heizung – Statuswechsel](skripte/home-assistant/automationen/heizung-statuswechsel.yaml) – Globale Aktivierung und Deaktivierung der Heizungssteuerung
- [Heizung – Temperaturvorgaben aktualisieren](skripte/home-assistant/automationen/heizung-temperaturvorgaben-aktualisieren.yaml) – Erneute Ausführung der Raumheizungsautomationen bei geänderten Temperaturvorgaben
- [Midea Portasplit – Heizbetrieb](skripte/home-assistant/automationen/midea-portasplit-heizbetrieb.yaml) – Übertragung der dynamisch berechneten Solltemperatur
- [Midea Portasplit – Modus](skripte/home-assistant/automationen/midea-portasplit-modus.yaml) – Betriebsmodus und SoC-abhängige Betriebsfreigabe
- [Zendure – Leistungsanpassung](skripte/home-assistant/automationen/zendure-leistungsanpassung.yaml) – Überträgt die berechneten AC-Sollwerte an beide Wechselrichter
- [Zendure – Mindest-SoC-Berechnung](skripte/home-assistant/automationen/zendure-mindest-soc-berechnung.yaml) – Berechnet die geplanten Mindest-SoC-Werte anhand der Wetterprognose
- [Zendure – Mindest-SoC-Übernahme](skripte/home-assistant/automationen/zendure-mindest-soc-uebernahme.yaml) – Übernimmt die geplanten Mindest-SoC-Werte unter Berücksichtigung der Batterieladestände
- [Zendure – Mindest-SoC-Unterschreitung](skripte/home-assistant/automationen/zendure-mindest-soc-unterschreitung.yaml) – Schaltet bei deutlicher Unterschreitung des Mindest-SoC und fehlender Ausgangsleistung auf INPUT um, lädt bis zum eingestellten Mindest-SoC und wechselt anschließend zurück auf OUTPUT
- [Zendure – MQTT-Reconnect nach HA-Neustart (Beispiel)](skripte/home-assistant/automationen/zendure-mqtt-reconnect-nach-ha-neustart_beispiel.yaml) – Beispiel zur Prüfung und Wiederherstellung der MQTT-Verbindung eines SolarFlow-Geräts nach einem Home-Assistant-Neustart

**Sensoren**

- [Backup-Anzeige](skripte/home-assistant/sensoren/backup_anzeige.yaml) – Template-Sensoren zur Darstellung der letzten erfolgreichen und der nächsten geplanten Home-Assistant-Sicherung sowie der letzten Windows-Sicherung
- [Mobilgeräte – Anwesenheits- und Home-Office-Helfer](skripte/home-assistant/sensoren/mobilgeraete.yaml) – Anonymisierte Beispieldefinitionen der normalen, erweiterten, morgendlichen und mittagspausenbezogenen Anwesenheits-Helfer, des Radar-Helfers, eines Home-Office-Helfers und eines Anwesenheits-Prüfsensors
- [Raumklimasteuerung](skripte/home-assistant/sensoren/raumklima.yaml) – Zentrale Heizungs-, Entlüftungs- und Midea-Helfer, drei raumbezogene Steuerungsbeispiele mit unterschiedlicher Berücksichtigung der Mittagspausen-Anwesenheit sowie die dynamische Solltemperatur der Midea Portasplit
- [Raumklima – Dashboard-Anzeige](skripte/home-assistant/sensoren/raumklima_dashboard.yaml) – Template-Sensoren für Heizungs- und Fensterzustände sowie sechs aggregierte Sensoren zur Raumanzahl anhand der aktuell an den Thermostaten gemeldeten Solltemperaturen und zur Erkennung ungültiger Werte
- [Solarsteuerung](skripte/home-assistant/sensoren/solarsteuerung.yaml) – Template-Sensoren und Helfer für Netzleistung, Hausverbrauch, PV-Leistung, Batteriewerte und dynamische AC-Leistungsverteilung
- [Zendure MQTT-Reconnect](skripte/home-assistant/sensoren/zendure_mqtt_reconnect.yaml) – Anonymisiertes Shell-Command-Beispiel zur erneuten Übermittlung der MQTT-Konfiguration an ein Zendure-Gerät

**Themes**

- [Angepasste Dashboard-Breite](skripte/home-assistant/themes/angepasste_breite.yaml) – Individuelle Themes zur Anpassung der maximalen Spaltenbreite

### Windows

- [Beispielkonfiguration](skripte/windows/config.example.ps1) – Vorlage für die lokale Konfiguration des PowerShell-Skripts
- [PowerShell-Skript](skripte/windows/home-assistant-backup.ps1) – Führt die Windows-Backup-Synchronisation aus

## Dokumentationsprinzip

Die Dokumentation bildet die tatsächlich eingesetzte Home-Assistant-Konfiguration ab. Die veröffentlichten YAML-Dateien können je nach Bereich vollständige Konfigurationsteile oder anonymisierte, repräsentative Beispiele enthalten.

Allgemeine Installations- und Konfigurationsschritte werden möglichst nicht dupliziert. Wenn Home Assistant oder ein anderes Projekt eine entsprechende offizielle Dokumentation bereitstellt, wird auf diese verwiesen.

Eigene Dokumentationen konzentrieren sich insbesondere auf:

- die verwendete Konfiguration
- eingesetzte Hardwarekomponenten
- individuelle Einstellungen und Entscheidungen
- Abweichungen von Standardeinstellungen
- Verknüpfungen zwischen Komponenten
- eigene Problemlösungen

Dadurch soll die Dokumentation möglichst übersichtlich und unabhängig von Änderungen an der Home-Assistant-Benutzeroberfläche bleiben.

## Hinweise

Die in dieser Dokumentation genannten Software- und Hardwareprodukte sowie Marken und Hersteller dienen ausschließlich der Information und Veranschaulichung. Ihre Nennung stellt keine Werbung oder ausdrückliche Empfehlung dar. Für die Nennung oder Darstellung der aufgeführten Produkte, Hersteller und Dienste erhalte ich keine Vergütung oder sonstige Gegenleistung.

Die Auswahl und Verwendung von Software und Hardware sollte grundsätzlich den individuellen Anforderungen hinsichtlich Sicherheit, Kompatibilität, Funktionsumfang und Budget entsprechen.

Die Verantwortung für die Auswahl, Installation und Verwendung der jeweiligen Produkte liegt beim Anwender.

Die hier bereitgestellten Konfigurationen und Anleitungen beziehen sich auf meine persönliche Home-Assistant-Installation und können nicht ohne Prüfung auf andere Systeme übertragen werden.

Zugangsdaten, Passwörter, API-Schlüssel und andere vertrauliche Informationen sind nicht Bestandteil der veröffentlichten Konfiguration.
