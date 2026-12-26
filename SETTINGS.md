# Settings: LoL3HD.ini
[Deutsch](EINSTELLUNGEN.md)

You do not have to change anything here. The mod detects your screen and always fills it completely. This page is for everyone who wants more speed or a different look.

## How to do it
1. Quit the game.
2. Open the file `LoL3HD.ini` with a text editor. You find it here: 
   - Windows: `%LOCALAPPDATA%\LoL3-HD-Mod` (type this into the Explorer address bar)
   - Linux: `~/.local/share/LoL3-HD-Mod`
3. Change the number after the `=`, save, start the game.

**You cannot break anything.** The mod replaces invalid values with the default and notes it in `LoL3HD.log`. If a line is missing, the default is used as well. To reset everything, delete the file and run the setup again. Your changes are kept when you update.

## The most important settings
The game shows about 31 frames per second, that is how it was programmed. So your graphics card has about **32 milliseconds (ms) per frame**. As long as it stays below that, the game runs at full speed and saving performance gains nothing.

| Setting | What it does | What it costs | Recommended |
|---|---|---|---|
| `[Licht] An` | New lighting: lamps light up walls and floors, with depth, shine, reflections and shadows. `0` = off | **The most.** On an RX 9070 XT 1.5 to 3 ms per frame in Full HD, 2 to 6.5 ms in 2560×1440 | `1`, on weak cards `0` |
| `[Render] Aufloesung` | How finely the picture is calculated, in percent of your screen (40 to 200). The picture always stays full screen | 50 means only a quarter of the pixels, 200 four times as many | `100`. If it stutters, try `75` first, then `50` |
| `[Licht] Stufe` | Quality of reflections, `1` to `3` | Little | `2` |
| `[Licht] Spiegelung`, `Eckenschatten`, `Lichtschein` | Strength of reflections, corner shadows and light glow in percent, `0` = off, at most 200 | Little | `100` |
| `[Licht] Relief`, `Glanz`, `Laternen` | Strength in percent: depth of surfaces, shine, brightness of outdoor lanterns | Nothing, purely a matter of taste | `100` |
| `[Render] Anisotrop` | Sharpness of floors and walls seen at an angle: 0, 2, 4, 8, 16 | Hardly measurable | `16` |
| `[Render] VSync` | `1` prevents the picture from tearing when you turn | Nothing | `1` |
| `[Render] MSAA` | Anti-aliasing: 0, 2, 4, 8. Only works with `[Licht] An=0` | Medium | `0` |
| `[Render] Gamma` | Brightness in percent, 50 to 300. `0` = the slider in the game is used | Nothing | `0` |
| `[Render] Breitbild` | `0` = old 4:3 picture with borders | Nothing | `1` |
| `[Render] GanzeRanken` | `1` = vines, trees and fences are shown completely. `0` = as in the original, where a piece at the edge is sometimes missing | Barely measurable | `1` |
| `[Texturen] Ersetzen` | `0` = original textures. F12 does the same in the game | Nothing | `1` |
| `[Texturen] SpeicherMB` | Graphics memory for textures, 256 to 1536 | Too small: short stutters when looking around | `1024`, on 2 GB cards `512` |
| `[Spiel] Fehlerkorrekturen` | Fixes quests that can get stuck in the original (for example Sioned and the blue gem). `0` = as in 1999 | Nothing | `1` |
| `[Spiel] UpdateSuche` | Look for an update on GitHub when starting. `0` = never. GitHub sees your IP address, nothing about the game is sent | Start takes a few seconds longer | `1` |
| `[Bild] LichtAnheben` | Lifts very dark areas, 0.0 to 1.0 | Nothing | `0.2`. Too dark? `0.35` |
| `[Bild] Helligkeit` | Overall brightness, 0.3 to 3.0 | Nothing | `1.0` |
| `[Bild] Flackern` | Flicker of the lamps in percent: `0` = completely steady, `100` = as in the original (some rooms flash strongly there) | Nothing | `20` |
| `[Bild] Detailkontrast` | Emphasises fine structures, 0.0 to 1.0 | Hardly measurable | `0.2` |
| `[Bild] LodBias` | Sharpness in the distance, -2.0 to 2.0. Lower is sharper but may shimmer | Hardly measurable | `-0.25` |

## Measured
RX 9070 XT, four places (1440p) and three places (Full HD). Graphics card time per frame, the limit would be 32 ms:

| Screen | without new lighting | with new lighting |
|---|---|---|
| 1920×1080 | 0.5 to 1.7 ms | 2.0 to 4.5 ms |
| 2560×1440 | 0.6 to 3.1 ms | 2.8 to 9.6 ms |
| 3840×2160 | not measured | 9.4 ms (two places only) |

The card was not running at full clock speed, it has little to do. Weaker cards take correspondingly longer, we have not measured any yet.

## Three ready-made examples
Change only these lines and leave everything else as it is.

**Best quality** (strong graphics card)
```ini
[Render]
Aufloesung=150
[Licht]
An=1
Stufe=3
```

**Balanced** (default, right for most people)
```ini
[Render]
Aufloesung=100
[Licht]
An=1
Stufe=2
```

**Weak graphics card** (or graphics built into the processor)
```ini
[Render]
Aufloesung=75
[Licht]
An=0
[Texturen]
SpeicherMB=512
```
If that is not enough, use `Aufloesung=50`.

## Questions
- **Too dark or too bright?** Use the slider in the game first (Options, Graphics, Gamma).
- **Why do the other graphics options in the game have no effect?** They date from 1999 and would make the picture worse or keep the game from starting. The mod always picks the best setting.
- **Ultrawide screen (21:9)?** It is detected. You see slightly less at the top and bottom than on 16:9, otherwise empty areas would appear at the edges.
