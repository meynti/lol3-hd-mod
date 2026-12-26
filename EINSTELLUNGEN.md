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

## Die wichtigsten Schalter
Das Spiel zeigt rund 31 Bilder pro Sekunde, so ist es programmiert. Deine Grafikkarte hat also etwa **32 Millisekunden (ms) Zeit je Bild**. Solange sie darunter bleibt, läuft das Spiel mit vollem Tempo, und Sparen bringt nichts.

| Schalter | Was er tut | Was er kostet | Empfehlung |
|---|---|---|---|
| `[Licht] An` | Neues Licht: Lampen beleuchten Wände und Böden, mit Tiefe, Glanz, Spiegelungen und Schatten. `0` = aus | **Am meisten.** Auf einer RX 9070 XT 1,5 bis 3 ms je Bild in Full HD, 2 bis 6,5 ms in 2560×1440 | `1`, auf schwachen Karten `0` |
| `[Render] Aufloesung` | Wie fein gerechnet wird, in Prozent deines Bildschirms (40 bis 200). Das Bild bleibt immer im Vollbild | 50 heißt nur ein Viertel der Bildpunkte, 200 das Vierfache | `100`. Ruckelt es, zuerst `75`, dann `50` |
| `[Licht] Stufe` | Güte der Spiegelungen, `1` bis `3` | Wenig | `2` |
| `[Licht] Spiegelung`, `Eckenschatten`, `Lichtschein` | Stärke in Prozent, `0` = aus, höchstens 200 | Wenig | `100` |
| `[Licht] Relief`, `Glanz`, `Laternen` | Stärke in Prozent: Tiefe der Oberflächen, Glanz, Helligkeit der Laternen im Freien | Nichts, reine Geschmackssache | `100` |
| `[Render] Anisotrop` | Schärfe von schräg gesehenen Böden und Wänden: 0, 2, 4, 8, 16 | Kaum messbar | `16` |
| `[Render] VSync` | `1` verhindert, dass das Bild beim Drehen zerreißt | Nichts | `1` |
| `[Render] MSAA` | Kantenglättung: 0, 2, 4, 8. Wirkt nur bei `[Licht] An=0` | Mittel | `0` |
| `[Render] Gamma` | Helligkeit in Prozent, 50 bis 300. `0` = der Regler im Spiel gilt | Nichts | `0` |
| `[Render] Breitbild` | `0` = altes 4:3-Bild mit Rändern | Nichts | `1` |
| `[Render] GanzeRanken` | `1` = Ranken, Bäume und Zäune werden vollständig gezeigt. `0` = wie im Original, dort fehlt am Rand manchmal ein Stück | Kaum messbar | `1` |
| `[Texturen] Ersetzen` | `0` = Originaltexturen. Im Spiel geht das auch mit F12 | Nichts | `1` |
| `[Texturen] SpeicherMB` | Grafikspeicher für Texturen, 256 bis 1536 | Zu klein: kurzes Stocken beim Umsehen | `1024`, bei 2-GB-Karten `512` |
| `[Spiel] Fehlerkorrekturen` | Behebt Aufgaben, die im Original hängen bleiben können (zum Beispiel Sioned und der blaue Edelstein). `0` = wie 1999 | Nichts | `1` |
| `[Spiel] UpdateSuche` | Beim Start auf GitHub nach einem Update sehen. `0` = nie. GitHub sieht dabei deine IP-Adresse, Angaben zum Spiel werden nicht gesendet | Start dauert wenige Sekunden länger | `1` |
| `[Bild] LichtAnheben` | Hebt sehr dunkle Stellen an, 0.0 bis 1.0 | Nichts | `0.2`. Zu dunkel? `0.35` |
| `[Bild] Helligkeit` | Gesamthelligkeit, 0.3 bis 3.0 | Nichts | `1.0` |
| `[Bild] Flackern` | Flackern der Lampen in Prozent: `0` = ganz ruhig, `100` = wie im Original (dort blinken manche Räume stark) | Nichts | `20` |
| `[Bild] Detailkontrast` | Betont feine Strukturen, 0.0 bis 1.0 | Kaum messbar | `0.2` |
| `[Bild] LodBias` | Schärfe in der Ferne, -2.0 bis 2.0. Kleiner ist schärfer, kann aber flimmern | Kaum messbar | `-0.25` |

## Gemessen
RX 9070 XT, je vier (1440p) und drei (Full HD) Orte. Zeit der Grafikkarte je Bild, 32 ms wären die Grenze:

| Bildschirm | ohne neues Licht | mit neuem Licht |
|---|---|---|
| 1920×1080 | 0,5 bis 1,7 ms | 2,0 bis 4,5 ms |
| 2560×1440 | 0,6 bis 3,1 ms | 2,8 bis 9,6 ms |
| 3840×2160 | nicht gemessen | 9,4 ms (nur zwei Orte) |

Die Karte lief dabei nicht mit vollem Takt, sie langweilt sich. Schwächere Karten brauchen entsprechend länger, dort haben wir noch nicht gemessen.

## Drei fertige Beispiele
Nur diese Zeilen ändern, alles andere stehen lassen.

**Beste Qualität** (starke Grafikkarte)
```ini
[Render]
Aufloesung=150
[Licht]
An=1
Stufe=3
```

**Ausgewogen** (Vorgabe, für die meisten richtig)
```ini
[Render]
Aufloesung=100
[Licht]
An=1
Stufe=2
```

**Schwache Grafikkarte** (oder Grafik im Prozessor)
```ini
[Render]
Aufloesung=75
[Licht]
An=0
[Texturen]
SpeicherMB=512
```
Reicht das nicht, `Aufloesung=50`.

## Fragen
- **Ist es zu dunkel oder zu hell?** Zuerst den Regler im Spiel benutzen (Optionen, Grafik, Gamma).
- **Warum haben die übrigen Grafikoptionen im Spiel keine Wirkung?** Sie stammen von 1999 und würden das Bild verschlechtern oder den Start verhindern. Die Mod wählt immer die beste Einstellung.
- **Ultrabreiter Bildschirm (21:9)?** Wird erkannt. Oben und unten siehst du etwas weniger als bei 16:9, sonst entstünden am Rand leere Flächen.
