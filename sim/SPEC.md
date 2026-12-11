# Simulation: Spezifikation (ENTWURF)

> **ENTWURF.** Spezifikation zur Freigabe durch die Autoren. **Noch kein Code.** Alle Wertebereiche, Wahrscheinlichkeiten und Standardwerte sind **Vorschläge** und nicht festgelegt, solange die Autoren sie nicht bestätigen. Grundlage sind [`../welt/katastrophe.md`](../welt/katastrophe.md), [`../welt/karte_nachbarn.md`](../welt/karte_nachbarn.md), [`../welt/landshut_ordnung.md`](../welt/landshut_ordnung.md) und [`../quellen/quellenpruefung_1980.md`](../quellen/quellenpruefung_1980.md).
>
> **Fassung 2** (Dezember 2026): Die kleinste Einheit ist jetzt der **einzelne Mensch**, die Zeitschritte sind **Wochen**, und der Quelltext wird **SPARK-tauglich** geschrieben.
>
> **Fassung 3** (10.12.2026): Abschnitt 10 und 11 enthalten jetzt die Empfehlungen zum Ada/SPARK-Aufbau (Projektdateien, Zahlen, Zufall, Speicher, Entscheidungsschleife, Prüfsummen, Tests). Zahlen und Obergrenzen in den Abschnitten 4, 8 und 9 sind daran angepasst.

## 1. Ziel

Die Simulation spielt durch, wie die „lange, glückliche Zeit“ in Landshut anfangen und verlaufen kann: von der ersten Aussaat im Frühjahr 2030 bis rund zehn Jahre später. Sie liefert dem Buch **einen Verlauf als Rückgrat**: den Lauf, der dem Mittel vieler möglicher Verläufe am nächsten kommt. Auffällige Ausreißer-Läufe bleiben als Material für Nebenstränge erhalten.

## 2. Programmierregeln der Autoren

- **Nur reines Ada** (Ada 2022, GNAT; im Kern die SPARK-Teilmenge). Kein Python und keine anderen Werkzeuge, auch **nicht für Auswertung und Median-Auswahl**.
- **Einfachheit zuerst:** das einfachste Design, das funktioniert.
- **Vollständige Standardfunktionen:** Wo es *speichern* gibt, gibt es *laden*. **Löschen fragt immer „Sind Sie sicher?“.**
- **Kompakte Konsolenausgabe und kompakte Protokolle.**
- **Wochenschritte mit CSV-Ausgabe: eine Zeile pro simulierter Woche** (522 Wochen für zehn Jahre).
- **Agentenbasiert:** Jeder Mensch ist ein Agent.
- **Ada heute, SPARK später ohne Umbau:** Die Regeln dafür stehen in Abschnitt 10.

## 3. Festgelegte Fakten (nie zufällig)

Diese Fakten sind Konstanten im Programm (Paket `Welt_Fest`). Sie werden **nicht** gewürfelt.

| Nr. | Fakt | Status |
|---|---|---|
| F01 | Der Krieg beginnt am **09.09.2029**. | Entscheidung der Autoren |
| F02 | Die **drei finsteren Tage** fallen auf etwa **Ende September 2029**. | Entscheidung der Autoren (vor 1980 belegt, dass es sie gibt) |
| F03 | **Landshut bleibt stehen** und baut sich wieder auf. | Entscheidung der Autoren |
| F04 | Die **Ruinen von Ingolstadt und Abensberg** (Atomschlag). Sie tragen die persönliche Anmerkung der Autoren. | Entscheidung der Autoren |
| F05 | Der **gelbe Staub (YD)** liegt auf der Linie von Prag nach Norden (von der NATO ausgebracht) und ist eine dauerhafte Sperre. | vor 1980 belegt (Aussage 7.12.1952) |
| F06 | **Alle Donaubrücken bis Regensburg sind gesprengt.** Die Donau ist die Trennlinie: Russen nördlich, die Fraktion Nord südlich. Übergänge nur per Ponton oder Fähre. | vor 1980 belegt (Adlmaier 1961) |
| F07 | **Miners** (Restmannschaft) und **Caretakers**. Die Caretaker-Flotte trifft um 2036/37 ein, danach meutern die menschlichen Regierungen. | Entscheidung der Autoren |
| F08 | Die **Bundeswehr** hat ihr Hauptquartier in **Burg Trausnitz**. Sie ist **Schutzmacht**: Sie will in Landshut eine stabile Heimatbasis und errichtet **Kontrollpunkte in der Stadt**, in Synergie mit der städtischen Ordnung. | Entscheidung der Autoren |
| F09 | Das **Brennelemente-Zwischenlager Isar** bei Essenbach/Niederaichbach wird von Landshuts Sicherheitskräften bewacht, notfalls mit Waffengewalt, mit Vorrang. | Entscheidung der Autoren |
| F10 | Alle externen Fraktionen starten **neutral** gegenüber Landshut (Standard). | Entscheidung der Autoren |
| F11 | Das Klima ist dauerhaft **wärmer und feuchter** (Polsprung, Alpenregen, Wein und Südfrüchte). Die Stärke ist ein Parameter (P03). | vor 1980 belegt (wärmer, Wein) / Entscheidung der Autoren (Polsprung) |
| F12 | **Startdatum: 21.03.2030** (Vorschlag: Frühlingsbeginn, erste Aussaat, rund sechs Monate nach der Finsternis). **Lauflänge: 522 Wochen** (3654 Tage, bis 23.03.2040). | Vorschlag; Frühjahr 2030 ist vorerst festgelegt |
| F13 | Der Schild von Altötting vergeht nach den drei finsteren Tagen; die grüne Zone hat danach keinen besonderen Schutz. | Entscheidung der Autoren |
| F14 | **Landshut liegt innerhalb der grünen Zone, im Schild.** | Entscheidung der Autoren (10.12.2026) |
| F15 | **Landshut ist bewaffnet mit dem, was in der Waffenkammer der Polizei liegt.** Der Umfang ist **unbekannt** und wird nicht erfunden (siehe P22). | Entscheidung der Autoren (02.10) |
| F16 | **Anfang:** Es gibt **besorgte, womöglich hungrige Bürger** und **womöglich aggressive Mobs**. Wer die Nachbarn zusammenruft, ist nicht festgelegt (siehe Abschnitt 6.3). Die Anregung dazu stammt aus Literatur nach 1980; die Übernahme ist eine Entscheidung der Autoren. | Entscheidung der Autoren (02.06) |
| F17 | **Die Miners-Restmannschaft bis 2036/37:** Sie versucht, die **päpstliche Ordnung** wiederherzustellen, **etablierte Führungspersonen zu beruhigen**, damit diese mitziehen, und die überlebende Bevölkerung **wieder zu Steuern, Bürokratie** und Ähnlichem zu bringen. | Entscheidung der Autoren |

**Vorgeschichte (September 2029 bis März 2030)** wird nicht Woche für Woche simuliert. Sie wird aus den Parametern der Gruppe B in einem Schritt zum **Anfangszustand am 21.03.2030** verrechnet (wer lebt noch, Vorräte, Flüchtlinge, Zustand der Fraktionen).

**Bevölkerung (Annahme):** Landshut hatte am 31.12.2025 **71.922 Einwohner** (Bayerisches Landesamt für Statistik; Polizeiinspektion Landshut nennt rund 73.000). Für 2029 nehmen wir **73.000** an (die amtliche Vorausberechnung erwartet bis 2044 einen weiteren Zuwachs). Das ist eine **Annahme**; die frühere Rundung „etwa 75.000“ ist damit ersetzt.

## 4. Modellumfang: Wer sind die Agenten?

**Die kleinste Einheit ist der einzelne Mensch**, ein Organismus mit etwa **vier dominanten Werten**, die seine Entscheidungen prägen. Gassen, Haushalte, Verbünde, Mobs, Banden und die Bundeswehr sind **Gruppierungen von Personen**.

### 4.1 Die vier Werte (Vorschlag)

| Nr. | Wert | Bedeutung |
|---|---|---|
| W1 | **Sicherheit / Überleben** | genug zu essen, Schutz vor Gewalt und Krankheit |
| W2 | **Familie / Zugehörigkeit** | Haushalt, Nachbarn, Gasse, Gemeinschaft |
| W3 | **Glaube** | Jesus und Maria, Kirche, Gebet, der Papst als Frage |
| W4 | **Selbstbestimmung / Eigennutz** | eigene Freiheit, eigener Besitz, wenig Fremdbestimmung |

*Begründung (Vorschlag):* W1 und W2 sind die Grundbedürfnisse des Überlebens und der Bindung, die jede Gemeinschaft nach einer Katastrophe prägen. W3 ist in dieser Welt nicht Beiwerk, sondern festgelegt (Gruß, Marienverehrung, Altötting, Papstordnung). W4 ist der notwendige Gegenpol, ohne den weder Widerstand gegen Steuern und Forderungen noch Mobs und Banden erklärbar wären. Gerechtigkeit und Ordnung sind **keine eigenen Werte**, sie ergeben sich aus dem Zusammenspiel. Die Autoren können einen Wert tauschen oder ergänzen.

### 4.2 Die Person

Jede Person hat **Gewichte** über die vier Werte (vier Zahlen, Summe 1000, pro Person gezogen) und einen kleinen Grundzustand:

- **Alter** (Jahre), **Geschlecht** (für Geburten), **Gesundheit** (0–100), **Hunger** (0–100), **Zufriedenheit** (0–100),
- **Fertigkeit** (eine Klasse: Landwirtschaft, Handwerk, Pflege, Wache, Lehre, keine) und ein Fertigkeitsgrad,
- **Haushalt** (Index), **Gasse** (Index oder keine), **Verbund** (Index oder keiner), **Gruppe** (keine, Mob, Bande, Bundeswehr),
- **Neigungen** zum Start: Initiator (ruft Nachbarn zusammen), aggressiv (Mob).

Die Zahl der Personen hängt vom Anfangszustand ab: **73.000 (Annahme) × (1 − Verlustanteil, P10) + Flüchtlinge (P11)**, höchstens **`Max_Persons` = 130.000** (feste Obergrenze der Tabelle, Abschnitt 10; festgelegt von den Autoren, 10.12.2026: die Grenze ist so hoch, dass auch der realistische obere Rand Platz hat). **Herleitung:** oberer Rand der Startbevölkerung 73.000 × (1 − 0,03) ≈ 70.800 (kleinster Verlust, P10) + oberer Rand der Flüchtlinge 40.000 (P11) + Geburten über zehn Jahre ≈ 13.200 (Annahme: höchstens 12 Geburten je 1.000 Einwohner und Jahr bei rund 110.000 Menschen, ohne Abzug der Todesfälle) = rund 124.000; mit etwa 5 % Sicherheitszuschlag gerundet **130.000**. Die Spalte `abgewiesen` bleibt nur als **Sicherheitszähler**: Sie soll in jedem Lauf **0** bleiben. Ist sie größer als 0, ist das ein Hinweis auf einen Fehler oder einen zu kleinen `Max_Persons`, keine Geschichte.

### 4.3 Gruppierungen

- **Haushalt:** 1–6 Personen, teilen Vorrat und Essen.
- **Gasse:** 50–200 Erwachsene (nach `landshut_ordnung.md`), mit Gassenrat; Vorrat, Wache, Ordnung.
- **Wirtschaftsverbund** (Arbeitsbegriff, Name offen): freiwilliger Zusammenschluss; Beitritt ist eine Entscheidung (Abschnitt 7).
- **Mob / Bande:** Personen mit aggressiver Neigung und niedriger Zufriedenheit; eine **Bande** entsteht, wenn mindestens `Banden_Mindestgroesse` (P38) Mitglieder zusammenkommen und einen Anführer haben.
- **Bundeswehr:** Personen der Gruppe Bundeswehr (`Bundeswehr_Staerke`, P23), mit Kontrollpunkten.
- **Externe Fraktionen** (Nord, Hallertau, Freising, München, Wasserkraft Isar, Wasserkraft Amper, Voralpen, Salzbund, Altötting, Russen nördlich der Donau): Sie sind **Gegenüber** von Landshut und werden **grob über Zahlen** abgebildet (Größe, Vorrat, Beziehung). Einzelne Personen von dort werden erst in die Personentabelle aufgenommen, wenn sie nach Landshut kommen (Zuzug, Flüchtlinge). Das ist die einfachste Lösung, die funktioniert.

### 4.4 Rechenaufwand (Schätzung)

- **Personen im Mittel:** ca. 75.000–110.000 (je nach Verlusten, Flüchtlingen und Geburten), im Standardfall rund 90.000; höchstens 130.000.
- **Person-Wochen je Lauf:** ca. 90.000 × 522 ≈ 4,7 · 10⁷. **Für 300 Läufe: ≈ 1,4 · 10¹⁰ Person-Wochen** (am oberen Rand, 110.000 im Mittel, ≈ 1,7 · 10¹⁰).
- **Aufwand je Person-Woche:** zwei Phasen (Entscheiden, Anwenden; Abschnitt 10.5), ein paar gezählte Zufallsziehungen und bei Bedarf eine Entscheidung über vier Gewichte, alles in Ganzzahlen: grob **0,3 bis 2 Mikrosekunden** in kompiliertem Ada mit eingeschalteten Prüfungen (Schätzung, kein Messwert).
- **Gesamt auf einem Kern:** ca. 1,4 · 10¹⁰ × (0,3 … 2 µs) ≈ **1,2 bis 8 Stunden** (oberer Rand bis etwa 9,5 Stunden).
- **Auf einem Ryzen 7 5700U (8 Kerne, 16 Threads, ca. 15 GB RAM):** Jeder Lauf ist ein **eigener Prozess**. Mit **höchstens etwa 14 Prozessen gleichzeitig** (z. B. `xargs -P 14`) und einem realistischen Beschleunigungsfaktor von etwa 6 bis 7 (acht echte Kerne, etwas Gewinn durch die zweiten Threads, Wärmegrenzen des Laptops) dauert das **etwa 10 Minuten bis 1,3 Stunden**, am oberen Rand bis etwa **1,6 Stunden**. **Machbar.**
- **Speicher:** eine Person braucht rund **32 Byte** (kleine Felder mit Wertebereich); 73.000 Personen sind etwa **2,3 MB**, die volle Tabelle (130.000) etwa **4,2 MB**. Mit doppelter Pufferung (alt/neu, Abschnitt 10.5) sind das 8,3 MB; mit den Tabellen für Haushalte und Gassen bleibt ein Prozess unter etwa **15 MB**; 14 Prozesse brauchen zusammen unter **250 MB**. Weit unter dem Arbeitsspeicher.
- **Kein Wechselwirkungsproblem:** Jede Person sieht nur Gruppenwerte der Vorwoche (Gasse, Verbund, Gesamtlage), nicht jede andere Person. Der Aufwand wächst deshalb linear in der Personenzahl, nicht quadratisch.
- **Falls es doch zu langsam ist:** *Minimale Lösung:* weniger Läufe für Entwicklung und Tests (z. B. 50), die vollen 300 nur für die Endfassung; wenn das nicht reicht, 150 Läufe.
- **Parallelität ohne Tasking:** Ein Programmstart rechnet genau **einen Lauf** und schreibt nur seine eigenen Dateien. Die Hülle führt die Ergebnisse danach mit `auswahl` zusammen. So bleibt der Kern frei von Tasks (Abschnitt 10).

## 5. Parameter

**Typen:** *Bereich* (Gleichverteilung zwischen Min und Max, Vorschlag), *Ja/Nein* (Wahrscheinlichkeit p für „Ja“). **Alle Bereiche und Wahrscheinlichkeiten sind Vorschläge.** **Status** = Herkunft der Aussage nach der 1980-Regel: *vor 1980*, *nach 1980* oder *Entscheidung der Autoren*. Die Bundeswehr-Haltung ist jetzt **fest** (F08) und kein Parameter mehr.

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
| P10 | `Verlustanteil_Landshut` | Bereich, Anteil der 73.000 (Annahme) bis Frühjahr 2030 | 0,03–0,20 | 0,08 | Entscheidung der Autoren (Landshut liegt im Schild, F14; Verluste vor allem durch Hunger, Krankheit, Gewalt) |
| P11 | `Fluechtlinge_Winter` | Bereich, Personen | 5.000–40.000 | 15.000 | Entscheidung der Autoren |
| P12 | `Anfangsvorrat` | Bereich, Tage Verbrauch | 30–120 | 60 | Entscheidung der Autoren |

### Gruppe C: Menschen (Werte, Halsstarrigkeit, Anfang)

| ID | Name | Typ / Einheit | Bereich bzw. p | Standard | Status |
|---|---|---|---|---|---|
| P13 | `Wert_Glaube_Mittel` | Bereich, mittleres Gewicht von W3 (0–1) | 0,15–0,40 | 0,28 | Entscheidung der Autoren (hoher Stellenwert von Glaube) |
| P14 | `Wertestreuung` | Bereich, Streuung der Gewichte (0–1) | 0,10–0,50 | 0,25 | Entscheidung der Autoren |
| P15 | `Beharrung` | Bereich, Faktor der Halsstarrigkeit | 0,5–3,0 | 1,5 | Entscheidung der Autoren (Statusquo-Neigung, Abschnitt 7) |
| P16 | `Unzufriedenheit_Daempfung` | Bereich, 0–1 (wie stark Unzufriedenheit die Schwelle senkt) | 0,3–0,9 | 0,6 | Entscheidung der Autoren |
| P17 | `Schwelle_Grund` | Bereich, Nutzenpunkte (0–100) | 5–25 | 12 | Entscheidung der Autoren |
| P18 | `Verbund_Nutzen` | Bereich, Nutzenpunkte, den ein Verbund bietet | 5–40 | 18 | Entscheidung der Autoren |
| P19 | `Mob_Anteil` | Bereich, Anteil Personen mit aggressiver Neigung am Start | 0,01–0,08 | 0,03 | Entscheidung der Autoren (F16) |
| P20 | `Initiator_Anteil` | Bereich, Anteil Personen, die Nachbarn zusammenrufen | 0,01–0,05 | 0,02 | Entscheidung der Autoren (F16; Anregung nach 1980) |
| P21 | `Gassen_Anfangsanteil` | Bereich, Anteil der Personen, die im Frühjahr 2030 schon in einer Gasse sind | 0,0–0,6 | 0,3 | Entscheidung der Autoren; **offen** (siehe Abschnitt 12) |

### Gruppe D: Sicherheit und alte Ordnung

| ID | Name | Typ / Einheit | Bereich bzw. p | Standard | Status |
|---|---|---|---|---|---|
| P22 | `Waffenlage_Polizei` | Bereich, Index 0–1: Anteil der Wachkräfte, die aus der Polizei-Waffenkammer bewaffnet werden können (0 = nur Werkzeug und Schlagwaffen) | 0,10–0,60 | 0,30 | Entscheidung der Autoren; **Inhalt der Waffenkammer unbekannt**, kein Bestand wird erfunden |
| P23 | `Bundeswehr_Staerke` | Bereich, Personen | 100–1.500 | 400 | Entscheidung der Autoren; Größe unbekannt, Annahme |
| P24 | `Druck_Intensitaet` | Bereich, 0–1: Stärke des Ereignisstroms der Miners-Restmannschaft (Steuern, Bürokratie, Papstordnung) | 0,2–0,8 | 0,5 | Entscheidung der Autoren (F17) |
| P25 | `Fuehrungsbeeinflussung` | Bereich, Wahrscheinlichkeit, dass ein Gassenrat die Forderungen annimmt, wenn er „beruhigt“ wird | 0,10–0,70 | 0,35 | Entscheidung der Autoren (F17) |

### Gruppe E: Externe Fraktionen, Flotte

| ID | Name | Typ / Einheit | Bereich bzw. p | Standard | Status |
|---|---|---|---|---|---|
| P26 | `Beziehung_Nord` | Bereich, −1…+1 (0 = neutral) | −0,3…+0,3 | 0 | Entscheidung der Autoren (Standard neutral) |
| P27 | `Beziehung_Hallertau` | wie P26 | −0,3…+0,3 | 0 | wie P26 |
| P28 | `Beziehung_Freising` | wie P26 | −0,3…+0,3 | 0 | wie P26 |
| P29 | `Beziehung_Muenchen` | wie P26 | −0,3…+0,3 | 0 | wie P26 |
| P30 | `Beziehung_Wasserkraft_Isar` | wie P26 | −0,3…+0,3 | 0 | wie P26 |
| P31 | `Beziehung_Wasserkraft_Amper` | wie P26 | −0,3…+0,3 | 0 | wie P26 |
| P32 | `Beziehung_Voralpen` | wie P26 | −0,3…+0,3 | 0 | wie P26 |
| P33 | `Beziehung_Salzbund` | wie P26 | −0,3…+0,3 | 0 | Entscheidung der Autoren (neutral, ehrt Jesus und Maria, Papst nicht nötig) |
| P34 | `Beziehung_Altoetting` | wie P26 | −0,3…+0,3 | 0 | Entscheidung der Autoren |
| P35 | `Wasserkraft_Isar_laeuft` | Ja/Nein (nach EMP und Finsternis) | p = 0,5 | Ja | Entscheidung der Autoren |
| P36 | `Wasserkraft_Amper_laeuft` | Ja/Nein | p = 0,5 | Ja | Entscheidung der Autoren |
| P37 | `Altoetting_Staerke` | Bereich, relativ zum Salzbund (0–1) | 0,2–1,0 | 0,5 | Entscheidung der Autoren (eigene Fraktion, Wallfahrtsort) |
| P38 | `Banden_Mindestgroesse` | Bereich, Personen | 10–40 | 15 | Entscheidung der Autoren |
| P39 | `Flotte_Ankunft` | Bereich, Jahre nach 09.09.2029 | 6,8–7,8 | 7,2 | Entscheidung der Autoren (rund sieben Jahre; enger Bereich) |
| P40 | `Meuterei_Verzug` | Bereich, Tage nach Ankunft | 30–365 | 120 | Entscheidung der Autoren |
| P41 | `Salzbund_Papstrueckhalt` | Bereich, 0–1 | 0,3–1,0 | 0,7 | Papst-Rückkehr: vor 1980; Salzbund: Entscheidung der Autoren |

### Gruppe F: Donauübergang (Ponton und Fähre)

| ID | Name | Typ / Einheit | Bereich bzw. p | Standard | Status |
|---|---|---|---|---|---|
| P42 | `Ponton_vorhanden` | Ja/Nein | p = 0,4 | Nein | Brücken gesprengt: vor 1980; Ponton/Fähre: Entscheidung der Autoren |
| P43 | `Uebergang_Kapazitaet` | Bereich, Fahrten pro Tag | 2–20 | 8 | Entscheidung der Autoren |
| P44 | `Uebergang_Stoerung` | Bereich, Störungen pro Jahr (Ereignis „Übergang gestört“) | 1–6 | 3 | Entscheidung der Autoren |
| P45 | `Schmuggelanteil` | Bereich, Anteil des Handels über die Donau | 0,05–0,35 | 0,15 | Entscheidung der Autoren |

### Gruppe G: Landshut innen

| ID | Name | Typ / Einheit | Bereich bzw. p | Standard | Status |
|---|---|---|---|---|---|
| P46 | `Seuchen_Rate` | Bereich, Ausbrüche pro Jahr | 0,3–1,5 | 0,8 | Entscheidung der Autoren |
| P47 | `Zwischenlager_Zwischenfall` | Bereich, Wahrscheinlichkeit pro Jahr | 0,005–0,05 | 0,01 | Entscheidung der Autoren (Annahme: Wache hält alles unter Kontrolle) |
| P48 | `Ackerflaeche_je_Kopf` | Bereich, Hektar | 0,15–0,40 | 0,25 | Vorschlag; mit echten Daten (Landkreis Landshut) zu belegen |
| P49 | `Basisertrag` | Bereich, Tonnen Getreideäquivalent je Hektar, ohne Dünger und Maschinen | 1,5–4,0 | 2,5 | Vorschlag; mit echten Daten zu belegen |

**Anzahl: 49 Parameter** (A 3, B 9, C 9, D 4, E 16, F 4, G 4); davon **7 Ja/Nein**, der Rest Bereiche. Die Bundeswehr-Haltung (früher P31, Auswahl) ist entfallen, die Zahl der Personen-Parameter (Gruppe C) und der Ereignisstrom der alten Ordnung (P24, P25) sind neu.

**Ziehung:** Pro Lauf wird jeder Parameter einmal gezogen (Bereich gleichverteilt, Ja/Nein per Bernoulli) mit dem eigenen Zufallsgenerator (Abschnitt 10).

## 6. Wochenschritt

### 6.1 Zeit und die n/7-Regel

Ein Schritt ist **eine Woche** (7 Tage, Tag 1 bis 7); **Woche 0** beginnt am 21.03.2030. 522 Wochen decken zehn Jahre ab.

**Abstimmen und Handeln geschehen innerhalb der Woche.** In der Woche, in der ein Beschluss zu handeln gefasst wird, läuft die Handlung mit **n/7 Wirkung**, wobei **n die Zahl der Tage nach dem Abstimmungstag bis zum Ende der Woche** ist. *Interpretation (zur Korrektur durch die Autoren):*
- Jeder Rat (Gassenrat usw.) hält pro Woche **eine Beschlussrunde** ab; der **Abstimmungstag** d (1–7) wird gleichverteilt gezogen.
- Der Beschluss wirkt in dieser Woche mit dem Anteil **n/7 = (7 − d)/7** der Wochenwirkung (Beispiel: Abstimmung am Tag 3 → n = 4 → vier Siebtel). Ab der Folgewoche mit voller Wirkung.
- Wird am Tag 7 abgestimmt, ist n = 0: Die Handlung beginnt erst in der nächsten Woche.
- Gilt für Handlungen mit Arbeitsaufwand (Wache, Feld, Aufnahme, Ordnungsmaßnahmen). **Nicht** betroffen: reine Zustandsänderungen wie Geburten, Hunger oder Wetter, und die Wahlen.

### 6.2 Reihenfolge innerhalb der Woche

1. **Kalender, Wetter, Licht:** Wochenbeginn, Jahreszeit, **Ertragsfaktor** nach `katastrophe.md`: `(1 − Toenungsstaerke · e^(−t/Abklingzeit)) · Klimagewinn(t)` (der Klimagewinn steigt linear über die ersten drei Jahre auf seinen Endwert, Modellannahme; die Exponentialfunktion kommt aus einer vorab berechneten Tabelle).
2. **Beschlüsse:** Jede Gasse hält ihre Beschlussrunde (Tag d, Wirkung n/7): Arbeitsteilung, Wache, Aufnahme, Umgang mit Forderungen.
3. **Arbeit:** Arbeitsfähige Personen werden nach Fertigkeit auf Feld, Wache, Handwerk, Pflege und Küche verteilt (Wirkung nach 6.1).
4. **Nahrung:** Erntewochen sind etwa Woche 17 bis 30 des Jahres (Mitte Juli bis Mitte Oktober): Ernte = Fläche × Basisertrag × Ertragsfaktor × Arbeitsfaktor; dazu ein kleiner Gartenertrag. **Verbrauch:** ca. 0,55 kg Getreideäquivalent je Person und Tag (Annahme, mit echten Daten zu belegen), also 7-mal pro Woche. Defizit erhöht den Hunger der Haushalte.
5. **Gesundheit:** Hunger und Gesundheit verändern sich; Sterbe- und Krankheitswahrscheinlichkeiten je Woche; Seuchen nach `Seuchen_Rate`; Geburten.
6. **Entscheidungen der Personen** (zwei Phasen: `Decide` liest die Vorwoche, `Apply` schreibt den neuen Puffer; Abschnitt 10.5): Beitritt zu Gasse oder Verbund, Befolgen von Forderungen, Mob oder Bande (Abschnitt 7).
7. **Ordnung und Wahlen:** Wahlen einmal im Jahr (ein Drittel der Räte, wie in `landshut_ordnung.md`); der **Ordnungsindex** (0–1) steigt mit Versorgung und Zusammenhalt und fällt bei Hunger, Seuchen, Banden und Druck der alten Ordnung. **Kontrollpunkte der Bundeswehr** senken Gewalt und Mobwirkung (Stärke nach `Bundeswehr_Staerke`).
8. **Externe Fraktionen und Donau:** Handel (Salz, Korn, Saatgut, Strom), Spannung, Kontakt ja/nein. Handel mit dem Norden läuft nur über Ponton oder Fähre (Fahrten pro Woche = 7 × `Uebergang_Kapazitaet`); ein Teil wird geschmuggelt und erhöht die Spannung.
9. **Ereignisse:** Seuchenausbruch, Flüchtlingswelle, Übergang gestört, Zwischenlager-Zwischenfall, Gesandte des Salzbunds, der **Ereignisstrom der alten Ordnung** (6.4), **Ankunft der Caretaker-Flotte** und **Meuterei** (F07, nach P39 und P40).
10. **Ausgabe:** eine CSV-Zeile (Abschnitt 8), bei Ereignissen eine kompakte Protokollzeile.

### 6.3 Der Anfang (Frühjahr 2030)

Zum Start sind `Gassen_Anfangsanteil` der Personen schon in einer Gasse, der Rest lebt in Haushalten ohne Gasse. Es gibt **besorgte, womöglich hungrige Bürger** (die meisten) und **Mobs** (`Mob_Anteil`). Ruft eine Person mit **Initiator-Neigung** und hohem W2 (Zugehörigkeit) die Nachbarn zusammen, entscheiden diese einzeln über den Beitritt (Abschnitt 7). Ab 50 Beitretenden entsteht eine Gasse mit vorläufigem Rat; fehlen die Beitretenden, bleibt die Gruppe klein und wächst später. Wer nicht beitritt, wird umgangen und kann später beitreten. (Die Anregung zu diesem Ablauf steht in `quellen/inspiration.md`; sie gilt als Entscheidung der Autoren.)

### 6.4 Ereignisstrom der alten Ordnung (Miners)

Von Beginn bis zur Meuterei (F07, F17) erzeugt die Restmannschaft der Miners einen **Strom von Forderungen** mit der Stärke `Druck_Intensitaet`. Es gibt drei Arten:
- **Papstordnung:** Forderung, die päpstliche Ordnung (Kirche, Gehorsam, Abgaben an den Salzbund) anzuerkennen.
- **Steuern und Bürokratie:** Forderung nach Abgaben, Listen und Genehmigungen.
- **Beruhigung von Führungspersonen:** Gassenräte und Viertelräte werden mit Zusagen beruhigt; sie nehmen die Forderungen mit Wahrscheinlichkeit `Fuehrungsbeeinflussung` an und tragen sie in ihre Gasse.

Wie die Personen reagieren, bestimmt Abschnitt 7: Ein Gassenrat, der annimmt, erhöht den wahrgenommenen Druck für die Gasse; die Person wägt Gewinn (W1, W3) und Verlust (W4) ab und befolgt oder verweigert.

## 7. Entscheidungen und Halsstarrigkeit (Statusquo-Neigung)

**Menschen sträuben sich, beizutreten oder zuzustimmen.** Funktioniert die bestehende Ordnung, treten sie keinem neuen Wirtschaftsverbund bei; dasselbe gilt für Forderungen des Papstes oder verbundener Organisationen.

**Modell:**
1. Jede Option o (Beitritt zum Verbund, Forderung befolgen, Bande, Gasse) hat für jeden der vier Werte einen **Effekt** E_k(o) zwischen −100 und +100 (aus einer festen Optionstabelle; die Zugehörigkeit hängt zum Beispiel davon ab, wie viele Nachbarn schon beigetreten sind).
2. **Nutzen** U_i(o) = Σ w_ik · E_k(o) / 1000, mit den Gewichten w_ik der Person i. Der Nutzen des Status quo U_i(sq) folgt aus dem aktuellen Zustand (Hunger, Sicherheit, Gasse, Glaube, Auflagen).
3. **Wahrgenommener Gewinn:** G_i = U_i(o) − U_i(sq).
4. **Schwelle:** S_i = `Schwelle_Grund` · `Beharrung` · (1 − `Unzufriedenheit_Daempfung` · u_i), wobei u_i = (100 − Zufriedenheit_i) / 100 die Unzufriedenheit ist (0 bis 1).
5. **Entscheidung:** Die Person tritt bei bzw. befolgt, **wenn G_i deutlich über S_i liegt** (G_i > S_i). Sonst bleibt alles beim Alten.
6. **Wirkung:** Je größer `Beharrung`, desto höher die Schwelle für alle. Je unzufriedener eine Person, desto niedriger ihre Schwelle: Wer Hunger leidet oder in einer schlechten Ordnung lebt, ist eher bereit zu wechseln.

Die Entscheidung wird nur geprüft, wenn eine Option der Person tatsächlich angeboten wird (Einladung der Gasse, Forderung, Anwerbung durch eine Bande), nicht jede Woche für jede Option. Das hält den Aufwand klein.

## 8. Ensemble und Auswahl des Buchlaufs

**Läufe:** Vorschlag **300 Läufe**, jeder mit eigenem Seed: `SplitMix64(Basis-Seed, Laufnummer)` (Abschnitt 10.3). *Kurze Begründung:* Bei 300 Läufen liegt der Fehler der geschätzten Mitte nach der Faustregel bei etwa 7 % der Streuung, die Randbereiche (5 % ≈ 15 Läufe) sind noch mit Beispielen belegt, und der Rechenaufwand ist mit bis zu 14 parallelen Prozessen tragbar (Abschnitt 4.4).

**Reproduzierbarkeit:** Der Zufallsgenerator ist **selbst geschrieben**, der Kern rechnet nur mit Ganzzahlen (Abschnitt 10). Gleicher Basis-Seed ergibt auf jedem Rechner, mit `-O0` wie mit `-O2` und mit jeder GNAT-Fassung dieselben Läufe. Geprüft wird das über die **Prüfsumme des Zustands** an jeder Stichwoche (Abschnitt 10.6).

**Schlüsselindikatoren** (vier):

| Nr. | Indikator | Einheit |
|---|---|---|
| I1 | Bevölkerung Landshut | Personen |
| I2 | Nahrungsbilanz | Vorrat in Tagen Verbrauch |
| I3 | Ordnungsindex | 0–1 |
| I4 | Fraktionen in Kontakt | Anzahl |

**Abstandsmaß (einfach und eindeutig):**
1. Aus jedem Lauf werden die Indikatoren an **20 Stichwochen** entnommen: alle **26 Wochen** (Woche 26, 52, 78, …, 520). Das ergibt 4 × 20 = **80 Zahlen pro Lauf**.
2. **Normierung:** Für jede der 80 Zahlen werden über alle Läufe der Median M und der Quartilsabstand Q (Q3 − Q1) bestimmt. Normierter Wert = (x − M) / Q. Ist Q = 0, wird der normierte Wert 0 gesetzt.
3. **Referenzpunkt:** der Vektor der 80 Mediane (normiert: lauter Nullen), **nur als Messpunkt**, nie als Buchverlauf. Die Mediane der Einzelzahlen werden **nicht** zu einem Lauf zusammengesetzt.
4. **Abstand eines Laufs** = √( Summe der Quadrate seiner 80 normierten Werte / 80 ). Alle Indikatoren und Stichwochen zählen gleich (Gewichte 1, Vorschlag).
5. **Buchlauf = der Lauf mit dem kleinsten Abstand.** Bei Gleichstand der kleinere Seed.
*Alternative:* der **Medoid** (kleinste Abstandssumme zu allen anderen Läufen), wenn die Autoren keinen Referenzpunkt wollen.

**Ausreißer:** Läufe mit Abstand über Q3 + 1,5 · Q der Abstände werden als **Ausreißer** markiert. Zusätzlich markiert ein Lauf, in dem eine Bedingung eintritt, die bei weniger als 5 % der Läufe vorkommt (z. B. Bevölkerung unter der Hälfte des Medians, Zwischenlager-Zwischenfall, Landshut verliert die Ordnung ganz). Sie sind **Material für Nebenstränge**.

**Alle Berechnungen (Sortieren, Median, Quartile, Abstand) in Ada.** Sie liegen in der **Hülle**, nicht im Kern: Sie lesen die fertigen Dateien aller Läufe und gehören nicht zum Wochenschritt. Die Hülle darf dafür Gleitkomma und `Ada.Containers` verwenden.

## 9. Ausgabedateien

Alle Dateien liegen im Ordner `sim/ergebnis/` (vom Programm angelegt, nicht im Git, außer dem freigegebenen Buchlauf).

**Wochenwerte pro Lauf:** `lauf_NNN.csv`, Semikolon als Trenner, Dezimalpunkt, UTF-8, ASCII-Kopfzeile, **eine Zeile pro Woche** (522 Zeilen).

| Spalte | Inhalt |
|---|---|
| `woche` | Woche seit Start (0 = 21.03.2030) |
| `datum` | Wochenbeginn, JJJJ-MM-TT |
| `bev` | Bevölkerung Landshut |
| `kinder`, `erwachsene`, `alte` | nach Altersklasse |
| `geburten`, `tote_hunger`, `tote_seuche`, `tote_gewalt` | Wochenwerte |
| `zuzug` | aufgenommene Flüchtlinge und Zugezogene |
| `abgewiesen` | Sicherheitszähler: nicht aufgenommene Personen, weil die Tabelle voll ist (`Max_Persons`); **soll immer 0 sein** |
| `ernte_t` | Ernte der Woche in Tonnen Getreideäquivalent |
| `vorrat_t` | Gesamtvorrat in Tonnen |
| `vorrat_tage` | Vorrat in Tagen Verbrauch (I2) |
| `anteil_hunger` | Anteil der Personen mit Hunger über der Schwelle |
| `zufriedenheit` | mittlere Zufriedenheit 0–100 |
| `w1`, `w2`, `w3`, `w4` | mittlere Gewichte der vier Werte |
| `anteil_feld`, `anteil_wache` | Anteil Arbeitskraft auf Feld und Wache |
| `ordnung` | Ordnungsindex 0–1 (I3) |
| `gassen`, `raete`, `anteil_gasse` | Zahl der Gassen und Räte; Anteil der Personen in einer Gasse |
| `verbuende`, `anteil_verbund` | Zahl der Verbünde; Anteil der Personen in einem Verbund |
| `mob`, `banden` | Personen in Mobs; Zahl der Banden |
| `beschluesse` | Zahl der gefassten Beschlüsse |
| `druck`, `druck_befolgt` | Intensität des Stroms der alten Ordnung; Anteil, der Forderungen befolgt |
| `kontakte` | Fraktionen in Kontakt (I4) |
| `bez_nord`, `bez_hallertau`, `bez_freising`, `bez_muenchen`, `bez_isar`, `bez_amper`, `bez_voralpen`, `bez_salzbund`, `bez_altoetting` | Beziehung −1…+1 |
| `donau_faehrten`, `donau_gestoert` | Fahrten über die Donau in der Woche; Anzahl gestörter Tage |
| `licht_verlust`, `ertragsfaktor` | Anteil PAR-Verlust; Gesamtfaktor Ertrag |
| `flotte` | 0 = fern, 1 = eingetroffen, 2 = Meuterei erfolgt |
| `ereignis` | Kurzcode des Ereignisses der Woche (leer, wenn keins) |

**Protokoll (kompakt):** `lauf_NNN.log`, eine Zeile pro Ereignis: `Woche;Code;Wert`. An jeder Stichwoche (alle 26 Wochen) zusätzlich eine Zeile `Woche;HASH;<FNV-1a-Prüfsumme des Zustands, hexadezimal>` (Abschnitt 10.6).

Jeder Lauf schreibt **nur seine eigenen Dateien** (`lauf_NNN.*`). Die folgenden Dateien schreibt allein der Befehl `auswahl` der Hülle.

**Ensemble-Zusammenfassung:**
- `ensemble.csv`: **eine Zeile pro Lauf**: `lauf;seed;P01…P49;I1_ende;I2_ende;I3_ende;I4_ende;abstand;ausreisser;grund`.
- `zusammenfassung.txt`: **Median, Q1, Q3, Min und Max** der vier Indikatoren je Stichwoche, der **Buchlauf** (Laufnummer, Seed, Abstand), die **Liste der Ausreißer** mit Grund, die Parameterwerte des Buchlaufs.
- `buchlauf.csv`: Kopie der Wochenwerte des Buchlaufs.

**Konsolenausgabe:** knapp. Ein Einzellauf: **eine Zeile pro simuliertem Jahr**, z. B. `L017 J3 bev=47210 vorr=58d ord=0.71 kont=5`. Ensemble (Startskript mit `xargs -P 14`): jeder Lauf meldet nur seine Schlusszeile; `auswahl` gibt höchstens zehn Zeilen aus. Mit `-v` mehr, mit `-q` nur die letzte Zeile.

## 10. Programmierregeln für SPARK-Tauglichkeit

Ziel: **Heute reines Ada, später SPARK ohne Umbau.** Der Kern ist von Anfang an SPARK-Quelltext (`pragma SPARK_Mode (On)`) und wird von Anfang an mit der Flussanalyse geprüft; die Beweise der Inhalte (Vor- und Nachbedingungen, Invarianten) kommen später.

*Empfehlungen von Carbon & Code (Studio-Bot), 10.12.2026, eingearbeitet in die Regeln 10.1 bis 10.8.*

**Aufteilung:**
- **Kern** (SPARK): Typen, feste Fakten, Parameter, Zufallsgenerator, Personen- und Gruppentabellen, Entscheidung, Wochenschritt, Prüfsumme. **Keine Ein- und Ausgabe, keine Dateien, keine Statistik über Läufe.**
- **Hülle** (reines Ada, nicht SPARK): Hauptprogramm, Befehle, Dialog, Dateien, CSV, Konsole, Speichern und Laden, Statistik und Auswahl des Buchlaufs. Nur hier dürfen Ausnahmen vorkommen, und nur für Ein- und Ausgabefehler.

### 10.1 Aufbau und Bau

- **`kern.gpr`** ist ein **Bibliotheksprojekt**. **Jede** Spezifikation und **jeder** Rumpf im Kern beginnt mit `pragma SPARK_Mode (On);`.
- **`app.gpr`** ist die Hülle und bindet den Kern ein (`with "kern.gpr";`).
- **`tests/`** hat eine **eigene Projektdatei** (`tests.gpr`) mit **einfachen Ada-Testprogrammen** (je ein Hauptprogramm, Ergebnis als Rückgabewert und eine Zeile Ausgabe). **Kein AUnit.**
- **Schalter für Entwicklung und Tests:** `-gnat2022 -gnatwa -gnatwe -gnatVa -gnata` (alle Warnungen, Warnungen sind Fehler, Gültigkeitsprüfungen, Zusicherungen aktiv).
- **Schalter für den Normalbau:** dieselben Prüfungen bleiben **eingeschaltet**; es kommt nur `-O2` dazu. Kein `-gnatp`.
- **`kern/gnat.adc`** legt Beschränkungen fest, die der Compiler erzwingt:
  ```ada
  pragma Restrictions (No_Allocators);
  pragma Restrictions (No_Tasking);
  pragma Restrictions (No_Access_Subprograms);
  pragma Restrictions (No_Recursion);
  pragma Restrictions (No_Floating_Point);
  ```
- **Flussanalyse vom ersten Tag an:** `gnatprove -P kern.gpr --mode=flow` gehört zu jedem Bau des Kerns (Installation über Alire: `alr get gnatprove`). Beweise mit `--mode=prove` folgen später.

### 10.2 Zahlen

- **Kein Gleitkomma und kein Festkomma im Kern.** Alles sind Ganzzahltypen mit Wertebereich (durch `No_Floating_Point` erzwungen).
- **Gewichte:** `type Weight is range 0 .. 1000;` Zwischenprodukte (z. B. Gewicht × Effekt, Summen über Personen) in einem **eigens deklarierten breiteren Typ**, z. B. `type Wide is range 0 .. 10**9;` (bzw. mit Vorzeichen, wo Effekte negativ sind). Nie in `Integer` rechnen.
- **Jedes Unterprogramm, das Gewichte ändert,** trägt die Nachbedingung „Summe der vier Gewichte = 1000“ (`Post`).
- **Normierung auf 1000** mit dem **Verfahren der größten Reste**: erst ganzzahlig abrunden, dann die fehlenden Einheiten an die Werte mit den größten Resten verteilen; **bei gleichen Resten entscheidet die feste Reihenfolge der Indizes** (W1 vor W2 vor W3 vor W4).
- **Andere Größen:** eigene Typen (`type Gesundheit is range 0 .. 100;`, Anteile und Wahrscheinlichkeiten in Tausendstel). Die Exponentialfunktion für den Ertragsfaktor kommt aus einer vorab berechneten **Ganzzahltabelle**.

### 10.3 Zufallsgenerator

- **PCG32** oder **xoshiro128\*\*** auf `Interfaces.Unsigned_32` bzw. `Interfaces.Unsigned_64` (modulare Typen, Überlauf ist dort definiert).
- **Der Zustand ist ein Datensatz**, der als `in out` übergeben wird; **nie** eine globale Variable.
- **Seeds:** `SplitMix64(Basis-Seed, Laufnummer)`.
- **Gezählte Schlüssel:** Jede Ziehung im Wochenschritt hat einen Schlüssel `(Lauf, Woche, Person, Zweck)`, der zu einer Zahl verrechnet (gehasht) wird. So hängt das Ergebnis **nicht von der Reihenfolge der Schleifen** ab, und `Decide` bleibt eine reine Funktion. Die Zweck-Codes sind eine feste Aufzählung (Gesundheit, Hunger, Abstimmungstag, Beitritt usw.).
- **Begrenzte Ziehungen** (z. B. Abstimmungstag 1–7) per **Zurückweisung** oder mit dem **Multiplizieren-und-Schieben-Verfahren nach Lemire**, **nie mit `mod`** (sonst sind kleine Werte bevorzugt).
- Kein `Ada.Numerics.*_Random`.

### 10.4 Speicher

- `Max_Persons : constant := 130_000;` (Herleitung in Abschnitt 4.2) `subtype Person_Id is Positive range 1 .. Max_Persons;` dazu ein **Zähler** `Count` der belegten Einträge.
- **Ein Feld aus Datensätzen** mit kleinen Feldern mit Wertebereich, **etwa 32 Byte je Person**: Alter, Geschlecht, Gesundheit, Hunger, Zufriedenheit, Fertigkeit und Grad, vier Gewichte, Haushalt, Gasse, Verbund, Gruppe, Neigungen. Für 73.000 Personen etwa **2,3 MB**, für die volle Tabelle etwa **4,2 MB**.
- Die Tabelle liegt **auf Bibliotheksebene** in einem Paket mit `Abstract_State` (z. B. `package Bevoelkerung with Abstract_State => Personen_Tabelle`), **nie** als lokale Variable einer Prozedur (Stapelgröße).
- **Haushalte und Gassen** (und Verbünde, Banden) sind **Indizes** in eigene begrenzte Tabellen (`Max_Haushalte`, `Max_Gassen`, …, je mit `Count`). **Keine Zeiger.**
- **Jedes Feld jedes Datensatzes hat einen Vorgabewert.**
- **Kein `Ada.Containers` im Kern.**

### 10.5 Entscheidungsschleife

- **Zwei Phasen je Woche:**
  1. `function Decide (P : Person; Ctx : Week_Context; Key : Rng_Key) return Decision` ist **rein** und liest **nur den Zustand der Vorwoche**.
  2. `Apply` schreibt die Entscheidungen in den **neuen Puffer**.
- **Doppelte Pufferung** des Zustands (`Old`/`New`); nach der Woche werden die Rollen getauscht. So liest keine Person schon die Entscheidung einer anderen aus derselben Woche.
- `Decide` wird **nach Wertdimension aufgeteilt**: je eine kleine reine Funktion für den Beitrag von Sicherheit, Zugehörigkeit, Glaube und Selbstbestimmung, dazu eine für die Schwelle (Abschnitt 7).
- **Nur `for`-Schleifen über statische Bereiche** (bis `Count` innerhalb von `1 .. Max_Persons`). Eine `while`-Schleife braucht ein `pragma Loop_Variant`.
- **Jede Schleife** bekommt einen Platzhalter für die Schleifeninvariante, gekennzeichnet im Format, das die Autoren schon in einem anderen Ada/SPARK-Projekt verwenden:
  ```ada
  --  PROOF-LATER: Importance N/10, Urgency N/10, SPARKn
  --  pragma Loop_Invariant (...);
  ```
  (SPARKn = angestrebte Beweisstufe SPARK1 bis SPARK4, oder `Ada`, wenn kein Beweis geplant ist.) Dasselbe Kennzeichen steht über jedem Unterprogramm mit offenen Beweisen.

### 10.6 Determinismus und Ensemble

- **Jeder Lauf ist ein eigener Prozess**, gestartet mit seiner Laufnummer, und schreibt **nur seine eigenen Ausgabedateien**.
- **Die Median-Auswahl liegt in der Hülle** (Abschnitt 8).
- **Prüfsumme:** Der Kern berechnet an jeder Stichwoche (alle 26 Wochen) eine **FNV-1a-Prüfsumme über den vollständigen Zustand** (Personen, Gruppen, Fraktionen, Vorräte, Zufallszustand); die Hülle schreibt sie ins Protokoll.
- **Gleicher Seed → gleiche Prüfsumme**, mit `-O0` wie mit `-O2` und über GNAT-Fassungen hinweg. Das ist die **wichtigste Prüfung gegen Rückschritte**.
- **Höchstens etwa 14 Prozesse gleichzeitig** auf dem Ryzen 7 5700U, z. B. `seq 1 300 | xargs -P 14 -I{} ./wiederaufbau lauf {}`.

### 10.7 Tests (erst der rote Test, dann die Korrektur)

- **Goldene Prüfsummen:** eine **Testbevölkerung mit 100 Personen** über **52 Wochen**; die Prüfsummen der Stichwochen sind festgeschrieben.
- **Eigenschaftsprüfungen nach jedem Wochenschritt:** Gewichte ergeben 1000, alle Felder liegen im Wertebereich, Haushaltsgrößen stimmen mit den Personen überein.
- **Reproduzierbarkeit:** ein Lauf zweimal, die Prüfsummen müssen gleich sein.
- Jede Korrektur beginnt mit einem Test, der den Fehler zeigt (rot), dann folgt die Korrektur (grün).

### 10.8 Umbaufallen, die schon jetzt vermieden werden

- **Ausnahmen zur Ablaufsteuerung** (im Kern gar keine: Fehler über einen Aufzählungstyp `Status`).
- **Nebenwirkungen und versteckte globale Variablen:** jedes Unterprogramm trägt schon jetzt einen `Global`-Vertrag (später auch `Depends`); Funktionen ändern nichts.
- **Aliasing:** dasselbe Feld nie zugleich als Eingabe und Ausgabe übergeben (deshalb `Old`/`New`).
- **Im Kern verboten:** `Text_IO`, `'Image`, `Unchecked_Conversion`, getaggte Typen, dynamische Bindung, Generics, die nicht SPARK sind.
- **`out`-Parameter** werden nie gelesen, bevor sie geschrieben sind.
- **Datensatzfelder ohne Vorgabewert.**
- **Unbegrenzte Felder:** stattdessen eine Konstante `Max_…` plus `Count`.
- Weiterhin: keine Zeiger, kein `goto`, keine Rekursion; Datum aus der Wochennummer (kein `Ada.Calendar` im Kern); ASCII-Quelltext (Namen ohne Umlaute).

**Weiterhin:** alles in Ada, Bau mit `gprbuild`, **Speichern und Laden** vollständig, **„Sind Sie sicher?“ vor dem Löschen**, kompakte Ausgabe.

**Befehle** (Hülle): `parameter`, `speichern <name>`, `laden <name>`, `lauf <laufnummer> [<basisseed>]` (ein Lauf, ein Prozess), `auswahl` (liest alle Läufe, schreibt Zusammenfassung und Buchlauf), `ergebnis speichern`/`laden`, `loeschen <ziel>` (**„Sind Sie sicher? (j/N)“**, Standard Nein), `hilfe`, `ende`. Das Ensemble startet ein kleines Skript (`ensemble.sh`, nur `seq` und `xargs -P 14`). Vor Überschreiben und Löschen entsteht eine `.bak`-Kopie; Überschreiben fragt nach.

## 11. Dateien und Verzeichnisse (Ada)

```
sim/
  SPEC.md                    diese Spezifikation
  kern.gpr                   Bibliotheksprojekt, SPARK (Ada 2022)
  app.gpr                    Huelle, with "kern.gpr"
  ensemble.sh                startet 300 Laeufe mit xargs -P 14
  kern/                      SPARK_Mode (On) in jeder Datei (Abschnitt 10)
    gnat.adc                 Restrictions (10.1)
    typen.ads                Wertebereiche, Weight, Wide, Status, Max_-Konstanten
    welt_fest.ads            feste Fakten F01-F17
    parameter.ads/.adb       Parametertabelle P01-P49, Ziehung
    zufall.ads/.adb          PCG32 oder xoshiro128**, SplitMix64, Schluessel-Hash, Lemire
    bevoelkerung.ads/.adb    Personentabelle (Abstract_State), Old/New
    gruppen.ads/.adb         Haushalte, Gassen, Verbuende, Banden, Bundeswehr
    fraktionen.ads/.adb      externe Fraktionen (Zahlen)
    entscheidung.ads/.adb    Decide je Wertdimension, Schwelle (Abschnitt 7)
    ereignisse.ads/.adb      Zufalls- und Kalenderereignisse, Strom der alten Ordnung
    wochenschritt.ads/.adb   Decide/Apply, Wochenschleife (Abschnitt 6)
    pruefsumme.ads/.adb      FNV-1a ueber den Zustand
  huelle/                    reines Ada, nicht SPARK
    wiederaufbau.adb         Hauptprogramm, Befehlsschleife
    ausgabe.ads/.adb         CSV, Protokoll, Konsole
    dateien.ads/.adb         Speichern, Laden, Sicherung (.bak)
    dialog.ads/.adb          Befehle, "Sind Sie sicher?"
    statistik.ads/.adb       Sortieren, Median, Quartile
    auswahl.ads/.adb         Normierung, Abstand, Buchlauf, Ausreisser
  tests/
    tests.gpr                eigene Projektdatei, ohne AUnit
    test_gold.adb            100 Personen, 52 Wochen, goldene Pruefsummen
    test_eigenschaften.adb   Pruefungen nach jedem Wochenschritt
    test_wiederholung.adb    zweimal laufen, Pruefsummen vergleichen
    test_zufall.adb          Zufall, Lemire, SplitMix64
    test_auswahl.adb         Median, Abstand
    fixtures/                Testbevoelkerung, goldene Pruefsummen
  par/                       gespeicherte Parametersaetze (standard.par)
  ergebnis/                  erzeugte Ausgaben (nicht im Git)
  obj/                       Compilerausgaben (nicht im Git)
```

- **Bauen:** `gprbuild -P sim/app.gpr` (Kern wird mitgebaut), Tests mit `gprbuild -P sim/tests/tests.gpr`, Flussanalyse mit `gnatprove -P sim/kern.gpr --mode=flow`. GNAT, gprbuild und gnatprove sind **auf der Box derzeit nicht installiert**; Installation über Alire vor dem ersten Code.
- **Keine Abhängigkeiten** außer der Ada-Standardbibliothek (in der Hülle) und `Interfaces` (im Kern).

## 12. Offene Fragen an die Autoren (von denen die Spezifikation abhängt)

1. **Anfangszustand der Gassen:** Seit der Katastrophe sind rund sechs Monate vergangen. Haben sich im Frühjahr 2030 schon Gassen gebildet (`Gassen_Anfangsanteil`, Vorschlag 0,3), oder beginnt die Ordnung erst jetzt mit besorgten Bürgern und Mobs? In `landshut_ordnung.md` bilden sich die ersten Gassen schon im Herbst 2029.
2. **Zahl der Wachkräfte und Waffenkammer:** Der Inhalt der Polizei-Waffenkammer ist unbekannt (P22). Soll es dabei bleiben, oder gibt es Hinweise (z. B. eine Bürgerwehr, Jäger und Sportschützen mit eigenen Waffen)?
3. **Bundeswehr:** Stärke (P23), wer sie führt, und wie ihre Kontrollpunkte mit den Gassenräten zusammenarbeiten (Befehlsweg, Zuständigkeit).
4. **Zwischenlager:** Stellt die Bundeswehr oder stellen Landshuter Kräfte die Wache?
5. **Vier Werte:** Sind Sicherheit/Überleben, Familie/Zugehörigkeit, Glaube und Selbstbestimmung/Eigennutz die richtigen vier? Soll ein Wert (z. B. Gerechtigkeit) dazukommen oder getauscht werden?
6. **n/7-Regel:** Stimmt die Auslegung (Abstimmung an einem zufälligen Tag, Wirkung (7 − d)/7 in der Woche, Zählung nur für Arbeitshandlungen)? Oder soll der Abstimmungstag fest sein (z. B. Sonntag)?
7. **Wirkung der alten Ordnung (P24, P25):** Was genau fordert die Restmannschaft konkret, von wem (Salzbund, ein Gesandter des Papstes), und womit droht oder lockt sie? Welche Forderungen sind für Landshut spürbar?
8. **Mobs:** Sind sie Landshuter Bürger in Not oder Zugewanderte? Sollen sie eine Rolle als Gegner der Gassen spielen?
9. **Anführer von Banden:** Entsteht ein Anführer von selbst (hoher Wert W4 und hohe Führungsneigung), oder sollen die Autoren Anführer als Figuren vorgeben?
10. **Namen:** Lokale Wirtschaftsverbünde (Name offen) und deutsche Formen von „Miners“ und „Caretakers“. Sind die Wirtschaftsverbünde dasselbe wie Gassen oder eine eigene Gruppierung (hier: eigene Gruppierung)?
11. **Fakten, die nur nach 1980 belegt sind** (siehe `quellenpruefung_1980.md`): Neustadt, Freising als Zuflucht, Raffinerie-Treffer, Landau gelb, „drei Wochen“, Entvölkerung. Hier Parameter mit hoher Wahrscheinlichkeit (P04–P09); die Autoren können sie fest setzen oder streichen.
12. **Echte Daten:** Ackerfläche je Kopf (P48), Basisertrag (P49), Verbrauch 0,55 kg je Tag, Haushaltsgröße: mit amtlichen Daten belegen; wer prüft?
13. **CSV-Format:** Semikolon und Dezimalpunkt (Vorschlag) oder Komma und Dezimalkomma für deutsche Tabellenprogramme?
14. **Startdatum** 21.03.2030 und **Lauflänge** 522 Wochen (bis 23.03.2040): einverstanden?
15. **Bevölkerung:** Annahme 73.000 bei Start (aktuell 71.922 amtlich): einverstanden?
16. ~~**Obergrenze der Personen:**~~ **Beantwortet. Festgelegt von den Autoren (10.12.2026):** Die Grenze wird so hoch gesetzt, wie es der Realismus verlangt: `Max_Persons` = 130.000 (Herleitung in Abschnitt 4.2); `abgewiesen` ist nur ein Sicherheitszähler und soll 0 bleiben.
17. **Gewichte der Indikatoren** und **Ausreißer-Schwelle:** gleiche Gewichte (Vorschlag) oder soll einer (z. B. Ordnung) mehr zählen?

## 13. Meilensteine (Vorschlag)

1. Projektdateien, `gnat.adc`, Flussanalyse und Tests (rot zuerst); Parametertabelle, Ziehung, eigener Zufallsgenerator, Speichern/Laden, Befehlsschleife mit „Sind Sie sicher?“, ohne Modell.
2. Person und Haushalt: Nahrung, Hunger, Gesundheit, Bevölkerung, Wochenausgabe.
3. Gassen, Entscheidungen und Halsstarrigkeit, Ordnungsindex, Bundeswehr, Mobs.
4. Externe Fraktionen, Donauübergang, Ereignisse, Strom der alten Ordnung, Flotte.
5. Ensemble, Statistik, Abstand, Buchlauf, Ausreißer, Zusammenfassung; Messung der Laufzeit gegen die Schätzung.
6. Feinabstimmung mit echten Daten und den Entscheidungen der Autoren.

*Freigabe:* Erst wenn die Autoren diese Spezifikation freigeben (ggf. mit Änderungen), beginnt die Umsetzung.
