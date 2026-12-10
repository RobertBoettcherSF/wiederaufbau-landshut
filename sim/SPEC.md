# Simulation: Spezifikation (ENTWURF)

> **ENTWURF.** Spezifikation zur Freigabe durch die Autoren. **Noch kein Code.** Alle Wertebereiche, Wahrscheinlichkeiten und Standardwerte sind **Vorschläge** und nicht festgelegt, solange die Autoren sie nicht bestätigen. Grundlage sind [`../welt/katastrophe.md`](../welt/katastrophe.md), [`../welt/karte_nachbarn.md`](../welt/karte_nachbarn.md), [`../welt/landshut_ordnung.md`](../welt/landshut_ordnung.md) und [`../quellen/quellenpruefung_1980.md`](../quellen/quellenpruefung_1980.md).

## 1. Ziel

Die Simulation spielt durch, wie die „lange, glückliche Zeit“ in Landshut anfangen und verlaufen kann: von der ersten Aussaat im Frühjahr 2030 bis rund zehn Jahre später. Sie liefert dem Buch **einen Verlauf als Rückgrat**: den Lauf, der dem Mittel vieler möglicher Verläufe am nächsten kommt. Auffällige Ausreißer-Läufe bleiben als Material für Nebenstränge erhalten.

## 2. Programmierregeln der Autoren

- **Nur reines Ada** (Ada 2012, GNAT). Kein Python und keine anderen Werkzeuge, auch **nicht für Auswertung und Median-Auswahl**: Beides geschieht in Ada.
- **Einfachheit zuerst:** das einfachste Design, das funktioniert. Keine Frameworks, keine Datenbank, keine Netzwerk- oder GUI-Teile.
- **Vollständige Standardfunktionen:** Wo es *speichern* gibt, gibt es *laden*. **Löschen fragt immer „Sind Sie sicher?“.** Überschreiben fragt ebenfalls nach.
- **Kompakte Konsolenausgabe und kompakte Protokolle** (spart Zeichen und Lesezeit).
- **Tagesschritte mit CSV-Ausgabe: eine Zeile pro simuliertem Tag.**
- **Agentenbasiert**, rund **zehn Jahre** in Tagesschritten.

## 3. Festgelegte Fakten (nie zufällig)

Diese Fakten sind Konstanten im Programm (Paket `Welt_Fest`). Sie werden **nicht** gewürfelt.

| Nr. | Fakt | Status |
|---|---|---|
| F01 | Der Krieg beginnt am **09.09.2029**. | Entscheidung der Autoren |
| F02 | Die **drei finsteren Tage** fallen auf etwa **Ende September 2029**. | Entscheidung der Autoren (vor 1980 belegt, dass es sie gibt) |
| F03 | **Landshut bleibt stehen** und baut sich wieder auf. | Entscheidung der Autoren |
| F04 | Die **Ruinen von Ingolstadt und Abensberg** (Atomschlag). Sie tragen die persönliche Anmerkung der Autoren. | Entscheidung der Autoren |
| F05 | Der **gelbe Staub (YD)** liegt auf der Linie von Prag nach Norden (von der NATO ausgebracht) und ist eine dauerhafte Sperre. | vor 1980 belegt (Aussage 7.12.1952) |
| F06 | **Alle Donaubrücken bis Regensburg sind gesprengt**, auch die Steinerne Brücke. Die Donau ist die Trennlinie: Russen nördlich, die Fraktion Nord südlich. Übergänge nur per Ponton oder Fähre. | vor 1980 belegt (Adlmaier 1961) |
| F07 | **Miners** (Restmannschaft) und **Caretakers**. Die Caretaker-Flotte trifft um 2036/37 ein, danach meutern die menschlichen Regierungen. | Entscheidung der Autoren |
| F08 | Die **Bundeswehr** hat ihr Hauptquartier in **Burg Trausnitz**. | Entscheidung der Autoren |
| F09 | Das **Brennelemente-Zwischenlager Isar** bei Essenbach/Niederaichbach wird von Landshuts Sicherheitskräften bewacht, notfalls mit Waffengewalt, mit Vorrang. | Entscheidung der Autoren |
| F10 | Alle Fraktionen starten **neutral** gegenüber Landshut (Standard, siehe Abschnitt 6). | Entscheidung der Autoren |
| F11 | Das Klima ist dauerhaft **wärmer und feuchter** (Polsprung, Alpenregen, Wein und Südfrüchte). Die Stärke ist ein Parameter (P03). | vor 1980 belegt (wärmer, Wein) / Entscheidung der Autoren (Polsprung) |
| F12 | **Startdatum Simulation: 21.03.2030** (Vorschlag: Frühlingsbeginn, erste Aussaat, rund sechs Monate nach der Finsternis). **Lauflänge: 3652 Tage** (genau zehn Jahre, bis 21.03.2040). | Vorschlag; Frühjahr 2030 ist vorerst festgelegt |
| F13 | Der Schild von Altötting vergeht nach den drei finsteren Tagen; die grüne Zone hat danach keinen besonderen Schutz. | Entscheidung der Autoren |

**Vorgeschichte (September 2029 bis März 2030)** wird **nicht** Tag für Tag simuliert. Sie wird aus den Parametern der Gruppe B (Abschnitt 5) in einem einzigen Schritt zum **Anfangszustand am 21.03.2030** verrechnet (Bevölkerung, Vorräte, Flüchtlinge, Zustand der Fraktionen). Das ist die einfachste Lösung, die funktioniert.

## 4. Modellumfang: Wer sind die Agenten?

**Vorschlag: Die Agenten sind Gassen und Fraktionen, nicht Personen und nicht Haushalte.**

- **Gasse** (nach `landshut_ordnung.md`: 50–200 Erwachsene, also grob 300–600 Gassen für ganz Landshut): trägt Zähler für Kinder, Erwachsene und Alte, Vorrat, Feldfläche, Gesundheit, Ordnung, Wachanteil.
- **Fraktion** (rund 10): Nord (Regensburg südlich der Donau), Hallertau, Freising, München-Reste, Wasserkraft Isar, Wasserkraft Amper, Voralpen-Clans, Salzbund, Altötting, dazu die Russen nördlich der Donau (nur als Gegenüber ohne Kontakt in der Standardeinstellung). Jede hat Stärke, Vorrat und Beziehung zu Landshut.
- **Sonderakteure:** Bundeswehr in der Trausnitz, Banden (entstehen im Lauf), Zwischenlager-Wache.

**Begründung:**
1. Das Buch braucht Verläufe der Gemeinschaft (Hunger, Ordnung, Kontakte), keine Einzelschicksale. Die einzelnen Figuren schreiben die Autoren selbst.
2. Rechenaufwand: 3652 Tage × ~500 Gassen × 300 Läufe ≈ 5,5 · 10⁸ einfache Schritte. Das läuft in Ada in Minuten. Bei Personen (~50.000) wären es ~5 · 10¹⁰, ohne dass das Buch etwas davon hätte.
3. Einfachheit: wenige Zähler pro Agent statt tausender Lebensläufe.

*Erweiterungsoption (nicht im ersten Wurf):* ausgewählte Gassen später in Haushalte und Personen auflösen, falls die Autoren benannte Figuren simuliert haben wollen.

## 5. Parameter

**Typen:** *Bereich* (Gleichverteilung zwischen Min und Max, Vorschlag), *Ja/Nein* (Wahrscheinlichkeit p für „Ja“), *Auswahl* (feste Wahrscheinlichkeiten für Kategorien), *Ganzzahl*. **Alle Bereiche und Wahrscheinlichkeiten sind Vorschläge.** **Status** = Herkunft der zugrunde liegenden Aussage nach der 1980-Regel: *vor 1980*, *nach 1980* oder *Entscheidung der Autoren*.

### Gruppe A: Sonne und Klima

| ID | Name | Typ / Einheit | Bereich bzw. p | Standard | Status |
|---|---|---|---|---|---|
| P01 | `Toenungsstaerke` | Bereich, Anteil PAR (0–1) | 0,05–0,25 | 0,12 | Entscheidung der Autoren (Anker: Krakatau 1883, Pinatubo 1991) |
| P02 | `Abklingzeit` | Bereich, Jahre | 1,5–4,0 | 2,5 | Entscheidung der Autoren (Anker: Krakatau, Abklingen über 2–3 Jahre) |
| P03 | `Klimagewinn` | Bereich, Faktor (2029 = 1,0) | 1,1–1,5 | 1,25 | vor 1980 (wärmer, kein Winter, Wein) / Bereich: Entscheidung der Autoren |

### Gruppe B: Vorgeschichte (ergibt den Anfangszustand)

| ID | Name | Typ / Einheit | Bereich bzw. p | Standard | Status |
|---|---|---|---|---|---|
| P04 | `Neustadt_brennt` | Ja/Nein | p = 0,9 | Ja | nach 1980 (Schönhammer 1997) |
| P05 | `Freising_Ruinen` | Ja/Nein (Nein = Fürstbischof) | p = 0,3 | Nein | Entscheidung der Autoren (zwei Ausgänge); Freising als Zuflucht: nach 1980 |
| P06 | `Raffinerie_Treffer` | Ja/Nein | p = 0,9 | Ja | nach 1980 (Schönhammer 1997) |
| P07 | `Landau_gelb` | Ja/Nein | p = 0,9 | Ja | nach 1980 (Landau schwer getroffen: vor 1980, Backmund 1961) |
| P08 | `Kriegsdauer` | Bereich, Tage bis zur Finsternis | 18–24 | 21 | Zahl nach 1980; „kurzer Krieg“ vor 1980 |
| P09 | `Ueberlebensanteil_aussen` | Bereich, Anteil (0–1) | 0,01–0,10 | 0,03 | nach 1980 (Gann 1986, „tagelang laufen“) |
| P10 | `Ueberlebensanteil_Landshut` | Bereich, Anteil (0–1) | 0,70–0,95 | 0,85 | Entscheidung der Autoren |
| P11 | `Fluechtlinge_Winter` | Bereich, Personen | 5.000–40.000 | 15.000 | Entscheidung der Autoren |
| P12 | `Anfangsvorrat` | Bereich, Tage Verbrauch | 30–120 | 60 | Entscheidung der Autoren |

### Gruppe C: Fraktionen, Banden, Flotte

| ID | Name | Typ / Einheit | Bereich bzw. p | Standard | Status |
|---|---|---|---|---|---|
| P13 | `Beziehung_Nord` | Bereich, −1…+1 (0 = neutral) | −0,3…+0,3 | 0 | Entscheidung der Autoren (Standard neutral) |
| P14 | `Beziehung_Hallertau` | wie P13 | −0,3…+0,3 | 0 | wie P13 |
| P15 | `Beziehung_Freising` | wie P13 | −0,3…+0,3 | 0 | wie P13 |
| P16 | `Beziehung_Muenchen` | wie P13 | −0,3…+0,3 | 0 | wie P13 |
| P17 | `Beziehung_Wasserkraft_Isar` | wie P13 | −0,3…+0,3 | 0 | wie P13 |
| P18 | `Beziehung_Wasserkraft_Amper` | wie P13 | −0,3…+0,3 | 0 | wie P13 |
| P19 | `Beziehung_Voralpen` | wie P13 | −0,3…+0,3 | 0 | wie P13 |
| P20 | `Beziehung_Salzbund` | wie P13 | −0,3…+0,3 | 0 | Entscheidung der Autoren (neutral, ehrt Jesus und Maria, Papst nicht nötig) |
| P21 | `Beziehung_Altoetting` | wie P13 | −0,3…+0,3 | 0 | Entscheidung der Autoren |
| P22 | `Wasserkraft_Isar_laeuft` | Ja/Nein (nach EMP und Finsternis) | p = 0,5 | Ja | Entscheidung der Autoren |
| P23 | `Wasserkraft_Amper_laeuft` | Ja/Nein | p = 0,5 | Ja | Entscheidung der Autoren |
| P24 | `Altoetting_Staerke` | Bereich, relativ zum Salzbund (0–1) | 0,2–1,0 | 0,5 | Entscheidung der Autoren (eigene Fraktion, Wallfahrtsort) |
| P25 | `Banden_Rate` | Bereich, Neubildungen pro Jahr | 0,5–3,0 | 1,5 | Entscheidung der Autoren (Banden mit Anführern können entstehen) |
| P26 | `Banden_Groesse` | Bereich, Personen | 20–200 | 60 | Entscheidung der Autoren |
| P27 | `Flotte_Ankunft` | Bereich, Jahre nach 09.09.2029 | 6,8–7,8 | 7,2 | Entscheidung der Autoren (rund sieben Jahre; enger Bereich) |
| P28 | `Meuterei_Verzug` | Bereich, Tage nach Ankunft | 30–365 | 120 | Entscheidung der Autoren |
| P29 | `Druck_alte_Ordnung` | Bereich, 0–1 (Stärke der Miners-Restmannschaft) | 0,2–0,8 | 0,5 | Entscheidung der Autoren |
| P30 | `Salzbund_Papstrueckhalt` | Bereich, 0–1 | 0,3–1,0 | 0,7 | Papst-Rückkehr: vor 1980; Salzbund: Entscheidung der Autoren |
| P31 | `Bundeswehr_Haltung` | Auswahl: Schutzmacht 0,4 / Konkurrenz 0,2 / Teil der Ordnung 0,4 | – | Teil der Ordnung | offen (siehe Abschnitt 11) |

### Gruppe D: Donauübergang (Ponton und Fähre)

| ID | Name | Typ / Einheit | Bereich bzw. p | Standard | Status |
|---|---|---|---|---|---|
| P32 | `Ponton_vorhanden` | Ja/Nein | p = 0,4 | Nein | Brücken gesprengt: vor 1980; Ponton/Fähre: Entscheidung der Autoren |
| P33 | `Uebergang_Kapazitaet` | Bereich, Fahrten pro Tag | 2–20 | 8 | Entscheidung der Autoren |
| P34 | `Uebergang_Stoerung` | Bereich, Störungen pro Jahr (Ereignis „Übergang gestört“) | 1–6 | 3 | Entscheidung der Autoren |
| P35 | `Schmuggelanteil` | Bereich, Anteil des Handels über die Donau | 0,05–0,35 | 0,15 | Entscheidung der Autoren |

### Gruppe E: Landshut innen

| ID | Name | Typ / Einheit | Bereich bzw. p | Standard | Status |
|---|---|---|---|---|---|
| P36 | `Seuchen_Rate` | Bereich, Ausbrüche pro Jahr | 0,3–1,5 | 0,8 | Entscheidung der Autoren |
| P37 | `Zwischenlager_Zwischenfall` | Bereich, Wahrscheinlichkeit pro Jahr | 0,005–0,05 | 0,01 | Entscheidung der Autoren (Annahme: Wache hält alles unter Kontrolle) |
| P38 | `Ackerflaeche_je_Kopf` | Bereich, Hektar | 0,15–0,40 | 0,25 | Vorschlag; mit echten Daten (Landkreis Landshut) zu belegen |
| P39 | `Basisertrag` | Bereich, Tonnen Getreideäquivalent je Hektar, ohne Dünger und Maschinen | 1,5–4,0 | 2,5 | Vorschlag; mit echten Daten zu belegen |

**Anzahl: 39 Parameter** (3 in A, 9 in B, 19 in C, 4 in D, 4 in E). Davon 7 Ja/Nein, 1 Auswahl, der Rest Bereiche. Die Zahlen sind Vorschläge; weitere Parameter kommen dazu, wenn die Autoren offene Punkte (Abschnitt 11) entscheiden.

**Ziehung:** Pro Lauf wird jeder Parameter einmal gezogen (Bereich: gleichverteilt; Ja/Nein: Bernoulli; Auswahl: nach Gewichten). Jede Ziehung nutzt den Zufallszahlengenerator des Laufs.

## 6. Kern-Tagesschleife

Reihenfolge pro simuliertem Tag (`Tagesschritt`):

1. **Kalender, Wetter, Licht:** Datum, Jahreszeit, **Ertragsfaktor** nach der Skizze aus `katastrophe.md`: `(1 − Toenungsstaerke · e^(−t/Abklingzeit)) · Klimagewinn(t)`. Der Klimagewinn steigt linear über die ersten drei Jahre auf seinen Endwert (Modellannahme).
2. **Arbeit:** Die arbeitsfähigen Erwachsenen einer Gasse werden auf Feld, Wache, Handwerk, Pflege und Küche verteilt. Mindestanteile: Wache (inkl. Zwischenlager-Wache, F09) und Feld in Aussaat und Ernte.
3. **Nahrung:** Ernte fällt an den Erntetagen (Mitte Juli bis Mitte Oktober) an: Fläche × Basisertrag × Ertragsfaktor × Arbeitsfaktor, dazu ein kleiner täglicher Gartenertrag. **Verbrauch:** ca. 0,55 kg Getreideäquivalent je Person und Tag (Annahme, mit echten Daten zu belegen). Defizit führt zu Hunger.
4. **Gesundheit:** Hungertote, Seuchen (nach `Seuchen_Rate`, gedämpft durch Hygiene und Quarantäne), Geburten, natürliche Sterblichkeit. Es werden Zähler pro Altersklasse fortgeschrieben, keine Personen.
5. **Beziehungen:** Pro Fraktion: Handel (Salz, Korn, Saatgut, Strom), Spannung, Kontakt ja/nein. **Donau:** Handel mit der Fraktion Nord und mit Gebieten nördlich läuft nur über Ponton oder Fähre, begrenzt durch `Uebergang_Kapazitaet`; ein Teil geht als Schmuggel (`Schmuggelanteil`) am Rat vorbei und erhöht die Spannung.
6. **Ordnung:** Wahlen einmal jährlich (ein Drittel der Räte, wie in `landshut_ordnung.md`); der **Ordnungsindex** (0–1) steigt mit Versorgung und Zusammenhalt und fällt bei Hunger, Seuchen, Banden und Druck der alten Ordnung.
7. **Ereignisse** (Zufall und Kalender): Seuchenausbruch, Bandenbildung, Flüchtlingswelle, Übergang gestört (Ponton/Fähre zerstört oder überfallen), Zwischenlager-Zwischenfall, Gesandte des Salzbunds, Druck der alten Ordnung (Forderungen nach Papst-Ordnung und Goldbergbau, ab 2030), **Ankunft der Caretaker-Flotte** und **Meuterei** (F07, nach P27 und P28).
8. **Ausgabe:** Eine CSV-Zeile (Abschnitt 8) und, nur bei Ereignissen, eine kompakte Protokollzeile.

## 7. Ensemble und Auswahl des Buchlaufs

**Läufe:** Vorschlag **300 Läufe**, jeder mit eigenem Seed (`Basis-Seed + Laufnummer`). *Kurze Begründung:* Bei 300 Läufen liegt der Fehler der geschätzten Mitte nach der Faustregel bei etwa 7 % der Streuung, die Randbereiche (Ausreißer, 5 % ≈ 15 Läufe) sind noch mit Beispielen belegt, und der Rechenaufwand ist gering (Abschnitt 4). Mehr Läufe sind jederzeit per Option möglich.

**Reproduzierbarkeit:** Gleicher Basis-Seed ergibt bei gleichem Compiler und gleicher Version dieselben Läufe. (Ada legt den Algorithmus des Zufallsgenerators nicht fest; bei einem anderen Compiler können die Läufe abweichen.)

**Schlüsselindikatoren** (vier):

| Nr. | Indikator | Einheit |
|---|---|---|
| I1 | Bevölkerung Landshut | Personen |
| I2 | Nahrungsbilanz | Vorrat in Tagen Verbrauch |
| I3 | Ordnungsindex | 0–1 |
| I4 | Fraktionen in Kontakt | Anzahl |

**Abstandsmaß (einfach und eindeutig):**
1. Aus jedem Lauf werden die Indikatoren an **20 Stichtagen** entnommen (alle halbe Jahre, Tag 183, 365, 548, …, bis Lauf-Ende). Das ergibt 4 × 20 = **80 Zahlen pro Lauf**.
2. **Normierung:** Für jede der 80 Zahlen wird über alle Läufe der Median M und der Quartilsabstand Q (Q3 − Q1) bestimmt. Normierter Wert = (x − M) / Q. Ist Q = 0, wird der normierte Wert 0 gesetzt.
3. **Referenzpunkt** ist der Vektor dieser 80 Mediane (normiert: lauter Nullen). Er dient **nur als Messpunkt**, nie als Buchverlauf; die Mediane der Einzelzahlen werden **nicht** zu einem Lauf zusammengesetzt.
4. **Abstand eines Laufs** = √( Summe der Quadrate seiner 80 normierten Werte / 80 ). Alle Indikatoren und Stichtage zählen gleich (Gewichte 1, Vorschlag).
5. **Buchlauf = der Lauf mit dem kleinsten Abstand.** Bei Gleichstand der kleinere Seed.
*Alternative:* der **Medoid** (der Lauf mit der kleinsten Abstandssumme zu allen anderen Läufen); wenn die Autoren keinen Referenzpunkt wollen.

**Ausreißer:** Läufe mit Abstand über Q3 + 1,5 · Q der Abstände (Q = Quartilsabstand der 300 Abstände) werden als **Ausreißer** markiert. Zusätzlich markiert ein Lauf, in dem eine Bedingung eintritt, die bei weniger als 5 % der Läufe vorkommt (z. B. Bevölkerung unter der Hälfte des Medians, Zwischenlager-Zwischenfall, Landshut verliert die Ordnung ganz). Sie sind **Material für Nebenstränge**.

**Alle Berechnungen (Sortieren, Median, Quartile, Abstand) in Ada**, mit `Ada.Containers.Generic_Array_Sort` oder einem eigenen kleinen Sortierverfahren.

## 8. Ausgabedateien

Alle Dateien liegen im Ordner `sim/ergebnis/` (vom Programm angelegt, nicht im Git, außer dem freigegebenen Buchlauf).

**Tageswerte pro Lauf:** `lauf_NNN.csv`, Semikolon als Trenner, Dezimalpunkt, UTF-8, ASCII-Kopfzeile, **eine Zeile pro Tag** (3652 Zeilen).

| Spalte | Inhalt |
|---|---|
| `tag` | Tag seit Start (0 = 21.03.2030) |
| `datum` | JJJJ-MM-TT |
| `bev` | Bevölkerung Landshut |
| `kinder`, `erwachsene`, `alte` | nach Altersklasse |
| `geburten`, `tote_hunger`, `tote_seuche`, `tote_gewalt` | Tageswerte |
| `zuzug` | Zugewanderte und aufgenommene Flüchtlinge |
| `ernte_t` | Ernte des Tages in Tonnen Getreideäquivalent |
| `vorrat_t` | Gesamtvorrat in Tonnen |
| `vorrat_tage` | Vorrat in Tagen Verbrauch (I2) |
| `anteil_feld`, `anteil_wache` | Anteil Arbeitskraft auf Feld und Wache |
| `ordnung` | Ordnungsindex 0–1 (I3) |
| `gassen`, `raete` | Zahl der Gassen und Räte |
| `kontakte` | Fraktionen in Kontakt (I4) |
| `bez_nord`, `bez_hallertau`, `bez_freising`, `bez_muenchen`, `bez_isar`, `bez_amper`, `bez_voralpen`, `bez_salzbund`, `bez_altoetting` | Beziehung −1…+1 |
| `banden` | Zahl der Banden |
| `donau_faehrten`, `donau_gestoert` | Fahrten über die Donau; 1, wenn der Übergang gestört ist |
| `licht_verlust`, `ertragsfaktor` | Anteil PAR-Verlust; Gesamtfaktor Ertrag |
| `flotte` | 0 = fern, 1 = eingetroffen, 2 = Meuterei erfolgt |
| `ereignis` | Kurzcode des Ereignisses des Tages (leer, wenn keins) |

**Protokoll (kompakt):** `lauf_NNN.log`, eine Zeile pro Ereignis: `Tag;Code;Wert`. Ohne Fließtext.

**Ensemble-Zusammenfassung:**
- `ensemble.csv`: **eine Zeile pro Lauf**: `lauf;seed;P01…P39;I1_ende;I2_ende;I3_ende;I4_ende;abstand;ausreisser;grund`.
- `zusammenfassung.txt`: kurze Textdatei mit **Median, Q1, Q3, Min und Max** der vier Indikatoren je Stichtag, der **Buchlauf** (Laufnummer, Seed, Abstand), die **Liste der Ausreißer** mit Grund, und die Parameterwerte des Buchlaufs.
- `buchlauf.csv`: Kopie der Tageswerte des Buchlaufs.

**Konsolenausgabe:** knapp. Ein Einzellauf: **eine Zeile pro simuliertem Jahr**, z. B. `L017 J3 bev=47210 vorr=58d ord=0.71 kont=5`. Ensemble: eine Fortschrittszeile alle 50 Läufe, am Ende eine Zusammenfassung von höchstens zehn Zeilen. Mit der Option `-v` mehr, mit `-q` nur die letzte Zeile.

## 9. Bedienung (Standardfunktionen)

Ein einfaches Kommandozeilenprogramm `wiederaufbau` mit Befehlen (auch als Aufruf mit Argument nutzbar):

| Befehl | Wirkung |
|---|---|
| `parameter` | zeigt den aktuellen Parametersatz kompakt |
| `speichern <name>` | speichert den Parametersatz als `par/<name>.par` (Text, eine Zeile `NAME = WERT`); fragt vor dem Überschreiben nach |
| `laden <name>` | lädt einen Parametersatz |
| `lauf <seed>` | ein Einzellauf mit CSV |
| `ensemble <anzahl> <basisseed>` | Ensemble (Standard 300) |
| `auswahl` | wählt den Buchlauf aus dem gespeicherten Ensemble (ohne neue Simulation) |
| `ergebnis speichern` / `ergebnis laden` | Ensemble-Ergebnisse sichern und wieder einlesen |
| `loeschen <ziel>` | löscht Parametersatz, Lauf oder Ensemble. **Fragt immer: „Sind Sie sicher? (j/N)“**, Standard ist Nein |
| `hilfe`, `ende` | Hilfe, Beenden |

**Sicherung:** Vor dem Überschreiben und Löschen legt das Programm eine Kopie `.bak` an.

## 10. Dateien und Verzeichnisse (Ada)

```
sim/
  SPEC.md                  diese Spezifikation
  wiederaufbau.gpr         gprbuild-Projektdatei (Ada 2012, ASCII-Quelltext)
  src/
    wiederaufbau.adb       Hauptprogramm, Befehlsschleife
    typen.ads              gemeinsame Typen (Tage, Anteile, Zaehler)
    welt_fest.ads          festgelegte Fakten F01-F13 als Konstanten
    parameter.ads/.adb     Parametertabelle P01-P39, Ziehung, Speichern/Laden (.par)
    zufall.ads/.adb        Zufallsgenerator je Lauf (Ada.Numerics)
    gassen.ads/.adb        Gassen-Agenten
    fraktionen.ads/.adb    Fraktionen, Banden, Sonderakteure
    ereignisse.ads/.adb    Zufalls- und Kalenderereignisse
    tagesschritt.ads/.adb  die Tagesschleife (Abschnitt 6)
    lauf.ads/.adb          ein Lauf (Anfangszustand, 3652 Tage)
    ausgabe.ads/.adb       CSV, Protokoll, Konsole
    statistik.ads/.adb     Sortieren, Median, Quartile (in Ada)
    auswahl.ads/.adb       Normierung, Abstand, Buchlauf, Ausreisser
    dialog.ads/.adb        Befehle, "Sind Sie sicher?", Sicherungen
  par/                     gespeicherte Parametersaetze (standard.par)
  ergebnis/                erzeugte Ausgaben (nicht im Git)
  tests/                   kleine Ada-Testprogramme (Median, Abstand, Datum)
  obj/                     Compilerausgaben (nicht im Git)
```

- **Bauen:** `gprbuild -P sim/wiederaufbau.gpr`. Dazu werden GNAT und gprbuild benötigt; sie sind **auf der Box derzeit nicht installiert** (Prüfung und Installation vor dem ersten Code).
- **Quelltext ASCII:** Namen ohne Umlaute (`ae`, `oe`, `ue`); Ausgabetexte in UTF-8.
- **Keine Abhängigkeiten** außer der Ada-Standardbibliothek.

## 11. Offene Fragen an die Autoren (von denen die Spezifikation abhängt)

1. **Erste Gasse (02.06):** Wer ruft die Nachbarn zusammen? Beginnt die Simulation mit schon gebildeten Gassen und Räten oder mit einem Zustand ohne Ordnung?
2. **Wachen und Waffen (02.10):** Wer stellt die Wache, wie bewaffnet ist Landshut? Bestimmt Wachanteil und Gewaltrisiko.
3. **Bundeswehr (offen):** Schutzmacht, Konkurrenz oder Teil der Ordnung (P31)? Wer führt sie?
4. **Zwischenlager (offen):** Stellt die Bundeswehr oder stellen Landshuter Kräfte die Wache?
5. **Gefangene der JVA (02.11)** und **Rechtsprechung (02.12):** Gibt es eine Todesstrafe oder nur Verbannung? Bestimmt Gewalt- und Ordnungsereignisse.
6. **Grundversorgung oder Arbeitspflicht (02.14)** und **Flüchtlingsaufnahme (02.15):** bestimmen die Verteilung der Vorräte und den Zuzug.
7. **Größte innere Gefahr (02.20):** Machthunger, Seuchen, Hunger oder Spaltung? Bestimmt die Gewichtung der Ereignisse.
8. **Grenze der grünen Zone (01.21):** Liegt Landshut innerhalb des Schilds? Wirkt sich auf die Vorgeschichte (Überlebensanteil, P10) aus.
9. **Namen:** Lokale Wirtschaftsverbünde (Name offen) und die deutschen Formen von „Miners“ und „Caretakers“. Sind die Wirtschaftsverbünde ein eigenes Agentenmodell oder dasselbe wie die Gassen?
10. **Entscheidungen zu Fakten, die nur nach 1980 belegt sind** (siehe `quellenpruefung_1980.md`): Neustadt, Freising als Zuflucht, Raffinerie-Treffer, Landau gelb, Dauer „drei Wochen“, Grad der Entvölkerung. Sie sind in der Spezifikation Parameter mit hoher Wahrscheinlichkeit (P04–P09); die Autoren können sie fest setzen oder streichen.
11. **Wirkung der Miners-Restmannschaft (P29):** Was genau passiert konkret in den Jahren bis 2036/37 (Forderungen, Gesandte, Gold, Zwang)? Davon hängen Ereignisse und die Wirkung auf die Ordnung ab.
12. **Tonnen- und Verbrauchsannahmen (P38, P39, 0,55 kg je Tag):** mit echten Daten belegen; wer liefert oder prüft sie?
13. **CSV-Format:** Semikolon und Dezimalpunkt (Vorschlag) oder Komma und Dezimalkomma für deutsche Tabellenprogramme?
14. **Startdatum** 21.03.2030 und **Lauflänge** 3652 Tage: einverstanden?
15. **Gewichte der Indikatoren** und **Ausreißer-Schwelle:** gleiche Gewichte (Vorschlag) oder soll einer (z. B. Ordnung) mehr zählen?

## 12. Meilensteine (Vorschlag)

1. Parametertabelle, Ziehung, Speichern/Laden, Befehlsschleife mit „Sind Sie sicher?“, ohne Modell.
2. Tagesschleife mit Nahrung und Bevölkerung einer Gasse, CSV-Ausgabe.
3. Alle Gassen, Ordnungsindex, Fraktionen, Donauübergang, Ereignisse.
4. Ensemble, Statistik, Abstand, Buchlauf, Ausreißer, Zusammenfassung.
5. Feinabstimmung mit echten Daten und den Entscheidungen der Autoren.

*Freigabe:* Erst wenn die Autoren diese Spezifikation freigeben (ggf. mit Änderungen), beginnt die Umsetzung.
