# Karte und Nachbarn rund um Landshut

> **ENTWURF.** Vorschläge, angelehnt an die echte Landschaft und an die Katastrophe in [`katastrophe.md`](katastrophe.md). Namen, Mächte und Grenzen sind offen, bis die Autoren sie freigeben. Entfernungen sind ungefähre Luftlinien.

## Übersicht (ASCII)

```
                              N
                     REGENSBURG (≈ 60 km)
                Donaustadt, Front des Einmarsches
                         |
   TOTE ZONE             |           Bayerischer Wald:
   Ingolstadt–Abensberg  |           Marschlinie der Heere
   Neustadt a.d.D. brannte          \
        \                |            \
      HALLERTAU          |          DINGOLFING / LANDAU
      (halb unbewohnbar) |          (isarabwärts, offen)
          \              |              /
 W         \             |             /                     O
 FREISING ----- Moosburg - LANDSHUT ---- ISAR 1+2 (Essenbach, ≈ 14 km)
 Domberg,       (Isar)    "im Windschatten"   Sperrzone / Mythos / Streit
 Weihenstephan                |                       \
     |                        |                        \
 MÜNCHEN (≈ 65 km)        Vilsbiburg                    \
 Ruinenfeld, Sammler          |                          \
                     VORALPENLAND (S)                 SALZBUND (SO, ≈ 120 km)
             Hirten- und Holzclans,                Salzach, Hallein,
             Wasserkraft an Isar und Amper         Bad Reichenhall
                              S
```

## Übersicht (Mermaid)

```mermaid
flowchart TB
    R["Regensburg<br/>Donaustadt an der Front"]
    TZ["Tote Zone<br/>Ingolstadt–Abensberg"]
    H["Hallertau<br/>halb unbewohnbar"]
    F["Freising<br/>Domberg + Weihenstephan"]
    M["München<br/>Ruinenfeld"]
    L(("LANDSHUT"))
    I["Isar 1 + 2<br/>Essenbach"]
    V["Voralpenland<br/>Hirten, Holz, Wasserkraft"]
    S["Salzbund<br/>Salzach, Hallein, Reichenhall"]

    R --- L
    TZ --- H --- L
    F --- L
    M --- F
    L --- I --- S
    L --- V
    V --- S
```

## Landshut selbst (ENTWURF)

Landshut liegt im **Windschatten**: nah an der Katastrophe, aber selbst nicht getroffen. Die Stadt hat, was andere nicht mehr haben: intakte Häuser, die Isar mit ihren Armen und Wehren, ein Klinikum, die Hochschule, Ackerland ringsum und eine Burg auf dem Hügel. Genau deshalb kommen alle hierher, Flüchtlinge wie Begehrliche. Wie sich die Stadt ordnet, steht in [`landshut_ordnung.md`](landshut_ordnung.md).

## Norden: Regensburg (ENTWURF)

- **Lage:** an der Donau, rund 60 km nördlich, direkt an der Marschlinie des Einmarsches.
- **Zustand:** beschädigt oder belagert. Möglich sind drei Varianten: besetzt, als Festung gehalten oder halb zerstört und geteilt.
- **Macht:** der Fluss. Wer Regensburg hält, kontrolliert Fähren, Fischerei und den Donauhandel bis Passau und Ulm. Steinerne Brücke und Dom sind die Symbole.
- **Verhältnis zu Landshut:** offen. Bedrohung, Schutzmacht oder Handelspartner, je nachdem, wer dort sitzt.

## Nordwesten: Hallertau und die tote Zone (ENTWURF)

- **Tote Zone:** zwischen Ingolstadt und Abensberg, um die verbrannten Raffinerien, Neustadt an der Donau ausgebrannt. Verseuchter Boden, kein Überleben. Nur Sammler und Ausgestoßene wagen sich an den Rand.
- **Hallertau:** zur Hälfte unbewohnbar. Die andere Hälfte ist ein loser Verbund von Hopfen- und Getreidebauern. Ihr Getreide ist begehrt, ihr Hopfen ein Luxus.
- **Verhältnis zu Landshut:** Kornlieferant und Flüchtlingsquelle; Streit um Schutz gegen Abgaben ist wahrscheinlich.

## Westen: Freising und das tote München (ENTWURF)

- **Freising, Domberg:** eine geistliche Macht, die Schrift, Wissen und Ordnung bewahrt. Sie ist früh überfüllt mit Flüchtlingen und muss Menschen abweisen, die dann isarabwärts nach Landshut ziehen.
- **Weihenstephan:** Brauerei, Hochschule für Landwirtschaft und Lebensmittel, **Saatgutarchiv**. Wer Saatgut braucht, muss mit dem Domberg verhandeln.
- **Moosburg** (≈ 18 km westlich, an der Isar): Pufferzone zwischen Landshut und Freising.
- **München** (≈ 65 km): ein totes Ruinenfeld. Gefährlich, aber voller Material (Werkzeug, Medikamente, Metall, Bücher). Plünderer und Sammler, keine Ordnung.

## Süden: Voralpenland (ENTWURF)

- **Wer dort lebt:** Viehzüchter und Holzfäller zwischen Erding, Vilsbiburg und den Bergen. Eher Clans als ein Staat.
- **Machtfrage:** Wer die **Wasserkraftwerke an Isar und Amper** (z. B. die Werke am Mittlere-Isar-Kanal) wieder zum Laufen bringt, hat Strom und damit Macht.
- **Verhältnis zu Landshut:** Fleisch, Leder, Holz gegen Werkzeug, Medizin und Schutz.

## Osten: Isar 1 und 2 (ENTWURF)

- **Lage:** bei Essenbach, rund 14 km östlich von Landshut, isarabwärts. Beide Blöcke sind abgeschaltet, aber das Zwischenlager mit abgebrannten Brennelementen steht noch.
- **Mögliche Rollen** (die Autoren wählen eine oder mischen):
  1. **Verbotene Zone:** Niemand geht hin, es heißt, dort sei alles verstrahlt.
  2. **Mythos:** Geschichten von leuchtendem Wasser, von Menschen, die zurückkamen und krank wurden, oder von einem Schatz an Technik.
  3. **Streitobjekt:** Landshut und der Salzbund beanspruchen das Gelände, wegen Technik, Kühlwasser, Leitungen oder um es dem anderen nicht zu überlassen.
- **Dahinter:** Dingolfing und Landau an der Isar. Ob dort eine weitere Zone liegt (Irlmaier: „um Landau alles gelb“), ist offen.

## Südosten: der Salzbund (ENTWURF)

- **Lage:** an der Salzach, um Hallein und Bad Reichenhall, rund 120 km südöstlich. Wenn Irlmaiers „vom Watzmann bis zum Wendelstein“ gilt, liegt der Salzbund im verschonten Land.
- **Macht:** **Salz**. Ohne Salz kein Pökeln, kein Haltbarmachen, keine Viehwirtschaft. Wer Salz hat, hat im ersten Winter alle in der Hand.
- **Eigenständig:** eigene Gründungsgeschichte, eigene Herrscher, eigene Zeitlinie. Ganz eigene Erfindung (siehe [`../quellen/inspiration.md`](../quellen/inspiration.md)).
- **Verhältnis zu Landshut:** Handelspartner und Rivale. Der Weg zwischen beiden führt an Isar 1 und 2 vorbei oder über Vilsbiburg und das Inntal.

## Offene Fragen an die Autoren

- Wer sitzt in Regensburg: Besatzer, Festung oder Trümmerstadt?
- Wie stark und wie fromm ist der Freisinger Domberg? Verbündeter oder Rivale?
- Welche Rolle bekommen Isar 1 und 2?
- Wie weit ist der Salzbund schon organisiert, wenn der Roman beginnt?
- Gibt es weitere Mächte (z. B. versprengte Soldaten, eine Bundeswehr-Restgruppe, eine Gruppe aus dem Bayerischen Wald)?
