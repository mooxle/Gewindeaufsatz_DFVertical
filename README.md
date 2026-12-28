# Gewindeaufsatz für das DF-Vertical-Transportrohr

Schraubverschluss aus dem 3D-Drucker für ein 20-mm-Elektrorohr, in dem der Teleskopstrahler einer Draussenfunker Vertical transportiert wird. Einfach aufgesteckte Kappen gehen unterwegs schnell verloren, diese hier wird verschraubt.

![Gewindehülse auf dem Rohr, darüber die Kappe](bilder/ansicht.png)

Der Verschluss besteht aus zwei Teilen:

- **Gewindehülse:** wird außen auf das Rohrende geklebt und bleibt dort.
- **Gewindekappe:** wird von Hand auf- und abgeschraubt.

Bei abgeschraubter Kappe bleibt die Öffnung 18 mm weit, der 16,2 mm dicke Strahler lässt sich also durch die Hülse herausziehen.

> **Stand:** am CAD-Modell geprüft, noch nicht gedruckt erprobt. Vor dem Kleben unbedingt alles trocken zusammenstecken.

## Passt es zu deinem Rohr?

| Maß | Ausgelegt für |
|---|---|
| Rohr außen | 20 mm |
| Rohr-Wandstärke | 1,64 mm (innen also 16,72 mm) |
| Strahler | 16,2 mm |
| Überstand des Strahlers über das Rohrende | höchstens etwa 3,8 mm bei geschlossener Kappe |

Die engste Stelle ist das Rohr selbst: Der Strahler hat darin nur 0,52 mm Luft im Durchmesser. Bei dickerer Rohrwand passt er womöglich nicht mehr hinein.

## Dateien

| Ordner | Inhalt |
|---|---|
| `druck/` | `Gewindeaufsatz_komplett.3mf` mit beiden Teilen und Druckeinstellungen, dazu jedes Teil einzeln als STL |
| `step/` | Beide Teile und die ganze Baugruppe als STEP, zum Weiterbearbeiten im CAD |
| `cad/` | Parametrische Quelldateien (Partdown, Claude 3D Builds) |
| `bilder/` | Bilder für dieses README |

## Drucken

Pro Rohrende werden eine Hülse und eine Kappe gebraucht. Soll das Rohr an beiden Enden verschraubt werden, alles zweimal drucken.

| Einstellung | Wert |
|---|---|
| Material | PETG |
| Düse | 0,4 mm |
| Schichthöhe | 0,2 mm |
| Wände | 4 |
| Füllung | 40 % |
| Stützen | keine |
| Filament | etwa 17 g für einen Satz |

- **Hülse:** mit dem breiten Bund aufs Druckbett.
- **Kappe:** mit der geschlossenen Oberseite aufs Druckbett.

In der 3MF-Datei liegen beide Teile schon richtig, und die Einstellungen sind enthalten. Sie ist für Bambu Lab A1, P1 und X1 angelegt. Die STL-Dateien enthalten keine Einstellungen, dort die Werte aus der Tabelle selbst eintragen.

## Zusammenbauen

Gebraucht werden 2K-Epoxidkleber, Schleifpapier (Körnung 120), Isopropanol und Einweghandschuhe.

1. **Trocken probieren.** Die Hülse muss mit dem Bund voran bis zum Anschlag aufs Rohr gleiten, die Kappe sich ganz auf- und wieder abschrauben lassen, und der Strahler muss frei durchrutschen.
2. **Vorbereiten.** Das Rohrende gerade abschneiden und innen wie außen entgraten. Außen die letzten 19 mm und die Bohrung der Hülse matt schleifen, dann mit Isopropanol abwischen.
3. **Kleben.** Strahler und Kappe weglegen. Kleber dünn außen aufs Rohr geben, die letzten 3 mm am Ende frei lassen. Hülse unter leichtem Drehen bis zum Anschlag aufschieben.
4. **Säubern.** Kleberreste innen und am Gewinde sofort entfernen. Schon wenig Kleber im Rohr kann den Strahler blockieren.
5. **Aushärten lassen.** Senkrecht hinstellen und die Zeit auf der Kleberpackung abwarten.
6. **Verschließen.** Strahler einschieben und die Kappe handfest aufschrauben, bis sie am Bund anliegt.

Den Strahler immer gerade herausziehen. Bei seitlichem Zug hat er in der Simulation im Rohr geklemmt.

## Technische Daten

![Schnitt durch den geschlossenen Verschluss](bilder/schnitt_geschlossen.png)

| Maß | Hülse | Kappe |
|---|---|---|
| Außendurchmesser | 34 mm am Bund | 34 mm |
| Höhe | 22 mm | 22,2 mm |
| Bohrung für das Rohr | 20,4 mm, 19 mm tief | – |
| Durchgang | 18 mm | geschlossen |
| Dünnste Wand | 1,8 mm | knapp 2 mm |

Das Gewinde hat 28 mm Außendurchmesser, 3 mm Steigung, 45-Grad-Flanken und 0,5 mm Spiel im Durchmesser. Es ist kein Normgewinde.

## Maße anpassen

Die Dateien in `cad/` sind parametrisch. Diese Werte sind am ehesten interessant:

| Parameter | Datei | Standard | Wann ändern |
|---|---|---|---|
| `pipe_d` | `main.asm.txt` | 20 mm | anderes Rohr |
| `glue_gap` | `collar.part.txt` | 0,4 mm | Hülse sitzt zu stramm oder zu lose auf dem Rohr |
| `play` | `cap.part.txt` | 0,5 mm | Gewinde klemmt oder wackelt |

Nach einer Änderung müssen die Dateien in `druck/` und `step/` neu exportiert werden.

## Grenzen

- Die Kappe hat keine Dichtung und ist nicht wasserdicht. Einen nassen Strahler vor dem Einpacken abtrocknen.
- Wie fest die Klebung hält, wurde nicht berechnet. Das Rohr nicht an der Kappe tragen oder aufhängen.
