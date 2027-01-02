# Einstellungen: LoL3HD.ini
[English](SETTINGS.md)

Du musst hier nichts ändern. Die Mod erkennt deinen Bildschirm selbst und füllt ihn immer ganz aus. Diese Seite ist für alle, die mehr Tempo oder ein anderes Bild möchten.

## So geht es
1. Spiel beenden.
2. Die Datei `LoL3HD.ini` mit einem Texteditor öffnen. Sie liegt hier: 
   - Windows: `%LOCALAPPDATA%\LoL3-HD-Mod` (so in die Adresszeile des Explorers eintippen)
   - Linux: `~/.local/share/LoL3-HD-Mod`
3. Zahl hinter dem `=` ändern, speichern, Spiel starten.

**Du kannst nichts kaputt machen.** Ungültige Werte ersetzt die Mod durch die Vorgabe und schreibt das in `LoL3HD.log`. Fehlt eine Zeile, gilt ebenfalls die Vorgabe. Willst du alles zurücksetzen, lösche die Datei und starte das Setup noch einmal. Deine Änderungen bleiben bei Updates erhalten.

**Seit v0.8.0 heißen die Schalter englisch.** Beim Update übernimmt das Setup deine Werte, die alte Datei bleibt als `LoL3HD-alt.ini` liegen. Die früheren deutschen Namen gelten weiter. Steht beides in der Datei, zählt der englische Name.

## Die wichtigsten Schalter
Das Spiel zeigt rund 31 Bilder pro Sekunde, so ist es programmiert. Deine Grafikkarte hat also etwa **32 Millisekunden (ms) Zeit je Bild**. Solange sie darunter bleibt, läuft das Spiel mit vollem Tempo, und Sparen bringt nichts.

| Schalter | Was er tut | Was er kostet | Empfehlung |
|---|---|---|---|
| `[Lighting] Enabled` | Neues Licht: Lampen beleuchten Wände und Böden, mit Tiefe, Glanz, Spiegelungen und Schatten. `0` = aus | **Am meisten.** Auf einer RX 9070 XT 1,5 bis 3 ms je Bild in Full HD, 2 bis 6,5 ms in 2560×1440 | `1`, auf schwachen Karten `0` |
| `[Render] Resolution` | Wie fein gerechnet wird, in Prozent deines Bildschirms (40 bis 200). Das Bild bleibt immer im Vollbild | 50 heißt nur ein Viertel der Bildpunkte, 200 das Vierfache | `100`. Ruckelt es, zuerst `75`, dann `50` |
| `[Lighting] Quality` | Güte der Spiegelungen, `1` bis `3` | Wenig | `2` |
| `[Lighting] Reflections`, `CornerShadows`, `Glow` | Stärke in Prozent, `0` = aus, höchstens 200 | Wenig | `100` |
| `[Lighting] SurfaceDepth`, `Gloss`, `Lanterns` | Stärke in Prozent: Tiefe der Oberflächen, Glanz, Helligkeit der Laternen im Freien | Nichts, reine Geschmackssache | `100` |
| `[Render] Anisotropic` | Schärfe von schräg gesehenen Böden und Wänden: 0, 2, 4, 8, 16 | Kaum messbar | `16` |
| `[Render] VSync` | `1` verhindert, dass das Bild beim Drehen zerreißt | Nichts | `1` |
| `[Render] MSAA` | Kantenglättung: 0, 2, 4, 8. Wirkt nur bei `[Lighting] Enabled=0` | Mittel | `0` |
| `[Render] Gamma` | Helligkeit in Prozent, 50 bis 300. `0` = der Regler im Spiel gilt | Nichts | `0` |
| `[Render] Widescreen` | `0` = altes 4:3-Bild mit Rändern | Nichts | `1` |
| `[Render] Windowed` und `WindowSize` | `1` = im Fenster spielen, siehe [Im Fenster spielen](#im-fenster-spielen) | Kleineres Fenster = schneller | `0` (Vollbild) |
| `[Render] FieldOfView` | Blickwinkel in Grad über die ganze Bildbreite, 60 bis 88. Größer = du siehst mehr zur Seite. `0` = automatisch. Wirkt nur bei Breitbild. Mehr als 88 geht nicht, weil das Spiel dahinter nichts mehr zeichnet | Nichts | `0` |
| `[Render] EdgeSmoothing` | `1` = schräge Kanten von Mauern, Dächern und Figuren werden geglättet, auch mit neuem Licht. Schrift und Leiste bleiben unverändert | Gering | `1` |
| `[Render] FullFoliage` | `1` = Ranken, Bäume und Zäune werden vollständig gezeigt. `0` = wie im Original, dort fehlt am Rand manchmal ein Stück | Kaum messbar | `1` |
| `[Textures] Replace` | `0` = Originaltexturen. Im Spiel geht das auch mit F12 | Nichts | `1` |
| `[Textures] MemoryMB` | Grafikspeicher für Texturen, 256 bis 1536 | Zu klein: kurzes Stocken beim Umsehen | `1024`, bei 2-GB-Karten `512` |
| `[Game] BugFixes` | Behebt Aufgaben, die im Original hängen bleiben können (zum Beispiel Sioned und der blaue Edelstein). `0` = wie 1999 | Nichts | `1` |
| `[Game] MoveStacks` | `1` = Umschalt + Linksklick auf ein Fach nimmt den ganzen Stapel in die Hand. Mit einem Stapel in der Hand legt derselbe Klick alles ab, was hineinpasst. Ohne Umschalt geht es Stück für Stück wie bisher. Hast du etwas in der Hand und klickst auf ein Fach mit einem anderen Gegenstand, wird getauscht, auch Stapel gegen Stapel. Noch nicht bezahlte Ware beim Händler bleibt immer einzeln. `0` = aus | Nichts | `1` |
| `[Game] MouseSlider` | `1` = Der Regler „Mausbewegungstempo“ im Spielmenü (Optionen, Diverse Steuerungen) bestimmt, wie schnell das Bild am Rand mitschwenkt. Mitte = Tempo des Originals. `0` = wie 1999, dort wirkt der Regler nur auf das freie Umsehen mit der Maus | Nichts | `1` |
| `[Game] QuickSave` | `1` = F5 speichert schnell, F9 lädt den Schnellspeicherstand. Es gibt immer nur einen, jedes F5 überschreibt ihn. Er steht wie der automatische Spielstand in der Liste „Laden“. F5 ist gesperrt, wenn du tot bist, beim Laden, in Menüs, Gesprächen und Zwischenszenen. F9 geht auch nach dem Tod. Hast du F5 oder F9 im Spiel selbst belegt, gilt deine Belegung. `0` = aus | Nichts | `1` |
| `[Game] Subtitles` und drei weitere | Untertitel bei Gesprächen, siehe [Untertitel](#untertitel) | Nichts | `0` (aus) |
| `[Game] UpdateCheck` | Beim Start auf GitHub nach einem Update sehen. `0` = nie. GitHub sieht dabei deine IP-Adresse, Angaben zum Spiel werden nicht gesendet | Start dauert wenige Sekunden länger | `1` |
| `[Image] LiftShadows` | Hebt sehr dunkle Stellen an, 0.0 bis 1.0 | Nichts | `0.2`. Zu dunkel? `0.35` |
| `[Image] Brightness` | Gesamthelligkeit, 0.3 bis 3.0 | Nichts | `1.0` |
| `[Image] LampFlicker` | Flackern der Lampen in Prozent: `0` = ganz ruhig, `100` = wie im Original (dort blinken manche Räume stark) | Nichts | `20` |
| `[Image] DetailContrast` | Betont feine Strukturen, 0.0 bis 1.0 | Kaum messbar | `0.2` |
| `[Image] LodBias` | Schärfe in der Ferne, -2.0 bis 2.0. Kleiner ist schärfer, kann aber flimmern | Kaum messbar | `-0.25` |

## Gemessen
RX 9070 XT, je vier (1440p) und drei (Full HD) Orte. Zeit der Grafikkarte je Bild, 32 ms wären die Grenze:

| Bildschirm | ohne neues Licht | mit neuem Licht |
|---|---|---|
| 1920×1080 | 0,5 bis 1,7 ms | 2,0 bis 4,5 ms |
| 2560×1440 | 0,6 bis 3,1 ms | 2,8 bis 9,6 ms |
| 3840×2160 | nicht gemessen | 9,4 ms (nur zwei Orte) |

Die Karte lief dabei nicht mit vollem Takt, sie langweilt sich. Schwächere Karten brauchen entsprechend länger, dort haben wir noch nicht gemessen.

## Untertitel
Das Original hat keine Untertitel. Mit der Mod kannst du sie einschalten. Alle vier Zeilen stehen in der `LoL3HD.ini` unter `[Game]`. Fehlen sie bei dir (Installation vor v0.7.0), trage sie dort einfach selbst ein.

| Zeile | Was sie tut | Mögliche Werte | Vorgabe |
|---|---|---|---|
| `Subtitles` | Schaltet die Untertitel ein | `1` = an, `0` = aus | `0` |
| `SubtitleSize` | Größe der Schrift in Prozent | `50` bis `250` | `100` |
| `SubtitleColor` | Farbe der Schrift | `0` = jeder Sprecher hat seine Farbe (Copper weiß, Goldy grün). Sonst sechs Stellen, siehe unten | `0` |
| `SubtitleBackground` | Dunkler Kasten hinter der Schrift, in Prozent | `0` = keiner, `100` = ganz schwarz | `0` |

**Farben zum Abschreiben:** `FFFFFF` weiß, `FFE000` gelb, `FFA040` orange, `80FF80` hellgrün, `80D0FF` hellblau. Es gehen alle Farben in der Schreibweise RRGGBB, wie auf Webseiten.

Beispiel: große gelbe Schrift auf dunklem Kasten
```ini
[Game]
Subtitles=1
SubtitleSize=140
SubtitleColor=FFE000
SubtitleBackground=60
```
Gut zu wissen:
- Ein Satz bleibt so lange stehen, wie er gesprochen wird. Lange Sätze werden seitenweise weitergeblättert.
- Der Text kommt aus deinem eigenen Spiel und hat dessen Sprache, Deutsch oder Englisch.
- In Zwischenfilmen gibt es keine Untertitel, weil das Spiel dort nicht verrät, wann welcher Satz kommt.
- **Etwas überhört?** Ein Rechtsklick auf das Zauberbuch in der unteren Leiste öffnet die letzten Gespräche zum Nachlesen, auch ohne Untertitel. Das Häkchen oben rechts schließt das Fenster. Diese Funktion stammt aus dem Original, fehlte aber in der englischen Fassung. Die Mod rüstet sie dort nach.

## Tasten und Maus frei belegen
Das geht direkt im Spiel, ohne Datei: `Esc`, dann **Optionen**, dann **Tastatureinstellungen**.

1. Mit den Pfeilen links oder den Tasten `Bild auf` / `Bild ab` blättern, zum Beispiel bis „Position 1 im Beutel benutzen“ oder „Zauber 1 einsetzen“.
2. In die Spalte **Primärtaste** oder **Alternativtaste** klicken. Unten steht „Neue Taste eingeben“.
3. Die gewünschte Taste drücken. Fertig, das Spiel speichert sie selbst.

Neu gegenüber dem Original:
- **Kombinationen** mit `Strg`, `Umschalt` und `Alt`, zum Beispiel `Strg+1`. Dafür die Zusatztaste halten und die Taste drücken.
- **Seitentasten der Maus** (`Maus 4`, `Maus 5`) und das **Mausrad** (`Rad hoch`, `Rad runter`).

Beispiel, alles nahe WASD: Die Tasten `1` bis `5` bleiben bei den Zaubern, und die fünf Positionen im Beutel bekommen als Alternativtaste `Strg+1` bis `Strg+5`. Die alten Tasten `6` bis `0` gelten weiter.

Gut zu wissen:
- Ist eine Taste schon vergeben, zeigt das Spiel an, wofür, und verschiebt sie.
- `Entf` löscht eine Belegung. `Strg+R` setzt alle Tasten auf die Vorgabe zurück.
- Auf der Karte vergrößert und verkleinert das Mausrad weiterhin die Karte, egal wie es belegt ist.
- Ohne eigene Kombination bleibt alles wie im Original: `Strg` halten und die Taste eines Beutelfachs drücken tauscht den Gegenstand mit der Hand.

## Im Fenster spielen
Normal läuft das Spiel im Vollbild. Für ein Fenster stehen in `LoL3HD.ini` unter `[Render]` zwei Zeilen:

```ini
Windowed=1
WindowSize=1280x720
```

- `Windowed`: `1` = Fenster, `0` = Vollbild.
- `WindowSize`: Größe des Bildes, Breite x Höhe. Leer = drei Viertel des Bildschirms. Die Form zählt mit: `1024x768` zeigt das Spiel in 4:3, `1280x720` in 16:9, `1720x720` in 21:9.

Gut zu wissen:
- Beim Spielen bleibt die Maus im Fenster. **Alt+Tab** gibt sie frei. Zurück geht es mit Alt+Tab oder einem Klick ins Bild; dieser Klick löst im Spiel nichts aus.
- Unter Windows kannst du das Fenster am Rand größer ziehen, verschieben, maximieren und minimieren. Die Form des Bildes bleibt dabei gleich.
- Das X am Fenster öffnet unter Windows das Hauptmenü. So kannst du vorher speichern.
- Unter Linux läuft das Spiel weiter, während du in einem anderen Programm bist. Öffne vorher das Hauptmenü (Esc), wenn gerade Gegner in der Nähe sind.

## Nur Fehlerkorrekturen
Du möchtest das Bild von 1999 behalten und nur die behobenen Fehler haben? Das Setup fragt am Anfang danach. Bei „Nur Fehlerkorrekturen“ wird nichts geladen und nichts berechnet. Die HD-Grafik lässt sich jederzeit nachrüsten: Setup noch einmal starten.

## Wenn der Grafiktreiber abstürzt
Auf manchen Grafikkarten, bisher gemeldet bei NVIDIA, kann der Treiber beim neuen Licht abstürzen. Ab v0.7.0 ist dieser Teil einfacher aufgebaut. Passiert es trotzdem, hilft sich die Mod selbst:

1. Beim nächsten Start bleiben **Spiegelung** und **Eckenschatten** aus. Das übrige neue Licht bleibt an.
2. Die Mod merkt sich das in der Datei `Grafik-Rueckfall.txt` im Installationsordner. Deine `LoL3HD.ini` ändert sie nicht.
3. **Noch einmal versuchen:** Datei `Grafik-Rueckfall.txt` löschen und das Spiel starten. Nach einem neuen Grafiktreiber probiert die Mod es von selbst wieder.

Stürzt es weiter ab, setze unter `[Lighting]` den Wert `Enabled=0`. Schick uns dann bitte den Absturzbericht, das hilft sehr.

## Drei fertige Beispiele
Nur diese Zeilen ändern, alles andere stehen lassen.

**Beste Qualität** (starke Grafikkarte)
```ini
[Render]
Resolution=150
[Lighting]
Enabled=1
Quality=3
```

**Ausgewogen** (Vorgabe, für die meisten richtig)
```ini
[Render]
Resolution=100
[Lighting]
Enabled=1
Quality=2
```

**Schwache Grafikkarte** (oder Grafik im Prozessor)
```ini
[Render]
Resolution=75
[Lighting]
Enabled=0
[Textures]
MemoryMB=512
```
Reicht das nicht, `Resolution=50`.

## Fragen
- **Ist es zu dunkel oder zu hell?** Zuerst den Regler im Spiel benutzen (Optionen, Grafik, Gamma).
- **Warum haben die übrigen Grafikoptionen im Spiel keine Wirkung?** Sie stammen von 1999 und würden das Bild verschlechtern oder den Start verhindern. Die Mod wählt immer die beste Einstellung.
- **Ultrabreiter Bildschirm (21:9)?** Wird erkannt. Oben und unten siehst du etwas weniger als bei 16:9, sonst entstünden am Rand leere Flächen.
