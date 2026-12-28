# Dashboard – Raumklima

Diese Dokumentation beschreibt die Ansicht **Klima** im eigenen Home-Assistant-Dashboard. Ziel ist es, den Zustand der Räume, die Wärmeversorgung und die für die Steuerung relevanten Informationen auf einen Blick erfassen zu können, ohne die einzelnen Geräteansichten öffnen zu müssen.

Die Ansicht ist als **Sections-Ansicht** mit dem Pfad `klima`, dem Symbol `mdi:home-thermometer` und maximal drei Spalten eingerichtet. Die eigentliche Raumklimasteuerung erfolgt unabhängig vom Dashboard über Template-Sensoren und Automationen.

## Aufbau

| Bereich | Darstellung |
| :--- | :--- |
| Grundriss | Easy Floorplan Card |
| Temperaturvorgaben und Raumanzahl | Markdown- und Tile-Karten |
| Vergleich der Temperaturmessungen | Markdown- und Tile-Karten |
| Globale Heizungssteuerung und Entlüftungsmodus | Tile-Karten |
| Midea Portasplit | Tile-Karten und Anzeige im Grundriss |
| Anwesenheitsmodi und Anwesenheitsübersicht | Tile-Karten |

## Grundriss

Die Easy Floorplan Card stellt die Räume, Wände, Fenster und Türen in einer zweidimensionalen Ansicht dar. In der produktiven Konfiguration werden die Etagen getrennt dargestellt. Die Repository-Version enthält mehrere Grundrissbereiche und Raumbeispiele mit anonymisierten Bezeichnungen. Sie dient der Darstellung der verwendeten Karten- und Sensorprinzipien, bildet aber nicht den tatsächlichen Gebäudegrundriss ab.

Durch die räumliche Zuordnung der Messwerte und Zustände lässt sich unmittelbar erkennen, welcher Raum beheizt wird, welche Temperatur dort herrscht und ob ein Fenster geöffnet ist.

### Raumtemperatur und Solltemperatur

Die Ist-Temperatur wird als Zahlenwert im jeweiligen Raum angezeigt. Je nach Temperaturquelle wird dazu entweder das Attribut `current_temperature` der Climate-Entität oder der Messwert eines externen Temperatursensors verwendet.

Die Solltemperatur wird über das Attribut `temperature` der Climate-Entität neben dem Heizungssymbol in Gelb (`#FFFF00`) dargestellt. Damit lässt sich die aktuelle Temperaturvorgabe von der gemessenen Raumtemperatur unterscheiden.

### Heizungszustand

Für die farbliche Darstellung wird ein separater Template-Sensor verwendet. Die Dashboard-Konfiguration referenziert dafür beispielsweise `sensor.heizung_raum_beispiel_1_steuerung_anzeige`.

Der Sensor wertet den Betriebsmodus und den gemeldeten Heizungszustand (`running_state`, ersatzweise `hvac_action`, wenn `running_state` nicht vorhanden ist) aus. Dadurch wird nicht lediglich angezeigt, ob die Heizung grundsätzlich eingeschaltet ist, sondern auch, ob der Thermostat aktuell Heizbedarf meldet.

| Zustand | Farbe | Bedeutung |
| :--- | :--- | :--- |
| `off` | Grau (`#A0A0A0`) | Heizungssteuerung oder Thermostat ausgeschaltet |
| `idle` | Blau (`#3498DB`) | Thermostat aktiv, aktuell kein Heizbedarf gemeldet |
| `heat` | Rot (`#FF0000`) | Thermostat meldet aktiven Heizbetrieb |
| `unknown` | Weiß (`#FFFFFF`) | Heizungszustand nicht eindeutig bestimmbar |

Bei global deaktivierter Heizungssteuerung werden die Heizungssymbole einschließlich ihrer Solltemperaturen ausgeblendet. Die Ist-Temperaturen bleiben sichtbar.

Die Anzeige gibt den gemeldeten Zustand des Thermostats wieder. Sie ist keine Messung des tatsächlichen Heizwasserdurchflusses oder des Brennerzustands der Gastherme.

### Fenster und Türen

Geöffnete Fenster und Türen werden im Grundriss rot (`#E74C3C`) hervorgehoben. Die Darstellung erfolgt anhand der zugeordneten Kontaktsensoren.

Eine Besonderheit ist das Fenster mit der installierten Midea Portasplit. Da dieses während der Installation geöffnet bleiben kann, würde eine direkte Anzeige des physischen Kontakts dauerhaft ein geöffnetes Fenster signalisieren.

Deshalb wird hierfür der Template-Binärsensor `binary_sensor.kontakt_fenster_esszimmer_gross_anzeige` verwendet. Er übernimmt den geöffneten Zustand des physischen Kontakts nur bei der Betriebsoption `Demontiert`. In allen anderen Betriebsoptionen meldet der Anzeigesensor `off`.

Die Anzeige beschreibt damit den für diese Konfiguration relevanten Fensterzustand und nicht in jedem Betriebsmodus die tatsächliche mechanische Fensterposition.

## Temperaturvorgaben und Raumanzahl

Die zentralen Temperaturvorgaben werden in drei Spalten dargestellt: Name, Temperatur und Anzahl. Für jede der fünf Vorgaben zeigt ein zusätzlicher Template-Sensor, wie viele Heizkörperthermostate aktuell die entsprechende Solltemperatur melden. Grundlage ist das Attribut `temperature` der jeweiligen Climate-Entität.

| Vorgabe | Temperatur-Entität | Anzahl-Sensor |
| :--- | :--- | :--- |
| Minimum | `input_number.heizung_temperatur_minimum` | `sensor.heizung_anzahl_temperatur_minimum` |
| Modus Abwesend | `input_number.heizung_temperatur_modus_abwesend` | `sensor.heizung_anzahl_temperatur_modus_abwesend` |
| Abgesenkt Stufe 1 | `input_number.heizung_temperatur_abgesenkt_stufe_1` | `sensor.heizung_anzahl_temperatur_abgesenkt_stufe_1` |
| Abgesenkt Stufe 2 | `input_number.heizung_temperatur_abgesenkt_stufe_2` | `sensor.heizung_anzahl_temperatur_abgesenkt_stufe_2` |
| Standard | `input_number.heizung_temperatur_standard` | `sensor.heizung_anzahl_temperatur_standard` |

Die zusätzliche Anzeige „Ungültiger Wert“ verwendet `sensor.heizung_anzahl_temperatur_ungueltig`. Sie zählt die Heizkörperthermostate, deren aktuell gemeldete Solltemperatur keiner der fünf definierten Temperaturvorgaben entspricht. Auch fehlende oder nicht verfügbare Temperaturwerte werden als ungültig gezählt. Bei einem Wert größer als null werden Beschriftung und Zahlenwert rot hervorgehoben.

Die Zählsensoren befinden sich im separaten Package `raumklima_dashboard.yaml`. Sie werten direkt das Attribut `temperature` der Climate-Entitäten aus. Da die Übertragung der Temperaturvorgaben an die Heizkörperthermostate zeitverzögert erfolgt, ändern sich die Anzahlen erst nach der Übertragung. Dadurch stimmen die Werte mit den im Grundriss angezeigten Solltemperaturen überein.

Die GitHub-Beispieldatei berücksichtigt die elf im Dashboard dargestellten Thermostat-Entitäten. In der eigenen Installation müssen alle zu berücksichtigenden Heizkörperthermostate in den sechs Zählsensoren enthalten sein.

## Globale Heizungssteuerung

| Anzeige | Entität | Funktion |
| :--- | :--- | :--- |
| Heizung | `input_boolean.status_heizung` | Globale Heizungssteuerung; Umschalten durch Antippen |
| Entlüftungsmodus | `input_boolean.status_heizung_enlueftungsmodus` | Aktiviert beziehungsweise beendet den Entlüftungsmodus zum Entlüften der Heizkörper |

Bei aktivierter Heizungssteuerung wird die Heizungs-Kachel gelb (`#F4D03F`) mit schwarzer Schrift dargestellt. Bei deaktivierter Steuerung bleibt der Hintergrund transparent.

Die Entlüftungsmodus-Kachel wird bei Aktivierung rot (`#E74C3C`) mit weißer Schrift dargestellt. Im deaktivierten Zustand bleibt der Hintergrund transparent. Die zugehörige Automation stoppt die mit dem Label `heizung` gruppierten Raumheizungsautomationen, setzt die Thermostat-Solltemperaturen auf 30 °C und öffnet die Heizkörperventile auf 100 %. Beim Beenden des Entlüftungsmodus werden die Raumheizungsautomationen wieder aktiviert und nach zehn Sekunden erneut ausgelöst.

## Midea Portasplit

Die Betriebsoption wird über `input_select.option_midea_portasplit` angezeigt. Durch Antippen der Kachel wird mit `input_select.select_next` zyklisch zur nächsten Option gewechselt.

Die farbliche Darstellung unterscheidet die gewählte Option von der tatsächlichen Betriebsfreigabe:

| Bedingung | Darstellung |
| :--- | :--- |
| Betriebsoption `Demontiert` | Grau (`#9E9E9E`) |
| Betriebsfreigabe aktiv (`input_boolean.status_midea_portasplit` ist `on`) | Gelb (`#F4D03F`) mit schwarzer Schrift |
| Sonstige Zustände | Transparenter Hintergrund |

Die graue Darstellung bei `Demontiert` hat bei der Hintergrundfarbe Vorrang.

Bei aktiver Betriebsfreigabe erscheinen zusätzlich die gemessene Innentemperatur (`sensor.klimaanlage_portasplit_innentemperatur`) und die berechnete Solltemperatur (`sensor.midea_portasplit_solltemperatur`).

Im Grundriss wird die Midea Portasplit durch ein Klimaanlagensymbol mit der berechneten Solltemperatur dargestellt. Bei aktiver Freigabe ist das Symbol rot. Die Anzeige wird ausgeblendet, wenn die globale Heizungssteuerung oder die Midea-Betriebsfreigabe deaktiviert ist.

Die Betriebsfreigabe ist nicht mit einer bestätigten Kompressoraktivität gleichzusetzen. Auch die berechnete Solltemperatur ist nicht zwingend der vom Gerät bestätigte Sollwert. Die Modusauswahl enthält bereits die Option `Kühlen`; daraus ergibt sich jedoch noch keine automatisierte Raumkühlung.

## Vergleich der Temperaturmessungen

Bei Verwendung externer Temperatursensoren dient diese Übersicht der Kontrolle der Temperaturübertragung an die Heizkörperthermostate. Dazu wird der vom Heizkörperthermostat gemeldete lokale Temperaturwert mit dem Messwert des zugeordneten externen Temperatursensors verglichen.

Die Übersicht wird aus Markdown- und Tile-Karten aufgebaut. Die Dashboard-Konfiguration enthält mehrere Raumzeilen, darunter drei anonymisierte Beispielräume.

| Spalte | Bedeutung | Beispiel |
| :--- | :--- | :--- |
| Raum | Aus dem Gerätenamen abgeleitete Raumbezeichnung | Raum Beispiel 1 |
| Heizung | Vom Heizkörperthermostat gemeldete lokale Temperatur | `sensor.heizung_raum_beispiel_1_local_temperature` |
| Thermostat | Aktueller Messwert des externen Temperatursensors | `sensor.thermostat_raum_beispiel_1_temperature` |
| Update | Letzte Aktualisierung des vom Heizkörperthermostat gemeldeten Temperaturwerts (`last_updated`) | `sensor.heizung_raum_beispiel_1_local_temperature` |

Abweichungen zwischen den beiden Temperaturwerten werden farblich hervorgehoben. Zusätzlich wird der letzte Aktualisierungszeitpunkt des externen Temperaturwerts am Heizkörperthermostat angezeigt.

Die Kombination aus farblicher Kennzeichnung und Aktualisierungszeitpunkt ermöglicht eine schnelle Erkennung von Temperaturabweichungen sowie möglichen Verzögerungen oder Störungen bei der Temperaturübertragung.

Bei einer erneuten Übertragung eines unveränderten Temperaturwerts muss sich der angezeigte Aktualisierungszeitpunkt nicht zwangsläufig ändern.

## Anwesenheitsmodi und Anwesenheitsübersicht

### Raumbezogene Anwesenheitsmodi

Für jede der fünf Personen wird eine eigene Kachel zur Auswahl des individuellen Anwesenheitsmodus angezeigt. Die Kacheln verwenden die jeweiligen `input_select.raumklima_anwesenheit_person*`-Entitäten.

Durch Antippen wird die Aktion `input_select.select_next` ausgeführt und zur nächsten verfügbaren Option gewechselt.

| Modus | Darstellung |
|---|---|
| `Automatik` | Transparenter Hintergrund, weiße Schrift |
| `Anwesend` | Gelber Hintergrund (`#F4D03F`), schwarze Schrift |
| `Abwesend` | Grauer Hintergrund (`#9E9E9E`), schwarze Schrift |

### Anwesenheitsübersicht

Die Anwesenheitsübersicht zeigt fünf Haussymbole für die jeweiligen Personen. Die Kacheln verwenden die normalen Anwesenheits-Helfer als Entitäten. Die Farbe der Symbole wird anhand der zugehörigen Anwesenheits-Prüfsensoren bestimmt.

| Zustand beziehungsweise Bedingung | Farbe |
|---|---|
| `home` | Grün (`#4CAF50`) |
| `Home_Erweitert` | Gelb (`#F1C40F`) |
| Andere Zustände | Grau (`#9E9E9E`) |
| Home Office aktiv (Person 2) | Blau (`#3498DB`) |
| Mittagspausen-Merker aktiv (Person 4) | Blau (`#3498DB`) |

Für Person 2 wird zusätzlich der Home-Office-Helfer `input_boolean.home_office_person2` ausgewertet. Ist dieser eingeschaltet, wird das Symbol unabhängig vom OwnTracks-Prüfsensor blau dargestellt. Andernfalls gelten die normalen Farben anhand des jeweiligen Prüf-Sensors.

Für Person 4 wird zusätzlich der Mittagspausen-Merker `input_boolean.anwesend_person4_mittagspause` ausgewertet. Ist dieser eingeschaltet, wird das Symbol ebenfalls blau dargestellt. Diese Farbe hat Vorrang vor den normalen Farben des OwnTracks-Prüfsensors.

Für die übrigen Personen erfolgt die Farbdarstellung ausschließlich anhand des zugehörigen Anwesenheits-Prüfsensors.

Die erweiterten Anwesenheits-Helfer werden in dieser Ansicht nicht separat dargestellt.

Die Symbole der Anwesenheitsübersicht dienen ausschließlich der Anzeige; ihre Tippaktionen sind deaktiviert.

Die Darstellung zeigt die globale Anwesenheit und den Home-Office-Status. Sie bildet nicht die individuell für jeden Raum berechnete Anwesenheit ab.

## Darstellung und Anpassung

Die Easy Floorplan Card übernimmt die räumliche Darstellung. Die zusätzlichen Tile- und Markdown-Karten werden mit `card-mod` optisch angepasst, beispielsweise durch transparente Hintergründe, entfernte Rahmen und zustandsabhängige Farben.

Für weitere Räume können die Grundrisselemente, Messwertanzeigen und der Heizungs-Anzeigesensor entsprechend ergänzt werden. Die anonymisierte Sensor-Konfiguration enthält bewusst nur ein Beispiel für den Heizungs-Anzeigesensor und den besonderen Fenster-Anzeigesensor.

## Funktionsprüfung

Nach Anpassungen der Ansicht sollten die Zuordnung der Messwerte, die Heizungsfarben, die Fensteranzeige in den unterschiedlichen Midea-Betriebsoptionen, die Sichtbarkeit der Solltemperaturen sowie die Anwesenheitsfarben einschließlich des Mittagspausen-Status geprüft werden. Zusätzlich sind die fünf Raumanzahl-Sensoren, die Übereinstimmung ihrer Werte mit den Solltemperaturen im Grundriss nach erfolgter Übertragung sowie die rot markierte Anzeige bei ungültigen Werten zu kontrollieren.Auch die Bedienaktionen für den globalen Heizungsstatus, den Entlüftungsmodus und die Midea-Betriebsoption sollten geprüft werden.

## 🔗 Verwendung & Verknüpfungen

- [Anwesenheitserkennung](anwesenheitserkennung.md) – Anwesenheitserkennung über OwnTracks und Radar, Home-Office-Erkennung sowie normale, erweiterte, morgendliche und mittagspausenbezogene Anwesenheits-Helfer
- [Dashboard](dashboard.md) – Übersicht der Dashboard-Ansichten und verwendeten Erweiterungen
- [Raumklimasteuerung](raumklima.md) – Raumbezogene Heizungssteuerung mit Zeitfenstern, morgendlicher, mittagspausenbezogener und tageszeitabhängiger Anwesenheit, Fensterkontakten und Midea Portasplit einschließlich Ablaufdiagramm der Heizungsregelung

---

[⬅️ Zurück zur Übersicht](../README.md)
