# Raumklimasteuerung

Diese Dokumentation beschreibt das Gesamtkonzept und die Steuerungslogik der eigenen Home-Assistant-Raumklimasteuerung. Die Heizungssteuerung berücksichtigt Anwesenheit, Fenster- und Türkontakte, individuelle Zeitfenster sowie den Ladezustand der Zendure-Batterien beim Einsatz der Midea Portasplit.

Die Midea Portasplit wird derzeit zur Unterstützung der Heizung eingesetzt. Die Auswahl und Umschaltung in den Kühlmodus ist bereits vorhanden; eine automatisierte Raumkühlungsregelung ist noch nicht umgesetzt.

## Ausgangssituation und Ziel

Eine reine Zeitsteuerung berücksichtigt nicht, ob ein Raum tatsächlich benötigt wird. Eine ausschließlich anwesenheitsabhängige Steuerung würde dagegen beispielsweise morgens vor dem Verlassen des Hauses oder während des Home Office auch ungenutzte Räume aufheizen. Deshalb kombiniert die Raumklimasteuerung Zeitfenster mit einer raumbezogenen Anwesenheitsauswertung.

Ziel ist es, Wärme bedarfsgerecht bereitzustellen, unnötiges Heizen zu vermeiden und trotzdem rechtzeitig eine angenehme Raumtemperatur zu erreichen. Die Temperaturvorgaben werden zentral eingestellt; jeder Raum entscheidet anhand seiner eigenen Nutzungsbedingungen, welche Vorgabe anzuwenden ist. Zusätzlich kann die Midea Portasplit gespeicherte Solarenergie zum Heizen nutzen.

## Aufbau und Regelablauf

- **SONOFF TRVZB:** Heizkörperthermostate mit interner oder externer Temperaturmessung.
- **Temperatur- und Feuchtigkeitssensoren:** Erfassung des Raumklimas; externe Temperaturwerte können an die Heizkörperthermostate übertragen werden. Die Luftfeuchtigkeit ist keine Eingangsgröße der hier beschriebenen Heizungslogik.
- **Fenster- und Türkontakte:** Berücksichtigung geöffneter Kontakte.
- **Anwesenheits-Helfer:** Raumbezogene Auswertung der Anwesenheit, gegebenenfalls des Home-Office-Status und zusätzlicher zeitlich begrenzter Merker wie der Mittagspausen-Anwesenheit.
- **Midea Portasplit:** Ergänzender Heizbetrieb mit SoC-abhängiger Freigabe und Solltemperatur.
- **Helfer, Template-Sensoren und Automationen:** Berechnung und Umsetzung der Steuerungszustände.

```text
  Anwesenheit + Kontakte + Zeitfenster + globale Helfer
                         |
                         v
             Raumbezogener Steuerungssensor
                         |
                         v
                  Heizungsautomation
                         |
                         v
               Heizkörperthermostat

  Zendure-SoC + Betriebsoption --> Midea-Modusautomation
                                          |
                                          v
                                   Midea-Freigabe
                                          |
                     +--------------------+-------------------+
                     v                                        v
           Raumbezogene Steuerung                Midea-Heizautomation
                                                              ^
                                          Dynamische Midea-Solltemperatur
```

## Helfer und Template-Sensoren

Die globalen Heizungs- und Midea-Helfer sowie die raumbezogenen Steuerungssensoren sind im Package `raumklima.yaml` zusammengefasst.

| Helfer | Funktion |
| --- | --- |
| `input_boolean.status_heizung` | Globale Heizungsfreigabe |
| `input_boolean.status_heizung_enlueftungsmodus` | Aktiviert beziehungsweise beendet den Entlüftungsmodus zum Entlüften der Heizkörper |
| `input_boolean.status_midea_portasplit` | Betriebsfreigabe der Portasplit |
| `input_number.heizung_temperatur_minimum` | Minimale Solltemperatur (0–15 °C), beispielsweise bei geöffnetem Fenster oder aktiver Midea-Unterstützung |
| `input_number.heizung_temperatur_abgesenkt_stufe_1` | Erste Absenkungsstufe (0–30 °C), insbesondere bei Anwesenheit nur innerhalb der erweiterten Zone nach dem Tagesfenster |
| `input_number.heizung_temperatur_abgesenkt_stufe_2` | Zweite Absenkungsstufe (0–30 °C), unter anderem für Nacht und stärkere Abwesenheitsabsenkung |
| `input_number.heizung_temperatur_modus_abwesend` | Individuelle Solltemperatur bei manuellem Anwesenheitsmodus `Abwesend` (0–20 °C) |
| `input_number.heizung_temperatur_standard` | Standard-Solltemperatur (0–30 °C) |
| `input_select.option_midea_portasplit` | Kühlen, Heizen, Aus oder Demontiert |
| `input_select.raumklima_anwesenheit_beispiel` | Beispiel für den individuellen Anwesenheitsmodus: Automatik, Anwesend oder Abwesend |

Die normalen, erweiterten, morgendlichen und mittagspausenbezogenen Anwesenheits-Helfer werden separat in `mobilgeraete.yaml` definiert. Die Raumklimasteuerung verwendet die jeweils benötigten Helfer als Eingangsgrößen für ihre Anwesenheitsauswertung.

Für jede in der Raumklimasteuerung berücksichtigte Person kann ein eigener Anwesenheitsmodus-Helfer verwendet werden. Damit lässt sich die Anwesenheitsauswertung für die Raumklimasteuerung unabhängig von der eigentlichen Anwesenheitserkennung beeinflussen.

Die GitHub-Beispiele verwenden für die Anwesenheitsauswertung eine einzelne anonymisierte Beispielperson. Dazu gehört auch ein eigener Mittagspausen-Merker. Die zusätzlichen personenbezogenen Helfer der produktiven Konfiguration werden entsprechend dem jeweiligen Personenbedarf angelegt.

Die Temperaturvorgaben sind in Schritten von 1 °C einstellbar. Die tatsächlichen Gerätegrenzen sind zusätzlich zu berücksichtigen.

Die GitHub-Beispieldatei enthält drei unterschiedliche raumbezogene Steuerungssensoren sowie den Sensor `sensor.midea_portasplit_solltemperatur`.

Die drei Raumsteuerungssensoren zeigen unterschiedliche Konfigurationsvarianten:

- Heizung Raum Beispiel: Steuerung ohne Midea PortaSplit; die Mittagspausen-Anwesenheit der Beispielperson wird in gemeinsam genutzten Räumen nicht berücksichtigt.
- Heizung Raum Beispiel mit Midea: Steuerung mit Midea PortaSplit und mehreren Fensterkontakten.
- Heizung Raum Beispiel mit Mittagspausen-Anwesenheit: Steuerung ohne Midea PortaSplit, bei der der Mittagspausen-Merker im eigenen Raum als zusätzliche Anwesenheit berücksichtigt wird.

Die Raumsteuerungssensoren liefern entweder `off` oder direkt die Entity-ID des zu verwendenden Temperaturhelfers. Die Heizungsautomation liest den Zahlenwert anschließend aus diesem Helfer. Der Midea-Sensor liefert dagegen weiterhin direkt einen numerischen Temperaturwert in °C.

Die Beispiele stellen keine vollständige Kopie sämtlicher produktiver Raumkonfigurationen dar.

## Raumbezogene Heizungslogik

Die Einstellungen am Anfang jedes Steuerungstemplates trennen die individuellen Nutzungsbedingungen eines Raumes von der gemeinsamen Entscheidungslogik. Dadurch lässt sich dieselbe Steuerung für unterschiedlich genutzte Räume einsetzen.

### Arbeits- und Wochenendtage

Nicht jeder Bewohner hat dieselben Arbeitszeiten oder freien Tage. Deshalb werden die Tage für die morgendliche und normale Anwesenheitsauswertung sowie die Tage mit einem abweichenden Ende der Nachtabsenkung unabhängig voneinander je Raum festgelegt.

| Einstellung | Bedeutung |
| --- | --- |
| `arbeitstage` | Tage, an denen im Automatik-Modus die morgendliche und die normale Anwesenheitsauswertung innerhalb der Home-Zone für die jeweiligen Zeitfenster verwendet werden. |
| `wochenendtage` | Tage, an denen statt des regulären Endes der Nachtabsenkung das abweichende Ende verwendet wird. Diese Einstellung beeinflusst ausschließlich das Ende der Nachtabsenkung. |

Die Nummerierung entspricht `now().weekday()`: Montag = `0`, Dienstag = `1`, Mittwoch = `2`, Donnerstag = `3`, Freitag = `4`, Samstag = `5`, Sonntag = `6`. Beispielsweise steht `[0, 1, 2, 3, 4]` für Montag bis Freitag und `[5, 6]` für Samstag und Sonntag. Die Listen sind unabhängig voneinander anpassbar und müssen nicht dem üblichen Arbeitswochenmodell entsprechen.

### Nachtabsenkung

Während der Nacht wird unabhängig von der Anwesenheit eine niedrigere Solltemperatur verwendet. Ein abweichendes Ende ermöglicht es, an freien Tagen später mit dem Aufheizen zu beginnen.

| Einstellung | Bedeutung |
| --- | --- |
| `nacht_start` | Beginn der Nachtabsenkung, beispielsweise `22` für 22:00 Uhr. |
| `nacht_ende` | Reguläres Ende der Nachtabsenkung, beispielsweise `5` für 05:00 Uhr. |
| `nacht_ende_wochenende` | Abweichendes Ende an den unter `wochenendtage` festgelegten Tagen, beispielsweise `8` für 08:00 Uhr. |

Das Template prüft die Uhrzeit über Mitternacht hinweg. Die Nachtabsenkung hat Vorrang vor der Morgen- und Tagesabsenkung.

### Morgendliche Anwesenheitsauswertung

Der Morgen-Anwesenheitsmerker beeinflusst das effektive Ende der Nachtabsenkung. Er wird nicht mehr als separates Temperaturkriterium zwischen Nachtende und `absenkung_start` ausgewertet.

Die Raumsteuerung berechnet `nacht_ende_aktiv` anhand folgender Bedingung:

```jinja2
{% set nacht_ende_aktiv =
  nacht_ende_wochenende
  if now().weekday() in wochenendtage or not anwesend_morgen
  else nacht_ende
%}
```

An den unter `wochenendtage` festgelegten Tagen gilt immer `nacht_ende_wochenende`. An den übrigen Tagen gilt das reguläre `nacht_ende` nur dann, wenn mindestens ein berücksichtigter Morgen-Anwesenheitsmerker aktiv ist. Ist kein Morgen-Merker aktiv, wird die Nachtabsenkung bis zum abweichenden Ende verlängert.

Die Morgen-Anwesenheitsmerker werden durch eine separate Automation verwaltet:

- Um 22:00 Uhr wird jeder Merker eingeschaltet, wenn der individuelle Raumklima-Anwesenheitsmodus der Person `Automatik` ist. Bei `Anwesend` oder `Abwesend` wird er ausgeschaltet.
- Bei einem Home-Assistant-Neustart zwischen 22:00 und 04:00 Uhr erfolgt dieselbe modusabhängige Zuordnung.
- Zwischen 04:00 und 08:00 Uhr führen Änderungen des Anwesenheits-Prüfsensors zur Aktualisierung: `home` schaltet den Merker bei Modus `Automatik` ein; jeder andere Sensorzustand, beispielsweise `not_home`, `Home_Erweitert`, `unknown` oder `unavailable`, schaltet ihn aus.
- Änderungen des individuellen Anwesenheitsmodus werden ebenfalls berücksichtigt. Zwischen 22:00 und 04:00 Uhr wird der Merker allein anhand des Modus gesetzt. Zwischen 04:00 und 08:00 Uhr wird er nur eingeschaltet, wenn der Modus `Automatik` und der aktuelle Prüf-Sensorzustand `home` ist; andernfalls wird er ausgeschaltet.
- Um 08:00 Uhr werden alle Morgen-Anwesenheitsmerker ausgeschaltet.

Beim Statuswechsel des Prüf-Sensors auf `home` wird der Merker nur dann eingeschaltet, wenn der Anwesenheitsmodus `Automatik` ist. Befindet sich die Person bereits in einem anderen Modus, nimmt dieser Statuszweig keine Änderung vor; der Moduswechsel selbst schaltet den Merker aus.

Beim Erreichen von 04:00 Uhr erfolgt keine zusätzliche automatische Prüfung bereits bestehender Sensorzustände. Eine Prüfung erfolgt bei einem späteren Status- oder Moduswechsel oder bei einem Home-Assistant-Neustart innerhalb des Zeitfensters.

Für Räume, die keinen eigenen Morgen-Anwesenheitsmerker verwenden, wird `anwesend_morgen` im Steuerungstemplate fest auf `false` gesetzt. Dadurch wird `nacht_ende_aktiv` an normalen Wochentagen ebenfalls auf `nacht_ende_wochenende` verlängert. Dies ist in der Midea-Beispielvariante dargestellt.

### Mittagspausen-Anwesenheitsauswertung

Für eine Person wird zusätzlich ein separater Mittagspausen-Anwesenheitsmerker verwendet. Er wird werktags um 11:00 Uhr durch eine eigene Automation eingeschaltet, wenn der individuelle Raumklima-Anwesenheitsmodus auf `Automatik` steht. Um 12:30 Uhr wird der aktuelle Anwesenheitsstatus geprüft. `not_home` und `Home_Erweitert` gelten dabei als Abwesenheit und schalten den Merker aus. Zwischen 12:30 und 13:30 Uhr führen entsprechende Zustandsänderungen ebenfalls zum Ausschalten. Spätestens um 13:30 Uhr wird der Merker unabhängig vom Anwesenheitsstatus zurückgesetzt.

Der Mittagspausen-Merker wird nicht pauschal in allen Räumen gleich ausgewertet:

- **Gemeinsam genutzte Räume:** Im Modus `Automatik` wird die betreffende Person während der Mittagspause aus der normalen Anwesenheitsauswertung herausgenommen. Ihre Anwesenheit zählt dort nur, wenn der normale Anwesenheits-Helfer `on` und der Mittagspausen-Merker `off` ist. Andere Personen werden weiterhin unabhängig berücksichtigt.
- **Eigenes Zimmer:** Im Modus `Automatik` wird der Mittagspausen-Merker mit einer ODER-Verknüpfung zur normalen Anwesenheit addiert. Das Zimmer wird dadurch auch während der aktiven Mittagspause als belegt berücksichtigt.

Die beiden Muster sind in `raumklima.yaml` anhand der anonymisierten Beispielperson dargestellt. Der Merker verändert nicht die normalen oder erweiterten OwnTracks-Anwesenheits-Helfer.

### Tagesabsenkung und Anwesenheit

Während der üblichen Abwesenheitszeiten soll nur geheizt werden, wenn der betreffende Raum für anwesende Personen relevant ist. Gleichzeitig soll die Heizung rechtzeitig vor der erwarteten Rückkehr wieder auf Standardtemperatur wechseln, ohne erst auf die tatsächliche Ankunft warten zu müssen.

| Einstellung | Bedeutung |
| --- | --- |
| `absenkung_start` | Beginn des Tageszeitfensters in ganzen Stunden. An Arbeitstagen entscheidet innerhalb dieses Fensters die normale Anwesenheit innerhalb der Home-Zone über Standard- oder abgesenkte Temperatur. Das Ende der Nachtabsenkung wird separat über `nacht_ende` beziehungsweise `nacht_ende_wochenende` und den Morgen-Anwesenheitsmerker bestimmt. |
| `absenkung_ende` | Ende des Zeitfensters (exklusive). Danach wird die erweiterte Anwesenheit für die Temperaturentscheidung berücksichtigt. |
| `anwesend_morgen` | Logische Auswertung der Morgen-Anwesenheitsmerker. Bestimmt an Nicht-Wochenendtagen, ob das reguläre oder das verlängerte Ende der Nachtabsenkung gilt. |
| `anwesend_home` | Logische Auswertung der normalen Anwesenheit innerhalb der Home-Zone. |
| `anwesend_home_erweitert` | Logische Auswertung der Anwesenheit innerhalb der Home-Zone oder der erweiterten Zone. |

Im Automatik-Modus richtet sich die Anwesenheitsauswertung nach den definierten `arbeitstage` und dem jeweiligen Zeitfenster:

- An Tagen mit aktivem Morgen-Anwesenheitsmerker endet die Nachtabsenkung regulär zu `nacht_ende`; ist kein Morgen-Merker aktiv, endet sie erst zu `nacht_ende_wochenende`.
- Zwischen `absenkung_start` und `absenkung_ende` entscheidet im Automatik-Modus an Arbeitstagen die normale Anwesenheit innerhalb der Home-Zone: fehlt sie, wird Stufe 2 verwendet.
- Ab `absenkung_ende` sowie an Tagen außerhalb von `arbeitstage` wird zuerst die erweiterte Anwesenheit berücksichtigt. Fehlt auch diese, gilt Stufe 2; ist nur die normale Home-Zone nicht belegt, gilt Stufe 1.

Die Anwesenheit im Haus ist nicht automatisch mit dem Wärmebedarf jedes Raumes gleichzusetzen. In gemeinsam genutzten Räumen können mehrere Personen berücksichtigt werden, in individuell genutzten Räumen nur die jeweiligen Nutzer.

In der produktiven Raumklimasteuerung wird der Home-Office-Status bei den dafür vorgesehenen Raumsteuerungssensoren berücksichtigt. Die Person mit aktivem Home-Office-Status wird dort aus der Anwesenheitsauswertung ausgeschlossen.

Der Home-Office-Helfer `input_boolean.home_office_person2` ist in `mobilgeraete.yaml` definiert.

Die reduzierte GitHub-Beispieldatei `raumklima.yaml` enthält diese Verknüpfung bewusst nicht. Sie zeigt die Anwesenheitsauswertung anhand der allgemeinen Beispiel-Helfer `input_boolean.anwesend_beispiel` und `input_boolean.anwesend_beispiel_erweitert`.

### Manuelle Anwesenheitsmodi

Über die `input_select.raumklima_anwesenheit_*`-Helfer kann der automatische Anwesenheitsmodus raumbezogen beeinflusst werden.

In der produktiven Konfiguration werden abhängig vom jeweiligen Raum die relevanten Personen berücksichtigt. Die GitHub-Beispieldatei verwendet dafür nur den generischen Helfer `input_select.raumklima_anwesenheit_beispiel`.

| Raum | Berücksichtigte Personen |
| --- | --- |
| Raum 1 | Person 1 bis Person 5 |
| Raum 2 | Person 1 und Person 2 |
| Raum 3 | Person 3 |

Die Modusauswertung erfolgt nach folgender Priorität:

| Bedingung | Ausgewählter Modus |
| --- | --- |
| Mindestens eine berücksichtigte Person steht auf `Anwesend` | `Anwesend` |
| Alle berücksichtigten Personen stehen auf `Abwesend` | `Abwesend` |
| Keine der beiden Bedingungen trifft zu | `Automatik` |

Im Modus `Automatik` gelten die raumbezogenen Zeit- und Anwesenheitsbedingungen.

Im Modus `Anwesend` wird unabhängig vom normalen Zeitplan zwischen drei Temperaturvorgaben unterschieden: Ist keine relevante Person innerhalb der erweiterten Zone anwesend, gilt Stufe 2. Ist die erweiterte Zone belegt, die normale Home-Zone jedoch nicht, gilt Stufe 1. Bei normaler Anwesenheit gilt die Standardtemperatur.

Im Modus `Abwesend` wird ausschließlich der separate Helfer `input_number.heizung_temperatur_modus_abwesend` verwendet. Dieser Modus hat in der Steuerungspriorität Vorrang vor der Nacht- und Anwesenheitslogik.

#### Beispiel eines Arbeitstages

Die folgende Übersicht verdeutlicht das Zusammenspiel anhand der Beispielzeitfenster (Nachtabsenkung 22–05 Uhr, Tagesabsenkung 07–15 Uhr).

| Zeitraum | Raum mit Morgen-Anwesenheitsmerker | Raum ohne Morgen-Anwesenheitsmerker |
| --- | --- | --- |
| 00:00–05:00 | Stufe 2 | Stufe 2 |
| 05:00–07:00 | Bei aktivem Morgen-Merker endet die Nachtabsenkung um 05:00 Uhr; bei inaktivem Merker erst um 08:00 Uhr | Stufe 2 bis 08:00 Uhr |
| 07:00–08:00 | Bei aktivem Morgen-Merker gilt die Tageslogik; bei inaktivem Morgen-Merker weiterhin Stufe 2 | Stufe 2 |
| 08:00–15:00 | Standard bei normaler Anwesenheit, sonst Stufe 2 | Standard bei normaler Anwesenheit, sonst Stufe 2 |
| 15:00–22:00 | Standard bei normaler Home-Anwesenheit, Stufe 1 bei ausschließlich erweiterter Anwesenheit, sonst Stufe 2 | Standard bei normaler Home-Anwesenheit, Stufe 1 bei ausschließlich erweiterter Anwesenheit, sonst Stufe 2 |
| 22:00–24:00 | Stufe 2 | Stufe 2 |

Die Übersicht zeigt die berechneten Temperaturvorgaben im Automatik-Modus und ohne Schaltverzögerungen. Sie setzt eine aktivierte Heizung, geschlossene relevante Kontakte und keine Midea-Freigabe voraus.

### Mittagspausen-Anwesenheit in den Beispielvarianten

Die erste Beispielvariante zeigt, wie die Mittagspausen-Anwesenheit einer Person in einem gemeinsam genutzten Raum ausgeschlossen wird. Die normale Anwesenheit dieser Person wird nur berücksichtigt, wenn der Mittagspausen-Merker ausgeschaltet ist.

Die dritte Beispielvariante zeigt die umgekehrte Verwendung für das eigene Zimmer: Die normale Anwesenheit und der Mittagspausen-Merker werden mit einer ODER-Verknüpfung zusammengefasst. Während der Mittagspause bleibt das eigene Zimmer dadurch als belegt erkennbar.

Die zeitliche Aktivierung und Rücksetzung des Merkers erfolgt außerhalb des Steuerungssensors durch die separate Mittagspausen-Automation. Die erweiterte Anwesenheit bleibt von diesen beiden Mustern unberührt.

### Fenster- und Türkontakte

Beim Lüften soll der Heizkörper nicht versuchen, die durch den Luftaustausch sinkende Raumtemperatur durch zusätzliche Heizleistung auszugleichen. Deshalb wird bei geöffnetem Kontakt die minimale Solltemperatur verwendet, statt die reguläre Zeit- oder Anwesenheitssteuerung fortzusetzen.

Die Variable `fenster_offen` fasst die relevanten Kontakte zusammen. Über eine ODER-Verknüpfung können mehrere Fenster und Türen sowie Kontakte angrenzender Räume berücksichtigt werden.

Das Fenster mit der montierten Midea Portasplit stellt einen Sonderfall dar: Es kann installationsbedingt geöffnet sein, ohne dass dies als reguläres Lüften gewertet werden soll. Deshalb wird dieser Kontakt nur bei der Betriebsoption `Demontiert` berücksichtigt. Die übrigen Kontakte bleiben unabhängig davon wirksam.

### Berücksichtigung der Midea Portasplit

Wird ein Raum durch die Portasplit mitgeheizt, sollen die Heizkörper nicht gleichzeitig auf die reguläre Solltemperatur regeln. Die Variable `midea_heizt` ermöglicht daher eine Absenkung der zugeordneten Heizkörper auf die minimale Solltemperatur.

In Räumen ohne Midea-Unterstützung ist die Variable fest auf `false` gesetzt. In den zugeordneten Räumen wird `input_boolean.status_midea_portasplit` ausgewertet. Dieser Helfer signalisiert die Betriebsfreigabe, nicht die tatsächlich gemessene Heizleistung. Das Template prüft dabei nicht zusätzlich die Betriebsoption `Heizen`.

## Heizungssteuerung

### Berechnung des Steuerungszustands

Der Steuerungssensor liefert keinen numerischen Statuscode mehr. Er gibt `off` oder die Entity-ID des Temperaturhelfers zurück, dessen Wert die Raumheizung verwenden soll. Die erste zutreffende Bedingung bestimmt die Auswahl.

| Priorität | Bedingung | Rückgabewert des Sensors |
| ---: | --- | --- |
| 1 | Globale Heizung deaktiviert | `off` |
| 2 | Fenster oder Tür geöffnet | `input_number.heizung_temperatur_minimum` |
| 3 | Midea-Betriebsfreigabe im zugeordneten Raum | `input_number.heizung_temperatur_minimum` |
| 4 | Manueller Anwesenheitsmodus `Abwesend` | `input_number.heizung_temperatur_modus_abwesend` |
| 5 | Nachtabsenkung | `input_number.heizung_temperatur_abgesenkt_stufe_2` |
| 6 | Automatik: Abwesenheit innerhalb der normalen Home-Zone im Tagesfenster oder fehlende erweiterte Anwesenheit nach dem Tagesfenster | Stufe 2 |
| 7 | Automatik: Nach dem Tagesfenster nur erweiterte, aber keine normale Home-Anwesenheit | Stufe 1 |
| 8 | Manueller Modus `Anwesend`: keine erweiterte Anwesenheit | Stufe 2 |
| 9 | Manueller Modus `Anwesend`: nur erweiterte Zone belegt | Stufe 1 |
| 10 | Alle übrigen Fälle | `input_number.heizung_temperatur_standard` |

Die Reihenfolge stellt sicher, dass die globale Abschaltung und die Lüftung Vorrang haben. Anschließend wird die alternative Wärmeversorgung durch die Portasplit berücksichtigt. Der manuelle Modus `Abwesend` hat danach Vorrang vor Nacht- und Anwesenheitsbedingungen.

### Umsetzung am Heizkörperthermostat

Die Heizungsautomation reagiert auf Änderungen des Steuerungssensors sowie auf einen Home-Assistant-Neustart. Sie arbeitet anschließend in einer wiederholten Prüfschleife: Bei `off` wird das Thermostat nur dann ausgeschaltet, wenn es nicht bereits ausgeschaltet ist. Liefert der Sensor eine der fünf erlaubten Temperatur-Entity-IDs, wartet die Automation zwei Minuten und prüft erneut, ob der Sensor weiterhin eine gültige Entity-ID liefert.

Anschließend wird `heat` nur gesetzt, wenn das Thermostat noch nicht im Heizbetrieb ist. Die Solltemperatur wird nur übertragen, wenn sie sich um mehr als 0,1 °C vom aktuellen Sollwert unterscheidet. Nach jedem Durchlauf wartet die Automation eine Stunde und prüft den Steuerungssensor erneut. Änderungen oder ein Home-Assistant-Neustart starten die Automation wegen `mode: restart` neu und unterbrechen einen laufenden Durchlauf. Ein nicht erlaubter Sensorwert führt zu keiner Temperaturübertragung.

### Geräteeinstellungen der Heizkörperthermostate

Nach einem Firmware-Update der Heizkörperthermostate können die Geräteeinstellungen auf ihre Standardwerte zurückgesetzt werden. Die Automationen überwachen deshalb die relevanten Einstellungen und stellen bei Abweichungen die gewünschte Gerätekonfiguration automatisch wieder her.

Dadurch müssen die individuellen Einstellungen nach einem Update nicht erneut manuell vorgenommen werden. Die Automationen reagieren auf Änderungen der überwachten Einstellungen, einen Home-Assistant-Neustart sowie eine regelmäßige zeitgesteuerte Überprüfung.

| Einstellung | Interne Temperaturmessung | Externe Temperaturmessung |
| --- | --- | --- |
| Kindersicherung | Aktiviert | Aktiviert |
| Smart Temperature Control | Deaktiviert | Deaktiviert |
| Temperaturkalibrierung (Beispiel) | −1,4 °C | −1,6 °C |
| Temperature Accuracy | −0,4 °C | −0,4 °C |
| Valve Closing Degree (Beispiel) | 95 % | 90 % |
| Temperaturquelle | `local_temperature` | `remote_temperature` |
| Regelmäßige Überprüfung | Stündlich | Alle 5 Minuten |


Die Temperaturquelle bestimmt, ob der Thermostat seine eigene Messung oder einen externen Raumtemperaturwert verwendet. Eine externe Messung ermöglicht eine Temperaturerfassung abseits des Heizkörpers, wo dessen unmittelbare Wärme die Messung beeinflussen kann.

Bei externer Temperaturmessung wird zusätzlich der numerische Messwert des externen Sensors an `number.heizung_raum_beispiel_external_temperature_input` übertragen. Auch mehrere Thermostate können denselben externen Sensor verwenden. Die Temperaturkalibrierung ist individuell an die jeweiligen Geräte und deren Einbausituation anzupassen.

#### Anpassung des Ventilschließgrads (Valve Closing Degree)

Das Gebäude verfügt über eine ältere Gasheizung, deren Heizwasser über die vorhandenen Heizkörper verteilt wird.

Der Ventilschließgrad (`valve_closing_degree`) der Heizkörperthermostate wird abhängig vom Abkühlverhalten des jeweiligen Raums eingestellt.

In Räumen, die schneller auskühlen, wird der Ventilschließgrad bewusst auf **90 beziehungsweise 95 %** begrenzt. Dadurch schließen die Heizkörperventile auch nach Erreichen der Solltemperatur nicht vollständig, sondern behalten eine geringe Restöffnung bei. In Räumen, die ihre Wärme ausreichend lange halten, wird dagegen ein Ventilschließgrad von **100 %** verwendet. Dort können die Heizkörperventile bei Erreichen der Solltemperatur vollständig schließen, da keine zusätzliche Restöffnung erforderlich ist.

Ziel dieser Einstellung ist es, bei laufender Heizwasserumwälzung einen gewissen Wasserdurchfluss weiterhin zu ermöglichen. Dadurch können die Heizkörper in den relevanten Räumen eine geringe Restwärme abgeben und kühlen während des laufenden Heizbetriebs weniger stark aus. 

Gleichzeitig soll verhindert werden, dass durch das gleichzeitige vollständige Schließen mehrerer Heizkörperventile die Wärmeabnahme des Heizsystems zu stark reduziert wird.

Insbesondere bei älteren Gasheizungen kann eine zu geringe Wärmeabnahme dazu führen, dass die Vorlauftemperatur bei bestehender Wärmeanforderung schnell ansteigt und der Brenner in kurzen Abständen aus- und wieder eingeschaltet wird (Takten).

Die Begrenzung des Ventilschließgrads soll diesem Verhalten entgegenwirken und einen gleichmäßigeren Heizbetrieb unterstützen.

> [!HINWEIS]
> Die gewählten Einstellungen sind auf die vorhandene Heizungsanlage abgestimmt. Der prozentuale Ventilschließgrad entspricht nicht unmittelbar dem tatsächlichen Wasserdurchfluss. Die geeigneten Werte hängen von den verwendeten Ventilen, der hydraulischen Auslegung und dem Verhalten der Heizungsanlage ab.

### Globale Heizungsfreigabe und Temperaturvorgaben

Beim Einschalten der globalen Heizungsfreigabe werden die Automationen mit dem Label `heizung` aktiviert und nach einer Minute ausgelöst. Beim Ausschalten werden sie nach einer Minute deaktiviert und laufende Aktionen gestoppt. Die Wartezeit ermöglicht den Heizungsautomationen zunächst die Umsetzung des Zustands `off`.

Änderungen an einem der fünf zentralen Temperaturhelfer – Minimum, Absenkungsstufe 1, Absenkungsstufe 2, Modus Abwesend oder Standard – lösen die zugeordneten Raumheizungsautomationen erneut aus. Die Automation enthält zusätzlich eine Midea-Temperaturaktualisierung unter der vorhandenen Gerätebedingung `switch.is_off`. Der Midea-Solltemperatursensor verwendet für seine Nachtabsenkung ausschließlich `input_number.heizung_temperatur_abgesenkt_stufe_2`.

### Entlüftungsmodus für die Heizkörper

Der separate Helfer `input_boolean.status_heizung_enlueftungsmodus` aktiviert beziehungsweise beendet den Entlüftungsmodus. Er ist unabhängig von der globalen Heizungsfreigabe `input_boolean.status_heizung` und wird über die gleichnamige Kachel im Raumklima-Dashboard bedient.

Beim Aktivieren des Entlüftungsmodus deaktiviert die Automation `Heizung Entlüftungsmodus` alle Raumheizungsautomationen mit dem Label `heizung` und beendet deren laufende Aktionen. Anschließend setzt sie die Solltemperatur der Heizkörperthermostate auf 30 °C und die Ventilöffnungsgrade auf 100 %, damit die Heizkörperventile zum Entlüften vollständig geöffnet werden.

Beim Deaktivieren des Entlüftungsmodus werden die Raumheizungsautomationen mit dem Label `heizung` wieder aktiviert. Nach einer Wartezeit von zehn Sekunden werden sie mit `skip_condition: true` erneut ausgelöst, damit die aktuelle Raumsteuerung wieder angewendet wird.

Die GitHub-Automation enthält aus Gründen der Anonymisierung nur jeweils eine beispielhafte Klima- und Ventil-Entität. In der eigenen Installation müssen alle zu berücksichtigenden Heizkörperthermostate und Ventile ergänzt werden. Die Automation `Heizung Entlüftungsmodus` selbst darf nicht das Label `heizung` tragen, da sie sonst beim Aktivieren des Entlüftungsmodus ebenfalls deaktiviert würde.

## Midea Portasplit im Heizbetrieb

### Betriebsoption und Batteriefreigabe

Die Portasplit soll bevorzugt mit verfügbarer gespeicherter Solarenergie heizen. Die SoC-Grenzen begrenzen deshalb die Betriebsfreigabe, damit die Batterien nicht allein durch diesen zusätzlichen Verbraucher weiter entladen werden. Der Ladezustand dient als Freigabekriterium; er ist kein Nachweis dafür, dass die Portasplit ausschließlich mit Solarstrom versorgt wird.

Die Modusautomation wertet die gewählte Betriebsoption und `sensor.zendure_gesamt_soc_durchschnitt` aus. Sie reagiert auf Änderungen des SoC, auf eine seit zehn Sekunden bestehende Änderung der Betriebsoption und auf einen Home-Assistant-Neustart.

| Durchschnittlicher Batterie-SoC | Verhalten bei Heizen oder Kühlen |
| --- | --- |
| Unter 40 % | Betriebsfreigabe aus |
| 40 bis einschließlich 50 % | Bisherige Freigabe beibehalten |
| Über 50 % | Betriebsfreigabe ein |
| Ungültiger Wert | Betriebsfreigabe aus |

Die Hysterese verhindert häufiges Umschalten im Bereich zwischen den beiden Grenzwerten. Bei `Aus` oder `Demontiert` wird das Gerät unabhängig vom SoC ausgeschaltet. Die Modusautomation ist nicht an `status_heizung` gekoppelt.

Bei freigegebenem Heizbetrieb werden die Heizmodus-Automationen aktiviert und ausgelöst. Die Betriebsoption `Kühlen` schaltet bereits in den Kühlmodus um, enthält aber noch keine eigenständige automatisierte Kühlungsregelung.

### Dynamische Solltemperatur

Bei hohem Ladezustand wird die verfügbare Energie genutzt, um tagsüber eine höhere Raumtemperatur anzustreben. Dadurch kann Wärme bereits bei guter Energiereserve bereitgestellt werden. Nachts hat dagegen die abgesenkte Temperatur Vorrang. Der Sollwert wird unabhängig von den raumbezogenen Anwesenheits- und Tagesabsenkungsbedingungen berechnet.

| Batterie-SoC | Temperaturbonus |
| --- | ---: |
| Über 90 % | +4 °C |
| Über 80 bis einschließlich 90 % | +3 °C |
| Über 70 bis einschließlich 80 % | +2 °C |
| Über 60 bis einschließlich 70 % | +1 °C |
| Bis einschließlich 60 % | 0 °C |

Die Solltemperatur ist auf maximal 25 °C begrenzt. Während der Nachtabsenkung wird stattdessen die abgesenkte Temperatur ohne SoC-Bonus verwendet, ebenfalls begrenzt auf 25 °C. Bei ungültigem SoC verwendet die Berechnung 0 %, bei ungültigen Temperaturvorgaben 22 °C (Standard) beziehungsweise 20 °C (Absenkungsstufe 2).

Die Midea-Heizautomation überträgt die berechnete Solltemperatur bei Änderung des Sensors oder Einschalten der Midea-Freigabe, sofern die Betriebsoption `Heizen`, die Freigabe aktiv und der Sollwert numerisch gültig ist.

## Labels

Für die zentrale Aktivierung und Deaktivierung zusammengehöriger Automationen werden Home-Assistant-Labels verwendet.

Dadurch müssen die einzelnen Automationen innerhalb der globalen Status- und Modusautomationen nicht separat hinterlegt werden. Wird beispielsweise die Heizungssteuerung um einen weiteren Raum erweitert, genügt es, der neuen Raumheizungsautomation das entsprechende Label zuzuordnen.

Für die labelbasierte Steuerung sind die folgenden Label-IDs vorgesehen:

| Label-ID | Verwendung |
| :--- | :--- |
| `heizung` | Gruppierung der Raumheizungsautomationen zur gemeinsamen Aktivierung und Deaktivierung über den globalen Heizungsstatus sowie zur vorübergehenden Deaktivierung im Entlüftungsmodus |
| `midea_portasplit_heizung` | Aktivierung und Deaktivierung der Midea-Heizautomation in Abhängigkeit vom gewählten Betriebsmodus |
| `midea_portasplit_kuhlung` | Für eine spätere automatisierte Kühlungsregelung vorgesehen; bereits in der Modusautomation berücksichtigt |

Die globalen Status- und Modusautomationen dürfen nicht selbst den von ihnen geschalteten Automationsgruppen angehören. Dadurch bleiben sie auch bei deaktivierter Heizungssteuerung beziehungsweise deaktivierter Midea Portasplit ausführbar und können die zugehörigen Automationen bei Bedarf wieder aktivieren.

Die Labels müssen in Home Assistant angelegt und den entsprechenden Automationen zugeordnet werden. Die YAML-Beispiele enthalten diese Zuordnungen nicht.

## Dashboard-Anzeige

Das separate Package `raumklima_dashboard.yaml` enthält Template-Sensoren für die Dashboard-Darstellung. Dazu gehören die Heizungszustände (`off`, `heat`, `idle`, `unknown`), der besondere Fensterkontakt der Portasplit sowie sechs aggregierte Sensoren zur Anzeige der Raumanzahl je Temperaturvorgabe und der ungültigen Solltemperaturen.

Die fünf Anzahl-Sensoren vergleichen die aktuell in den Climate-Entitäten gemeldete Solltemperatur (`temperature`) mit den fünf zentralen Temperaturvorgaben. Sie zählen somit nicht mehr die berechnete Vorgabe der Raumsteuerungssensoren, sondern den an den Thermostaten hinterlegten Sollwert. Da die Übertragung der Temperaturvorgaben zeitverzögert erfolgt, werden die Anzahlen erst nach der Übertragung aktualisiert. Dadurch stimmen die Werte mit der Solltemperaturanzeige im Grundriss überein.

Der sechste Sensor zählt die Thermostate, deren aktuell gemeldete Solltemperatur keiner der fünf Temperaturvorgaben entspricht oder nicht verfügbar ist. Diese Anzeigesensoren steuern keine Geräte. Die eigentlichen Raumsteuerungssensoren bleiben davon unabhängig und liefern weiterhin `off` oder eine Temperatur-Entity-ID zurück.

## Verhalten bei Neustart und Nichtverfügbarkeit

| Situation | Verhalten |
| --- | --- |
| Home-Assistant-Neustart | Raumheizungs-, Geräteeinstellungs- und Midea-Modusautomationen besitzen einen Neustart-Auslöser, sofern die jeweilige Automation aktiviert ist. |
| Fensterkontakt nicht verfügbar | Wird nicht als geöffnet gewertet. |
| Anwesenheits-Helfer nicht verfügbar | Ein nicht verfügbarer Helfer erfüllt die Prüfung auf `on` nicht. |
| Externer Temperaturwert ungültig | Keine Übertragung dieses Werts an das Thermostat. |

## Verwendung der YAML-Beispiele

> [!WICHTIG]
> Die YAML-Dateien enthalten anonymisierte und reduzierte Beispiele, nicht die vollständige produktive Konfiguration.
>
> Für die Anwesenheitsauswertung wird eine generische Beispielperson verwendet. Die zusätzlichen personenbezogenen Helfer und Anwesenheitsmodus-Helfer der produktiven Konfiguration müssen entsprechend den verwendeten Raumsteuerungen angelegt werden.
>
> Die Home-Office-Berücksichtigung ist Bestandteil der produktiven Raumklimasteuerung, wird im reduzierten Template-Beispiel aber nicht abgebildet.
>
> Die drei Raumsteuerungssensoren zeigen unterschiedliche Konfigurationsvarianten: eine Steuerung ohne Midea-Unterstützung mit Ausschluss der Mittagspausen-Anwesenheit, eine Steuerung mit Midea-Berücksichtigung und eine Steuerung mit zusätzlicher Mittagspausen-Anwesenheit im eigenen Raum.
>
> Die Automationsbeispiele enthalten ebenfalls nur repräsentative Raum- und Gerätekonfigurationen. Insbesondere müssen bei der produktiven Temperaturvorgaben-Automation alle vorhandenen Raumheizungs-Automationen als Ziele ergänzt werden.
>
> Entitäten, Geräte-IDs, Zeitfenster, Temperaturkalibrierung und Label-Zuordnungen sind an die eigene Installation anzupassen.

Für weitere Räume wird das passende Steuerungsmuster verwendet. Dabei sind insbesondere die relevanten Anwesenheits-Helfer, Fensterkontakte, Zeitfenster, Betriebsbedingungen und Entitäts-IDs anzupassen.

Die beiden Packages werden über die vorhandene Package-Einbindung geladen.

## 🔗 Verwendung & Verknüpfungen

- [Anwesenheitserkennung](anwesenheitserkennung.md) – Anwesenheitserkennung über OwnTracks und Radar, Home-Office-Erkennung sowie normale, erweiterte, morgendliche und mittagspausenbezogene Anwesenheits-Helfer
- [Dashboard](dashboard.md) – Übersicht der Dashboard-Ansichten und verwendeten Erweiterungen
- [Heizungsregelung – Ablaufdiagramm](ablaufdiagramme/heizungsregelung_ablaufdiagramm.pdf) – Grafische Übersicht der zentralen Heizungslogik und der ergänzenden Midea-Regelung
- [Home-Assistant-Konfiguration](konfiguration.md) – Aufbau der `configuration.yaml`, YAML-Einbindungen, Home-Assistant-Packages und Frontend-Themes
- [Integration Midea](../apps/midea.md) – Einrichtung und Einbindung der Midea Portasplit in Home Assistant
- [Raumklima – Dashboard-Anzeige](skripte/home-assistant/sensoren/raumklima_dashboard.yaml) – Template-Sensoren für Heizungs- und Fensterzustände sowie sechs aggregierte Sensoren zur Raumanzahl anhand der aktuell an den Thermostaten gemeldeten Solltemperaturen und zur Erkennung ungültiger Werte
- [Mobilgeräte – Anwesenheits- und Home-Office-Helfer](../skripte/home-assistant/sensoren/mobilgeraete.yaml) – Anonymisierte Beispieldefinitionen der normalen, erweiterten, morgendlichen und mittagspausenbezogenen Anwesenheits-Helfer, des Radar-Helfers, eines Home-Office-Helfers und eines Anwesenheits-Prüfsensors
- [Raumklimasteuerung](../skripte/home-assistant/sensoren/raumklima.yaml) – Zentrale Heizungs- und Midea-Helfer, drei raumbezogene Steuerungsbeispiele mit unterschiedlicher Berücksichtigung der Mittagspausen-Anwesenheit sowie die dynamische Solltemperatur der Midea Portasplit
- [Solarsteuerung](solarsteuerung.md) – Dynamische AC-Leistungsregelung und wetterabhängige Mindest-SoC-Steuerung
- [Zigbee2MQTT](../apps/zigbee2mqtt.md) – Einbindung von Zigbee-Geräten über MQTT

### Automationen

- [Heizung – Entlüftungsmodus (Beispiel)](../skripte/home-assistant/automationen/heizung-enlueftungsmodus.yaml) – Deaktiviert die mit dem Label `heizung` gruppierten Raumheizungsautomationen zum Entlüften, setzt die Thermostat-Solltemperaturen auf 30 °C und die Ventilöffnungsgrade auf 100 %; aktiviert die Raumsteuerungen beim Beenden wieder.
- [Heizung – Geräteeinstellungen extern (Beispiel)](../skripte/home-assistant/automationen/heizung-geraeteeinstellungen-extern_beispiel.yaml) – Beispiel zur Thermostatkonfiguration bei externer Temperaturmessung
- [Heizung – Geräteeinstellungen intern (Beispiel)](../skripte/home-assistant/automationen/heizung-geraeteeinstellungen-intern-beispiel.yaml) – Beispiel zur Thermostatkonfiguration bei interner Temperaturmessung
- [Heizung – Raum (Beispiel)](../skripte/home-assistant/automationen/heizung_raum_beispiel.yaml) – Beispiel einer raumbezogenen Heizungssteuerung
- [Heizung – Statuswechsel](../skripte/home-assistant/automationen/heizung-statuswechsel.yaml) – Globale Aktivierung und Deaktivierung der Heizungssteuerung
- [Heizung – Temperaturvorgaben aktualisieren](../skripte/home-assistant/automationen/heizung-temperaturvorgaben-aktualisieren.yaml) – Erneute Ausführung der Raumheizungsautomationen bei geänderten Temperaturvorgaben
- [Midea Portasplit – Heizbetrieb](../skripte/home-assistant/automationen/midea-portasplit-heizbetrieb.yaml) – Übertragung der dynamisch berechneten Solltemperatur
- [Midea Portasplit – Modus](../skripte/home-assistant/automationen/midea-portasplit-modus.yaml) – Betriebsmodus und SoC-abhängige Betriebsfreigabe

---

[⬅️ Zurück zur Übersicht](../README.md)
