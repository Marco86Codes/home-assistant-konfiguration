# Solarsteuerung

Diese Dokumentation beschreibt das Gesamtkonzept und die Berechnungslogik der eigenen Home-Assistant-Solarsteuerung. Zwei **Zendure SolarFlow 800 Plus** mit jeweils einem **AB2000-Akkupack** decken den Hausverbrauch möglichst weitgehend aus PV- und gespeicherter Energie. Die Regelung berücksichtigt Netzleistung, Hausverbrauch, PV-Erzeugung, Batterie-SoC, wetterabhängige Mindest-SoC-Werte und einen kleinen gewünschten Netzbezug.

Die technische Einrichtung ist in den Komponenten-Dokumentationen beschrieben.

## Ausgangssituation und Entscheidung

Die beiden SolarFlow-Geräte besitzen jeweils eigene PV-Eingänge, einen Akku, eine AC-Ausgangsgrenze und einen einstellbaren Mindest-SoC. Da sich PV-Module, Ausrichtung und Verschattung unterscheiden, liefern sie nicht immer gleich viel Leistung.

Die feste **50:50-Aufteilung** des Zendure Managers berücksichtigt weder die unterschiedlichen PV-Leistungen noch die unterschiedlichen Batterieladestände ausreichend. Die eigene Steuerung berechnet die Leistungsaufteilung direkt aus dem gemeinsamen AC-Bedarf, der PV-Leistungsdifferenz und der SoC-Differenz. Ein stärker geladener Akku erhält dadurch bei ansonsten gleichen Bedingungen einen größeren Leistungsanteil. Die tatsächliche Zuteilung wird anschließend durch die maximal freigegebene AC-Leistung beider Geräte begrenzt.

Deshalb bleibt der **Zendure Manager ausgeschaltet**. Home Assistant berechnet die Ausgangsgrenzen für beide Geräte unabhängig, aber auf Basis des gemeinsamen Hausverbrauchs.

## Aufbau und Regelablauf

Die Steuerung verwendet:

- **Shelly 3EM:** Messung der Netzleistung auf drei Phasen.
- **Template-Sensoren und Helfer:** Hausverbrauch, AC-Bedarf, PV- und Batteriefreigabe, Leistungsanteile und Sollwerte.
- **Vier Automationen:** Leistungsanpassung, wetterabhängige Mindest-SoC-Berechnung, geräteweise Übernahme und ergänzende Mindest-SoC-Unterschreitung.
- **Stündliche Wetterprognose:** Bewölkung als einfacher Indikator für die gewünschte Batteriereserve.


```text
        Shelly 3EM                  Zendure 1 + 2
            |                            |
            | Netzleistung               | AC-Ist-Leistung
            |                            |
            +-------------+--------------+
                          v
                    Hausverbrauch
                          v
                    AC-Gesamtbedarf
                          |
    Zendure 1 + 2         |
        |                 |
        | PV-Leistung     |
        | Batterie-SoC    |
        v                 |
    Rohverteilung aus     |
    AC-Ziel, PV- und      |
    SoC-Differenz         |
        |                 |
        v                 |
    Begrenzung durch      |
    AC-Maxima             |
        |                 |
        v                 |
    Leistungsanteile      |
        |                 |
        +--------+--------+ 
                 v
         AC-Soll je Gerät
                 v
        Leistungsanpassung
                 v
        Zendure AC-Limits


        Wetterprognose
            v
        Geplanter Mindest-SoC
            |
            +--> Sofortige Berücksichtigung
            |    bei der Leistungsberechnung
            |
            +--> Spätere Übernahme
                in die Zendure-Geräte
```

Die Berechnung erfolgt in dieser Reihenfolge: Netzleistung → Hausverbrauch → Netzbezugs-Sollwert → AC-Gesamtbedarf → PV-Leistung und Batterie-SoC → maximale AC-Leistung je Gerät → Berechnung der Rohleistung anhand des AC-Ziels, der PV-Leistungsdifferenz und der SoC-Differenz → Begrenzung der Leistungszuteilung durch die Gerätemaxima → prozentuale Leistungsanteile → AC-Sollwerte → Übertragung.

## Netzleistung und Hausverbrauch

Der Shelly 3EM liefert die Leistung der drei Netzphasen. Ihre Summe ist die gesamte Netzleistung:

```text
Netzleistung gesamt = Phase A + Phase B + Phase C
```

`sensor.shelly_netzleistung_gesamt`

Für die Anzeige im Dashboard wird zusätzlich der Sensor `sensor.shelly_netzleistung_gesamt_anzeige` verwendet. Er berechnet die Summe der drei Shelly-Phasenleistungen und rundet das Ergebnis auf ganze Watt (0 Nachkommastellen).

Der Anzeigesensor dient ausschließlich der Darstellung im Dashboard. Die Solarsteuerung verwendet weiterhin `sensor.shelly_netzleistung_gesamt` mit der ursprünglichen Messgenauigkeit.

| Netzleistung | Bedeutung |
|---|---|
| Positiv, z. B. +150 W | Netzbezug |
| Negativ, z. B. −80 W | Netzeinspeisung |
| 0 W | Ausgeglichene Nettoleistung |

Da die Zendure-Geräte bereits einen Teil des Hausverbrauchs decken können, wird ihre **tatsächlich gemessene** AC-Ausgangsleistung addiert, nicht die eingestellte Ausgangsgrenze:

```text
Hausverbrauch gesamt =
    Netzleistung gesamt
  + AC-Ist-Leistung Zendure 1
  + AC-Ist-Leistung Zendure 2
```

`sensor.hausverbrauch_gesamt`

**Beispiel:** 120 W Netzbezug + 250 W Zendure 1 + 150 W Zendure 2 = **520 W Hausverbrauch**.

## Dynamischer Netzbezugs-Sollwert

Die Steuerung strebt bewusst einen kleinen positiven Netzbezug statt exakt 0 W an. Diese Reserve soll unnötige Einspeisung bei Mess- und Regelschwankungen verringern.

`sensor.netzbezug_soll`

| Bedingung | Netzbezugs-Sollwert |
|---|---:|
| Beide geplanten Mindest-SoC-Werte = 10 % | 10 W |
| Andernfalls: durchschnittlicher Batterie-SoC ≤ 70 % | 30 W |
| Andernfalls: durchschnittlicher Batterie-SoC > 70 % bis 90 % | 20 W |
| Andernfalls: durchschnittlicher Batterie-SoC > 90 % | 10 W |

Die erste Bedingung hat Vorrang. Die Werte **10, 20 und 30 W** sind bewusst gewählte Regelparameter und keine technischen Gerätegrenzen. Bei größerer gewünschter Batteriereserve und niedrigem SoC wird etwas mehr Netzbezug zugelassen.

## Gesamter AC-Leistungsbedarf

Der gemeinsame AC-Bedarf ergibt sich aus dem Hausverbrauch abzüglich des gewünschten Netzbezugs:

```text
AC-Gesamtbedarf = max(0, min(Hausverbrauch − Netzbezugs-Sollwert, 900 W))
```

`sensor.zendure_gesamt_ac_leistungsbedarf`

Die Regelung fordert damit **mindestens 0 W und höchstens 900 W** an. Die Obergrenze ist bewusst konfiguriert und nicht mit der 800-W-Grenze eines einzelnen SolarFlow zu verwechseln.

| Hausverbrauch | Netzbezugs-Sollwert | AC-Gesamtbedarf |
|---:|---:|---:|
| 520 W | 10 W | 510 W |
| 8 W | 10 W | 0 W |
| 1.200 W | 10 W | 900 W |

Ein darüber hinausgehender Bedarf bleibt als Netzbezug bestehen, soweit keine anderen Energiequellen einspringen.

## Verfügbare PV- und Batterieleistung

### PV-Leistung

Jedes SolarFlow 800 Plus besitzt zwei PV-Eingänge. Ihre Leistungen werden **je Gerät getrennt** addiert, damit Unterschiede bei Modulen, Ausrichtung und Verschattung in die Verteilung eingehen.

```text
PV Zendure 1 = PV-Eingang 1 + PV-Eingang 2 von Zendure 1
PV Zendure 2 = PV-Eingang 1 + PV-Eingang 2 von Zendure 2
```

Sensoren für die Summe der jeweils zwei PV-Eingänge:

- `sensor.zendure_1_pv_leistung` – Gesamtleistung der beiden PV-Eingänge von Zendure 1.
- `sensor.zendure_2_pv_leistung` – Gesamtleistung der beiden PV-Eingänge von Zendure 2.

Diese Summensensoren werden sowohl für die Berechnung der maximalen AC-Leistung als auch für die dynamische Leistungsaufteilung verwendet.

### Freigegebene Batterieleistung

Je Gerät werden rechnerisch **600 W zusätzliche Batterieleistung** freigegeben, solange der tatsächliche SoC **über** dem höheren Wert aus dem in Home Assistant geplanten und dem tatsächlich am Gerät eingestellten Mindest-SoC liegt. Bei gleichem oder niedrigerem SoC beträgt die Freigabe **0 W**.

```text
Batterie-SoC > max(geplanter Mindest-SoC, eingestellter Mindest-SoC) → 600 W
Batterie-SoC ≤ max(geplanter Mindest-SoC, eingestellter Mindest-SoC) →   0 W
```

Sensoren: `sensor.zendure_1_maximale_batterieleistung`, `sensor.zendure_2_maximale_batterieleistung`.

Maßgeblich ist der höhere Wert aus **geplantem** und **tatsächlich eingestelltem** Mindest-SoC. So reagiert die Leistungsregelung unmittelbar auf eine neue Wetterprognose, ohne bereits vor der Übernahme eines niedrigeren Mindest-SoC Batterieleistung freizugeben.

## Maximale AC-Leistung je Zendure

Die maximal **freigegebene** AC-Leistung berücksichtigt die PV-Leistung, den Batteriezustand und eine dynamische PV-Reserve von **0 bis 100 %**. Diese Reserve wird für jedes Gerät getrennt berechnet.

| Bedingung | PV-Reserve | Maximale AC-Leistung |
|---|---|---|
| Batterie-SoC **unter** dem tatsächlich eingestellten Geräte-Mindest-SoC | 100 % | `0 W` |
| Batterie-SoC **unter** dem geplanten Mindest-SoC, aber mindestens auf Höhe des eingestellten Geräte-Mindest-SoC | 20 % je fehlendem Prozentpunkt, maximal 100 % | `min(PV × (1 − PV-Reserve / 100), 800 W)` |
| Batterie-SoC **gleich** dem höheren Wert aus geplantem und eingestelltem Mindest-SoC, ohne PV-Leistung | 0 % | `0 W` |
| Batterie-SoC **gleich** dem höheren Wert aus geplantem und eingestelltem Mindest-SoC, mit PV-Leistung | 0 % | `min(PV, 800 W)` |
| Batterie-SoC **über** dem höheren Wert aus geplantem und eingestelltem Mindest-SoC | 0 % | `min(PV + 600 W, 800 W)` |

Die Grenze beträgt **800 W je Gerät**. Pro Prozentpunkt unter dem geplanten Mindest-SoC werden **20 % der PV-Leistung reserviert**, höchstens 100 %. Unterhalb des tatsächlich eingestellten Mindest-SoC beträgt die PV-Reserve unabhängig vom geplanten Wert **100 %**.

Die zusätzliche Batterieleistung von **600 W** wird erst freigegeben, wenn der Batterie-SoC über dem höheren Wert aus geplantem und eingestelltem Mindest-SoC liegt.

Eine wichtige Ausnahme besteht beim **genauen Erreichen des wirksamen Mindest-SoC**: Bereits vorhandene PV-Leistung kann dann unmittelbar zur AC-Ausgabe verwendet werden. Ohne PV-Leistung bleibt die maximale AC-Leistung bei `0 W`. Der Akku muss somit nicht erst den nächsten Prozentpunkt erreichen, damit vorhandene Solarleistung genutzt werden kann.

### Statusanzeige der PV-Begrenzung

Zwei numerische Template-Sensoren berechnen die dynamische PV-Reserve für die Leistungsregelung:

- `sensor.zendure_1_pv_begrenzung` – PV-Reserve Zendure 1 in Prozent (0–100 %).
- `sensor.zendure_2_pv_begrenzung` – PV-Reserve Zendure 2 in Prozent (0–100 %).

Zwei separate Sensoren dienen ausschließlich der Statusanzeige im Dashboard:

| Sensor | Anzeige |
|---|---|
| `sensor.zendure_1_pv_begrenzung_anzeige` | `Inaktiv` bei 0 W PV-Leistung oder 0 % PV-Reserve; sonst `Aktiv: XX %` |
| `sensor.zendure_2_pv_begrenzung_anzeige` | `Inaktiv` bei 0 W PV-Leistung oder 0 % PV-Reserve; sonst `Aktiv: XX %` |

Die numerischen Sensoren steuern die Berechnung der maximal freigegebenen AC-Leistung. Die Anzeigesensoren beeinflussen die Regelung nicht. Eine angezeigte PV-Reserve bezeichnet keine bestätigte tatsächliche Akkuladeleistung.

| Beispiel je Gerät | PV | Batterie-SoC / geplant | Batteriefreigabe | PV-Reserve | Maximale AC-Leistung |
|---|---:|---:|---:|---:|---:|
| Entladung erlaubt | 350 W | 45 % / 15 % | 600 W | 0 % | 800 W |
| Mindest-SoC genau erreicht | 350 W | 15 % / 15 % | 0 W | 0 % | 350 W |
| Unter geplantem Mindest-SoC | 350 W | 12 % / 15 % | 0 W | 60 % | 140 W |
| Unter eingestelltem Geräte-Mindest-SoC | 350 W | 9 % / 15 % | 0 W | 100 % | 0 W |

Die Beispiele setzen einen tatsächlich eingestellten Mindest-SoC von **10 %** voraus. Bei 12 % aktuellem und 15 % geplantem SoC beträgt die PV-Reserve **60 %**. Die verbleibenden **40 % der PV-Leistung** können zur AC-Ausgabe verwendet werden. Liegt der tatsächliche SoC unter dem eingestellten Gerätemminimum, werden **100 %** der PV-Leistung reserviert und die AC-Ausgabe gesperrt.

Sensoren: `sensor.zendure_1_maximale_ac_leistung`, `sensor.zendure_2_maximale_ac_leistung`.

Die beiden Maximalwerte werden bei der Leistungsaufteilung direkt addiert. Ein eigener Sensor für die Summe ist nicht mehr vorhanden.

## Dynamische Leistungsaufteilung und AC-Sollwerte

Die Leistungsaufteilung berechnet für beide Zendure-Geräte einen gemeinsamen, auf die verfügbaren Geräteleistungen begrenzten AC-Zielwert. Die Verteilung auf beide Geräte erfolgt anhand der aktuellen PV-Leistungsdifferenz und der SoC-Differenz.

Ein Gerät mit höherer PV-Leistung oder höherem Batterie-SoC erhält dadurch einen größeren rechnerischen Anteil. Anschließend wird die Verteilung so begrenzt, dass keines der beiden Geräte seine maximal freigegebene AC-Leistung überschreitet.

### Berechnung des gemeinsamen AC-Ziels

Zunächst wird der zu verteilende Leistungsbedarf ermittelt:

```text
Ziel = min(
    AC-Gesamtbedarf,
    AC-Maximum 1 + AC-Maximum 2
)
```

Der AC-Gesamtbedarf ist bereits auf maximal 900 W begrenzt. Die Summe der beiden maximal freigegebenen AC-Leistungen kann den tatsächlich verfügbaren Bedarf zusätzlich begrenzen.

Das Ergebnis ist die **zuteilbare Gesamtleistung** beider Geräte.

### Gemeinsame PV- und SoC-Berücksichtigung

Für die Verteilung werden folgende Werte berücksichtigt:

- `PV1` – aktuelle PV-Gesamtleistung von Zendure 1.
- `PV2` – aktuelle PV-Gesamtleistung von Zendure 2.
- `SoC1` – aktueller Batterie-SoC von Zendure 1.
- `SoC2` – aktueller Batterie-SoC von Zendure 2.
- `Faktor` – festgelegter Korrekturfaktor von 20 W je SoC-Prozentpunkt.

Negative PV-Leistungswerte werden für die Berechnung auf 0 W begrenzt.

Die rechnerische Rohleistung von Zendure 1 wird folgendermaßen bestimmt:

```text
Rohleistung Zendure 1 =
    (Ziel
     + PV1 − PV2
     + (SoC1 − SoC2) × 20) / 2
```

Der Faktor von **20** ist ein bewusst gewählter Regelparameter. Durch die Division der gesamten Formel durch 2 verändert ein Prozentpunkt SoC-Differenz die Rohleistung von Zendure 1 um 10 W.

Eine höhere PV-Leistung von Zendure 1 verschiebt die Verteilung ebenfalls in Richtung Zendure 1. Eine höhere PV-Leistung oder ein höherer SoC von Zendure 2 wirkt entsprechend in die entgegengesetzte Richtung.

Die Verteilung basiert damit direkt auf den aktuellen PV-Leistungen und den aktuellen Batterie-SoC-Werten. Die geplanten und tatsächlich eingestellten Mindest-SoC-Werte werden nicht nochmals als Batteriegewicht in diese Formel eingerechnet. Sie beeinflussen weiterhin die zuvor berechnete maximale AC-Leistung der jeweiligen Geräte.

### Begrenzung durch die maximalen AC-Leistungen

Die berechnete Rohleistung von Zendure 1 darf weder negativ sein noch das gemeinsame AC-Ziel oder die maximale Leistung des Geräts überschreiten.

Zusätzlich muss Zendure 1 mindestens so viel Leistung übernehmen, dass Zendure 2 seinen verbleibenden Anteil innerhalb seiner eigenen Leistungsgrenze liefern kann.

Daraus ergeben sich die folgenden Grenzen:

```text
Untergrenze Zendure 1 =
    max(0, Ziel − AC-Maximum 2)

Obergrenze Zendure 1 =
    min(AC-Maximum 1, Ziel)

Leistung Zendure 1 =
    begrenzen(
        Rohleistung Zendure 1,
        Untergrenze Zendure 1,
        Obergrenze Zendure 1
    )

Leistung Zendure 2 =
    Ziel − Leistung Zendure 1
```

Damit wird die zunächst errechnete Verteilung automatisch an die verfügbaren Geräteleistungen angepasst.

Kann Zendure 2 seinen ursprünglich rechnerischen Anteil nicht liefern, übernimmt Zendure 1 die verbleibende Leistung, sofern sein eigenes Maximum dies zulässt. Umgekehrt gilt dasselbe für Zendure 2.

### Prozentuale Leistungsanteile

Aus der tatsächlich zugewiesenen Leistung von Zendure 1 wird dessen prozentualer Anteil am gemeinsamen AC-Ziel berechnet:

```text
Leistungsanteil Zendure 1 =
    Leistung Zendure 1 / Ziel × 100

Leistungsanteil Zendure 2 =
    100 − Leistungsanteil Zendure 1
```

Der Anteil von Zendure 2 wird somit als Ergänzung zum Anteil von Zendure 1 berechnet.

Die Summe beider Leistungsanteile beträgt bei vorhandener zuteilbarer Leistung **100 %**.

Wenn der AC-Bedarf 0 W beträgt oder keine maximale AC-Leistung zur Verfügung steht, werden beide Leistungsanteile auf 0 % gesetzt.

Sensoren:

- `sensor.zendure_1_leistungsanteil`
- `sensor.zendure_2_leistungsanteil`

### Berechnung der AC-Sollwerte

Die endgültigen AC-Sollwerte werden aus dem gemeinsamen AC-Ziel und den prozentualen Leistungsanteilen berechnet. Zusätzlich wird jeder Sollwert durch das jeweilige Gerätemaximum begrenzt:

```text
AC-Soll Zendure 1 =
    min(Ziel × Anteil 1 / 100, AC-Maximum 1)

AC-Soll Zendure 2 =
    min(Ziel × Anteil 2 / 100, AC-Maximum 2)
```

Die AC-Sollwerte werden auf ganze Watt gerundet.

Sensoren:

- `sensor.zendure_1_ac_soll_leistung`
- `sensor.zendure_2_ac_soll_leistung`

### Berechnungsbeispiel

Bei **650 W Hausverbrauch** und einem **Netzbezugs-Sollwert von 10 W** beträgt der AC-Gesamtbedarf **640 W**.

Beide Geräte haben eine ausreichend hohe maximale AC-Leistung, sodass der gesamte Bedarf verteilt werden kann.

| Eigenschaft | Zendure 1 | Zendure 2 |
|---|---:|---:|
| Batterie-SoC | 40 % | 35 % |
| PV-Leistung | 400 W | 100 W |
| Maximale AC-Leistung | 800 W | 700 W |

Die Berechnung für Zendure 1 lautet:

```text
Rohleistung Zendure 1 =
    (640 + 400 − 100 + (40 − 35) × 20) / 2

Rohleistung Zendure 1 =
    (640 + 300 + 100) / 2

Rohleistung Zendure 1 = 520 W
```

Die Leistungsgrenzen erlauben diese Verteilung. Zendure 1 erhält somit 520 W, Zendure 2 übernimmt die verbleibenden 120 W.

| Ergebnis | Zendure 1 | Zendure 2 |
|---|---:|---:|
| **Leistungsanteil** | **81,25 %** | **18,75 %** |
| **AC-Soll-Leistung** | **520 W** | **120 W** |

Die gesamte Anforderung von **640 W** wird gedeckt. Beide Geräte bleiben innerhalb ihrer maximalen AC-Leistung.

### Umverteilung bei begrenzter Geräteleistung

Bei einem AC-Gesamtbedarf von **900 W** beträgt die maximale AC-Leistung von Zendure 1 800 W und die von Zendure 2 lediglich 200 W.

Für dieses Beispiel gelten folgende Ausgangswerte:

| Eigenschaft | Zendure 1 | Zendure 2 |
|---|---:|---:|
| Batterie-SoC | 20 % | 10 % |
| PV-Leistung | 270 W | 200 W |
| Maximale AC-Leistung | 800 W | 200 W |

Daraus ergibt sich folgende Rohleistung für Zendure 1:

```text
Rohleistung Zendure 1 =
    (900 + 270 − 200 + (20 − 10) × 20) / 2

Rohleistung Zendure 1 =
    (900 + 70 + 200) / 2

Rohleistung Zendure 1 = 585 W
```

Da Zendure 2 maximal 200 W liefern kann, muss Zendure 1 mindestens die verbleibenden 700 W übernehmen.

| Eigenschaft | Zendure 1 | Zendure 2 |
|---|---:|---:|
| Rohleistung vor Begrenzung | 585 W | – |
| Maximale AC-Leistung | 800 W | 200 W |
| **Zugewiesene AC-Leistung** | **700 W** | **200 W** |
| **Leistungsanteil** | **77,78 %** | **22,22 %** |

Die Untergrenze für Zendure 1 sorgt dafür, dass Zendure 2 seine maximale Leistung nicht überschreiten muss. Der gesamte AC-Bedarf von **900 W** kann dadurch gedeckt werden.

### Unzureichende Gesamtleistung

Wenn der AC-Gesamtbedarf 600 W beträgt, Zendure 1 aber maximal 200 W und Zendure 2 maximal 100 W liefern kann, ergibt sich folgendes Ergebnis:

Die zuteilbare Gesamtleistung beträgt nur 300 W.

| Eigenschaft | Zendure 1 | Zendure 2 |
|---|---:|---:|
| AC-Gesamtbedarf | 600 W | 600 W |
| Maximale AC-Leistung | 200 W | 100 W |
| **Zugewiesene AC-Leistung** | **200 W** | **100 W** |
| **Leistungsanteil** | **66,67 %** | **33,33 %** |
| **AC-Soll-Leistung** | **200 W** | **100 W** |

Zusammen werden nur **300 W** angefordert. Die verbleibenden **300 W** müssen aus dem Netz oder anderen Quellen kommen.

## Automatische Leistungsanpassung

Die Automation **Zendure Leistungsanpassung** überträgt die berechneten AC-Sollwerte an die AC-Ausgangsgrenzen beider Geräte.

- Ausführung **alle fünf Sekunden** sowie zusätzlich bei gemessener **Netzeinspeisung** (Netzleistung < 0 W).
- Vergleich der beiden berechneten Sollwerte mit den eingestellten AC-Limits.
- Nur wenn **mindestens ein Wert abweicht**, werden **beide** Ausgangsgrenzen geschrieben.

Das vermeidet unnötige Schreibvorgänge. Beide Geräte werden gemeinsam angepasst, weil eine Leistungsänderung eines Geräts die Anteile beider Geräte beeinflussen kann.

Das **5-Sekunden-Intervall** sorgt außerdem für eine ruhigere Regelung. Dadurch wird nicht jede kurzfristige Leistungsabweichung sofort korrigiert, was häufige Anpassungen der Wechselrichter-Ausgangsleistung reduziert.

## Wetterabhängige Mindest-SoC-Strategie

Neben der Leistungsregelung legt eine Wetterprognose die gewünschte Batteriereserve fest: Bei stärkerer Bewölkung soll mehr Energie gespeichert bleiben; bei günstigerer Prognose darf mehr Energie verbraucht werden, damit Speicherkapazität für neue Solarproduktion frei wird.

| Bewölkungsprognose | Geplanter Mindest-SoC |
|---|---:|
| Bis einschließlich 75 % | 10 % |
| Mehr als 75 % | 15 % |

Beide Geräte erhalten denselben geplanten Wert, speichern und übernehmen ihn jedoch **getrennt**. Die Bewölkung ist ein einfacher Indikator, **keine exakte PV-Ertragsprognose**: Sonnenstand, Modulausrichtung und Verschattung beeinflussen die tatsächliche Produktion zusätzlich.

### Zeitpunkte und Wetterdaten

Die Automation **Zendure Mindest-SoC Berechnung** wertet dreimal täglich eine stündliche Wetterprognose aus:

| Auslösung | Ausgewertete Bewölkung |
|---|---|
| Sonnenaufgang | Heute, stündliche Prognosen von 08:00 bis 18:00 Uhr |
| Mittag (12:00 Uhr) | Heute, verbleibende stündliche Prognosen bis 18:00 Uhr |
| Zwei Stunden vor Sonnenuntergang | Morgen, stündliche Prognosen von 08:00 bis 18:00 Uhr |

Verwendet werden `weather.get_forecasts`, die Entität `weather.forecast_home`, der Prognosetyp `hourly` und das Feld `cloud_coverage`. Aus den passenden Stundenwerten wird die **durchschnittliche Bewölkung** gebildet. Nur bei einem Durchschnitt **über 75 %** wird ein geplanter Mindest-SoC von 15 % gewählt.

Die Wetter-Entität `weather.forecast_home` war bereits durch die Erstinstallation von Home Assistant vorhanden und musste nicht zusätzlich eingerichtet werden.

**Ablauf:** Prognose abrufen → passenden Zeitpunkt auswählen → Bewölkung prüfen → geplanten Mindest-SoC auf **10 % oder 15 %** setzen → Zeitpunkt der erfolgreichen Berechnung speichern → Übernahme-Automation aktivieren.

Die geplanten Werte stehen in:

- `input_number.zendure_1_neuer_min_soc`
- `input_number.zendure_2_neuer_min_soc`

Der Zeitpunkt der letzten erfolgreichen Berechnung steht in `input_datetime.zendure_letzte_min_soc_berechnung`.

Für die beiden Mindest-SoC-Helfer ist kein fester Initialwert definiert. Dadurch werden die zuletzt gespeicherten Werte nach einem Neustart von Home Assistant wiederhergestellt.

**Fehlt eine passende gültige Prognose**, wird die Berechnung abgebrochen: Die bisherigen geplanten Werte bleiben bestehen, und der Zeitstempel wird nicht aktualisiert.

## Geplanter und tatsächlich eingestellter Mindest-SoC

Die Steuerung unterscheidet bewusst zwischen:

- **Geplantem Mindest-SoC:** Von Home Assistant berechnete Grenze; wird **sofort** bei der Leistungsberechnung berücksichtigt.
- **Eingestelltem Mindest-SoC:** Tatsächlicher Grenzwert im Zendure-Gerät; wird erst übertragen, wenn die Übernahmebedingungen erfüllt sind.

Für die Freigabe der zusätzlichen Batterieleistung ist immer der **höhere der beiden Mindest-SoC-Werte** maßgeblich. Bei der AC-Ausgabe wird zusätzlich zwischen dem geplanten und dem tatsächlich eingestellten Mindest-SoC unterschieden: Unterhalb des eingestellten Geräte-Mindest-SoC ist die AC-Leistung gesperrt. Unterhalb des geplanten Mindest-SoC, aber mindestens auf Höhe des eingestellten Geräte-Mindest-SoC, kann der nicht reservierte Teil der PV-Leistung weiterhin ausgegeben werden.

Der Grund: Wird der geplante Mindest-SoC beispielsweise von **10 % auf 15 %** erhöht, während der Akku erst **12 %** erreicht hat, soll die höhere Mindestgrenze nicht sofort am Gerät gesetzt werden. So wird vermieden, dass das Zendure-Gerät den Akku möglicherweise unerwünscht aus dem Stromnetz nachlädt. Stattdessen berücksichtigt Home Assistant die höhere Batteriereserve bereits in der Leistungsberechnung. Die zusätzliche Batterieentladung wird gesperrt und ein Teil der vorhandenen PV-Leistung für die Ladung reserviert. Der Akku kann dadurch zunächst durch Solarenergie weitergeladen werden. Erst wenn er mindestens **15 %** erreicht hat, wird der neue Mindest-SoC an das Zendure-Gerät übertragen.

## Mindest-SoC-Übernahme

Die Automation **Zendure Mindest-SoC Übernahme** prüft für jedes Gerät unabhängig:

```text
Geplanter Mindest-SoC ≠ eingestellter Mindest-SoC
UND
aktueller Batterie-SoC ≥ geplanter Mindest-SoC
```

Nur dann wird der geplante Wert an das betreffende Gerät übertragen. Unterschiedliche Akkuladestände verhindern somit nicht die Übernahme beim jeweils anderen Gerät.

### Steigende Bewölkung: Mindest-SoC erhöhen

**Beispiel 1:** Aktueller SoC **40 %**, bisheriges Minimum **10 %**, neues geplantes Minimum **15 %**. Die Übertragung ist zulässig; die Leistungsberechnung berücksichtigt die neue Grenze bereits.

**Beispiel 2:** Aktueller SoC **12 %**, bisheriges Minimum **10 %**, neues geplantes Minimum **15 %**. Die Geräteübernahme wartet. Die zusätzliche Batteriefreigabe beträgt bereits **0 W**, da der aktuelle SoC unter dem höheren der beiden Mindest-SoC-Werte liegt. Die berechnete PV-Reserve beträgt **60 %**. Die verbleibenden **40 % der PV-Leistung** können weiterhin zur AC-Ausgabe verwendet werden. Sobald der Akku mindestens **15 %** erreicht, darf die Übertragung erfolgen.

### Sinkende Bewölkung: Mindest-SoC senken

**Beispiel:** Aktueller SoC **12 %**, bisheriges Minimum **15 %**, neues geplantes Minimum **10 %**. Solange am Gerät noch 15 % eingestellt sind, bleiben die Batterie- und AC-Leistung in Home Assistant auf **0 W** begrenzt. Die neue Grenze kann direkt an das Gerät übertragen werden. Erst nach der Übernahme des niedrigeren Mindest-SoC werden wieder **600 W Batterieleistung** freigegeben. Die Batterie darf anschließend bis zum geplanten Minimum von **10 %** zur AC-Ausgabe beitragen.

Die Übernahmebedingung ist für beide Richtungen gleich. Die besondere Wartezeit bei einer Erhöhung dient dazu, eine mögliche unerwünschte Netzladung zu vermeiden.

### Automatische Deaktivierung

Nach einem Automationsdurchlauf wird geprüft, ob **beide** eingestellten Mindest-SoC-Werte mit den geplanten Werten übereinstimmen. Ist das der Fall, deaktiviert sich die Übernahme-Automation selbst. Bei der nächsten erfolgreichen Wetterberechnung wird sie wieder aktiviert.

**Wichtig:** Das Aktivieren der Automation löst **keine sofortige Übernahme** aus. Die Prüfung erfolgt erst bei den konfigurierten **Batterieladestandsereignissen**; auch die abschließende Übereinstimmungsprüfung findet im Rahmen eines solchen Durchlaufs statt.

## Zusammenspiel der Regelstrategien

Die Wetterprognose beeinflusst die AC-Ausgabe **indirekt**: Sie ändert den geplanten Mindest-SoC. Dieser beeinflusst die Batteriefreigabe und gegebenenfalls die dynamische PV-Reserve. Dadurch verändern sich die maximal freigegebenen AC-Leistungen der Geräte und damit auch die Grenzen der Leistungsaufteilung.

Die eigentliche Verteilung wird weiterhin direkt anhand der aktuellen PV-Leistungsdifferenz und der SoC-Differenz berechnet. Die neuen maximalen AC-Leistungen begrenzen anschließend die daraus resultierende Zuteilung.

### Beispiel: Geplanten Mindest-SoC von 10 % auf 15 % erhöhen

Die Batterie-SoCs und PV-Leistungen bleiben im Beispiel unverändert; der tatsächlich eingestellte Mindest-SoC beträgt jeweils 10 %.

| Eigenschaft | Zendure 1 | Zendure 2 |
|---|---:|---:|
| Batterie-SoC | 12 % | 20 % |
| PV-Leistung | 100 W | 200 W |
| **AC-Maximum bei geplantem Mindest-SoC 10 %** | **700 W** | **800 W** |
| **AC-Maximum bei geplantem Mindest-SoC 15 %** | **40 W** | **800 W** |

Bei einem AC-Gesamtbedarf von **600 W** berechnet die neue Formel zunächst für Zendure 1 eine Rohleistung von **170 W**:

```text
Rohleistung Zendure 1 =
    (600 + 100 − 200 + (12 − 20) × 20) / 2

Rohleistung Zendure 1 = 170 W
```

Bei einem geplanten Mindest-SoC von 10 % können beide Geräte ihre Leistung innerhalb der jeweiligen AC-Maxima bereitstellen. Zendure 1 erhält **170 W**, Zendure 2 übernimmt die verbleibenden **430 W**. Die Leistungsanteile betragen damit **28,33 %** und **71,67 %**.

Nach der Erhöhung des geplanten Mindest-SoC auf 15 % bleibt die rechnerische Rohleistung von Zendure 1 zunächst bei 170 W. Aufgrund der dynamischen PV-Reserve von 60 % stehen von den 100 W PV-Leistung jedoch nur noch **40 W** für die AC-Ausgabe zur Verfügung. Die maximale AC-Leistung von Zendure 1 sinkt dadurch auf 40 W. Die tatsächliche Zuteilung wird entsprechend begrenzt:

| Ergebnis bei geplantem Mindest-SoC von 15 % | Zendure 1 | Zendure 2 |
|---|---:|---:|
| Berechnete Rohleistung Zendure 1 | 170 W | – |
| Maximale AC-Leistung | 40 W | 800 W |
| **Zugewiesene AC-Leistung** | **40 W** | **560 W** |
| **Leistungsanteil** | **6,67 %** | **93,33 %** |

Zendure 2 übernimmt den verbleibenden Bedarf, soweit sein Gerätemaximum dies erlaubt. Die neue Mindest-SoC-Grenze wirkt somit sofort auf die verfügbare AC-Leistung, auch wenn sie noch nicht an Zendure 1 übertragen wurde.

## Besonderheiten der gewählten Steuerung

Die wesentlichen Entscheidungen sind:

- **Keine feste 50:50-Aufteilung:** Die aktuelle PV-Leistungsdifferenz und die SoC-Differenz bestimmen direkt die rechnerische Rohverteilung. Ein Gerät mit höherer PV-Leistung oder höherem Batterie-SoC erhält unter ansonsten gleichen Bedingungen einen größeren Anteil. Die maximal freigegebenen AC-Leistungen begrenzen und korrigieren die endgültige Zuteilung. Kann ein Gerät seinen rechnerischen Anteil nicht vollständig liefern, übernimmt das andere Gerät den verbleibenden Bedarf, soweit dessen Leistungsgrenze dies erlaubt.
- **Getrennte Batteriebewertung:** Ein Akku kann geschützt werden, während der andere weiter Leistung liefert.
- **Gemeinsamer Hausverbrauch:** Grundlage ist die Summe aus Netzleistung und beiden AC-Ist-Leistungen.
- **Kleiner positiver Netzbezugs-Sollwert:** 10, 20 oder 30 W dienen als Regelreserve.
- **Gesamtbedarf auf 900 W begrenzt:** Die eigene Steuerung fordert nicht mehr an.
- **Wetterabhängige Reserve:** Geplanter Mindest-SoC von 10 oder 15 %.
- **Dynamische PV-Reserve von 0 bis 100 %:** Unter geplantem Mindest-SoC wird pro Prozentpunkt 20 % PV-Leistung reserviert; unter dem tatsächlich eingestellten Geräteminimum 100 %.
- **PV-Nutzung bei erreichtem Mindest-SoC:** Vorhandene PV-Leistung kann bereits bei genau erreichtem Mindest-SoC zur AC-Ausgabe verwendet werden. Die zusätzliche Batterieleistung bleibt dabei gesperrt.
- **Geräteweise Begrenzung der AC-Sollwerte:** Kein Sollwert über dem rechnerisch freigegebenen Gerätemaximum.
- **Geplanter und eingestellter Mindest-SoC getrennt:** Neue Reserven wirken sofort auf die Leistungsberechnung; die Geräteübernahme kann warten.
- **Unabhängige Mindest-SoC-Übernahme:** Unterschiedliche Akkuladestände werden einzeln geprüft.

## Regelverhalten im laufenden Betrieb

Bei steigender Hauslast erhöht sich der AC-Gesamtbedarf bis zur 900-W-Grenze; bei sinkender Last reduziert er sich. Änderungen der PV-Leistungsdifferenz und der SoC-Differenz beeinflussen unmittelbar die berechnete Rohverteilung. Die maximal freigegebenen AC-Leistungen begrenzen anschließend die tatsächliche Zuteilung. Kann ein Gerät seinen rechnerischen Anteil nicht vollständig liefern, übernimmt das andere die verbleibende Leistung, soweit dessen Leistungsgrenze dies erlaubt.

Erreicht ein Akku genau den höheren Wert aus geplantem und tatsächlich eingestelltem Mindest-SoC, bleibt die zusätzliche Batteriefreigabe bei **0 W**. Bereits vorhandene PV-Leistung kann jedoch weiterhin zur AC-Ausgabe verwendet werden. Ohne PV-Leistung beträgt auch die maximale AC-Leistung **0 W**.

Erst wenn der SoC über dem wirksamen Mindestwert liegt, wird zusätzlich die Batterieleistung von **600 W** freigegeben. Der andere Zendure kann entsprechend mehr übernehmen, soweit dessen eigenes Maximum und der gemeinsame Bedarf dies zulassen.

Parallel kann die Wetterberechnung die geplanten Mindest-SoC-Werte ändern und so unmittelbar neue AC-Sollwerte auslösen.

## Fehlerverhalten und Grenzen

| Situation | Verhalten beziehungsweise Grenze |
|---|---|
| Fehlende gültige Wetterprognose | Berechnung wird abgebrochen; bisherige geplante Werte bleiben erhalten. |
| Unterschiedliche Batterieladestände | Die SoC-Differenz fließt direkt in die Berechnung der Rohverteilung ein. Die tatsächliche Leistungszuteilung wird durch die jeweiligen AC-Maxima begrenzt; Freigabe und Mindest-SoC-Übernahme erfolgen je Gerät unabhängig. |
| Beide AC-Maximalwerte = 0 W | Beide Leistungsanteile und AC-Sollwerte werden 0. |
| Hausverbrauch über der Regelgrenze | Der gemeinsame AC-Bedarf bleibt auf 900 W begrenzt. |
| Verfügbare AC-Leistung unter dem Bedarf | Beide AC-Sollwerte werden auf ihre Gerätemaxima begrenzt; Restbedarf bleibt für Netz oder andere Quellen. |
| Geplanter Mindest-SoC noch nicht erreichbar | Die Übernahme wartet, die neue Grenze gilt aber bereits für die Leistungsberechnung. |
| Dynamische PV-Reserve | Die tatsächliche Akkuladung hängt vom internen Geräteverhalten ab. PV-Schwankungen können bis zur nächsten Leistungsanpassung (regulär spätestens nach 5 Sekunden) zu einer kurzfristigen Batterieentladung führen. |
| Bewölkungsprognose | Keine vollständige Ertragsprognose unter Einbeziehung aller Module, Ausrichtungen und Verschattungen. |

Die tatsächlich bereitgestellte AC-Leistung hängt weiterhin von den Betriebsbedingungen und geräteseitigen Grenzen ab.

## Funktionsprüfung

Die Solarsteuerung ist eingerichtet und wurde im laufenden Betrieb erfolgreich getestet. Die dynamische Aufteilung berücksichtigt die unterschiedlichen PV-Leistungen und Batterie-SoCs; die wetterabhängige Mindest-SoC-Berechnung und die geräteweise Übernahme sind Bestandteil der Steuerung. Der **Zendure Manager bleibt ausgeschaltet**.

Die dynamische PV-Reserve und die Begrenzung der AC-Sollwerte sollten zusätzlich im laufenden Betrieb beobachtet werden. Die bisherige Funktion bestätigt nicht automatisch alle Sonderfälle.

MQTT-Verbindung, Gerätekommunikation und technische Einrichtung sind in der Zendure-Dokumentation beschrieben.

## Nützliche Links & Quellen

- [Home Assistant Automationen – Grundlagen](https://www.home-assistant.io/docs/automation/)
- [Home Assistant Automationen – Wettervorhersagen abrufen](https://www.home-assistant.io/actions/weather.get_forecasts/)
- [Home Assistant Integration – Wetter](https://www.home-assistant.io/integrations/weather/)
- [Home Assistant Sensoren – Template-Integration](https://www.home-assistant.io/integrations/template/)

## 🔗 Verwendung & Verknüpfungen

- [Shelly](../apps/shelly.md) – Einbindung des Shelly 3EM zur Messung der Netzleistung
- [Solarsteuerung](../skripte/home-assistant/sensoren/solarsteuerung.yaml) – Template-Sensoren und Helfer für Netzleistung, Hausverbrauch, PV-Leistung, Batteriewerte und dynamische AC-Leistungsverteilung
- [Zendure](../apps/zendure.md) – Einbindung der SolarFlow 800 Plus mit lokaler MQTT-Kommunikation

---

[⬅️ Zurück zur Übersicht](../README.md)
