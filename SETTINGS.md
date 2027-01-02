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

**Since v0.8.0 the settings have English names.** During the update the setup takes over your values and keeps the old file as `LoL3HD-alt.ini`. The former German names still work. If a file contains both, the English name counts.

## The most important settings
The game shows about 31 frames per second, that is how it was programmed. So your graphics card has about **32 milliseconds (ms) per frame**. As long as it stays below that, the game runs at full speed and saving performance gains nothing.

| Setting | What it does | What it costs | Recommended |
|---|---|---|---|
| `[Lighting] Enabled` | New lighting: lamps light up walls and floors, with depth, shine, reflections and shadows. `0` = off | **The most.** On an RX 9070 XT 1.5 to 3 ms per frame in Full HD, 2 to 6.5 ms in 2560×1440 | `1`, on weak cards `0` |
| `[Render] Resolution` | How finely the picture is calculated, in percent of your screen (40 to 200). The picture always stays full screen | 50 means only a quarter of the pixels, 200 four times as many | `100`. If it stutters, try `75` first, then `50` |
| `[Lighting] Quality` | Quality of reflections, `1` to `3` | Little | `2` |
| `[Lighting] Reflections`, `CornerShadows`, `Glow` | Strength of reflections, corner shadows and light glow in percent, `0` = off, at most 200 | Little | `100` |
| `[Lighting] SurfaceDepth`, `Gloss`, `Lanterns` | Strength in percent: depth of surfaces, shine, brightness of outdoor lanterns | Nothing, purely a matter of taste | `100` |
| `[Render] Anisotropic` | Sharpness of floors and walls seen at an angle: 0, 2, 4, 8, 16 | Hardly measurable | `16` |
| `[Render] VSync` | `1` prevents the picture from tearing when you turn | Nothing | `1` |
| `[Render] MSAA` | Anti-aliasing: 0, 2, 4, 8. Only works with `[Lighting] Enabled=0` | Medium | `0` |
| `[Render] Gamma` | Brightness in percent, 50 to 300. `0` = the slider in the game is used | Nothing | `0` |
| `[Render] Widescreen` | `0` = old 4:3 picture with borders | Nothing | `1` |
| `[Render] Windowed` and `WindowSize` | `1` = play in a window, see [Playing in a window](#playing-in-a-window) | Smaller window = faster | `0` (fullscreen) |
| `[Render] FieldOfView` | Field of view in degrees across the whole picture, 60 to 88. Larger = you see more to the sides. `0` = automatic. Widescreen only. More than 88 is not possible because the game draws nothing beyond that | Nothing | `0` |
| `[Render] EdgeSmoothing` | `1` = smooths slanted edges of walls, roofs and characters, also with the new lighting. Text and the bottom bar stay untouched | Small | `1` |
| `[Render] FullFoliage` | `1` = vines, trees and fences are shown completely. `0` = as in the original, where a piece at the edge is sometimes missing | Barely measurable | `1` |
| `[Textures] Replace` | `0` = original textures. F12 does the same in the game | Nothing | `1` |
| `[Textures] MemoryMB` | Graphics memory for textures, 256 to 1536 | Too small: short stutters when looking around | `1024`, on 2 GB cards `512` |
| `[Game] BugFixes` | Fixes quests that can get stuck in the original (for example Sioned and the blue gem). `0` = as in 1999 | Nothing | `1` |
| `[Game] MoveStacks` | `1` = Shift + left click on a slot takes the whole stack. With a stack in your hand, the same click puts down everything that fits. Without Shift it is one at a time, as before. If you are holding something and click a slot with a different item, the two are swapped, even stack for stack. Unpaid goods at a merchant always move one at a time. `0` = off | Nothing | `1` |
| `[Game] MouseSlider` | `1` = The mouse speed slider in the game menu (options, miscellaneous) sets how fast the view turns at the edge of the screen. Middle = speed of the original. `0` = as in 1999, where the slider only affects free mouse look | Nothing | `1` |
| `[Game] QuickSave` | `1` = F5 saves quickly, F9 loads the quicksave. There is only ever one, each F5 overwrites it. Like the autosave it appears in the "load" list. F5 is blocked while you are dead, while loading, and in menus, conversations and cutscenes. F9 also works after death. If you have assigned F5 or F9 in the game yourself, your assignment counts. `0` = off | Nothing | `1` |
| `[Game] Subtitles` and three more | Subtitles for conversations, see [Subtitles](#subtitles) | Nothing | `0` (off) |
| `[Game] UpdateCheck` | Look for an update on GitHub when starting. `0` = never. GitHub sees your IP address, nothing about the game is sent | Start takes a few seconds longer | `1` |
| `[Image] LiftShadows` | Lifts very dark areas, 0.0 to 1.0 | Nothing | `0.2`. Too dark? `0.35` |
| `[Image] Brightness` | Overall brightness, 0.3 to 3.0 | Nothing | `1.0` |
| `[Image] LampFlicker` | Flicker of the lamps in percent: `0` = completely steady, `100` = as in the original (some rooms flash strongly there) | Nothing | `20` |
| `[Image] DetailContrast` | Emphasises fine structures, 0.0 to 1.0 | Hardly measurable | `0.2` |
| `[Image] LodBias` | Sharpness in the distance, -2.0 to 2.0. Lower is sharper but may shimmer | Hardly measurable | `-0.25` |

## Measured
RX 9070 XT, four places (1440p) and three places (Full HD). Graphics card time per frame, the limit would be 32 ms:

| Screen | without new lighting | with new lighting |
|---|---|---|
| 1920×1080 | 0.5 to 1.7 ms | 2.0 to 4.5 ms |
| 2560×1440 | 0.6 to 3.1 ms | 2.8 to 9.6 ms |
| 3840×2160 | not measured | 9.4 ms (two places only) |

The card was not running at full clock speed, it has little to do. Weaker cards take correspondingly longer, we have not measured any yet.

## Subtitles
The original has no subtitles. With the mod you can switch them on. All four lines are in `LoL3HD.ini` under `[Game]`. If they are missing (installed before v0.7.0), simply add them there yourself.

| Line | What it does | Possible values | Default |
|---|---|---|---|
| `Subtitles` | Switches subtitles on | `1` = on, `0` = off | `0` |
| `SubtitleSize` | Text size in percent | `50` to `250` | `100` |
| `SubtitleColor` | Text colour | `0` = every speaker has their own colour (Copper white, Goldy green). Otherwise six digits, see below | `0` |
| `SubtitleBackground` | Dark box behind the text, in percent | `0` = none, `100` = solid black | `0` |

**Colours to copy:** `FFFFFF` white, `FFE000` yellow, `FFA040` orange, `80FF80` light green, `80D0FF` light blue. Any colour written as RRGGBB works, just like on web pages.

Example: large yellow text on a dark box
```ini
[Game]
Subtitles=1
SubtitleSize=140
SubtitleColor=FFE000
SubtitleBackground=60
```
Good to know:
- A line stays on screen for as long as it is spoken. Long lines are shown page by page.
- The text comes from your own copy of the game and is in its language, English or German.
- There are no subtitles in cutscenes, because the game does not tell when each line is spoken there.
- **Missed something?** Right-click the spell book in the bottom bar to read the latest conversations again, even without subtitles. The check mark at the top right closes the window. This feature is from the original game, but it was missing in the English version. The mod adds it there.

## Choosing your own keys and mouse buttons
You do this inside the game, no file needed: `Esc`, then the options menu, then the keyboard settings.

1. Scroll with the arrows on the left or with `Page Up` / `Page Down`, for example to the entries for using a belt pouch slot or casting a spell.
2. Click into the **primary** or **alternate** key column. The game asks for a new key.
3. Press the key you want. Done, the game saves it by itself.

New compared to the original:
- **Combinations** with `Ctrl`, `Shift` and `Alt`, for example `Ctrl+1`. Hold the modifier and press the key.
- **Side buttons of the mouse** (`Mouse4`, `Mouse5`) and the **mouse wheel** (`WheelUp`, `WheelDn`).

Example that keeps everything close to WASD: leave `1` to `5` on the spells and give the five item slots `Ctrl+1` to `Ctrl+5` as alternate keys. The old keys `6` to `0` keep working.

Good to know:
- If a key is already taken, the game tells you what it was used for and moves it.
- `Delete` clears a key. `Ctrl+R` resets all keys to the defaults.
- On the map the mouse wheel always zooms the map, whatever it is bound to.
- Without a combination of your own everything works as in the original: holding `Ctrl` and pressing the key of an item slot swaps the item with your hand.

## Playing in a window
The game normally runs in fullscreen. For a window there are two lines in `LoL3HD.ini` under `[Render]`:

```ini
Windowed=1
WindowSize=1280x720
```

- `Windowed`: `1` = window, `0` = fullscreen.
- `WindowSize`: size of the picture, width x height. Empty = three quarters of the screen. The shape matters: `1024x768` shows the game in 4:3, `1280x720` in 16:9, `1720x720` in 21:9.

Good to know:
- While you play, the mouse stays inside the window. **Alt+Tab** frees it. Go back with Alt+Tab or by clicking the picture; that click does nothing in the game.
- On Windows you can drag the border to resize, move, maximize and minimize the window. The shape of the picture stays the same.
- On Windows the X button opens the main menu, so you can save first.
- On Linux the game keeps running while you use another program. Open the main menu (Esc) first if enemies are near.

## Bug fixes only
You want to keep the look of 1999 and only have the bugs fixed? The setup asks at the beginning. With "bug fixes only" nothing is downloaded and nothing is calculated. You can add the HD graphics at any time: just run the setup again.

## If the graphics driver crashes
On some graphics cards, so far reported on NVIDIA, the driver can crash with the new lighting. From v0.7.0 this part is built more simply. If it still happens, the mod helps itself:

1. At the next start, **reflections** and **corner shadows** stay off. The rest of the new lighting stays on.
2. The mod remembers this in the file `Grafik-Rueckfall.txt` in the install folder. It does not change your `LoL3HD.ini`.
3. **To try again:** delete `Grafik-Rueckfall.txt` and start the game. After a graphics driver update the mod tries again by itself.

If it keeps crashing, set `Enabled=0` under `[Lighting]`. Please send us the crash report then, it helps a lot.

## Three ready-made examples
Change only these lines and leave everything else as it is.

**Best quality** (strong graphics card)
```ini
[Render]
Resolution=150
[Lighting]
Enabled=1
Quality=3
```

**Balanced** (default, right for most people)
```ini
[Render]
Resolution=100
[Lighting]
Enabled=1
Quality=2
```

**Weak graphics card** (or graphics built into the processor)
```ini
[Render]
Resolution=75
[Lighting]
Enabled=0
[Textures]
MemoryMB=512
```
If that is not enough, use `Resolution=50`.

## Questions
- **Too dark or too bright?** Use the slider in the game first (Options, Graphics, Gamma).
- **Why do the other graphics options in the game have no effect?** They date from 1999 and would make the picture worse or keep the game from starting. The mod always picks the best setting.
- **Ultrawide screen (21:9)?** It is detected. You see slightly less at the top and bottom than on 16:9, otherwise empty areas would appear at the edges.
