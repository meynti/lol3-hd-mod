# LoL3 HD Mod
[Deutsch](README.de.md) · [Download](https://github.com/meynti/lol3-hd-mod/releases/latest) · [What's new](CHANGELOG.md) · [Settings](SETTINGS.md) · [Bugs fixed](BUGS.md)

**Unofficial, free fan mod for the game *Lands of Lore III*** (Westwood Studios, 1999). It adds new, sharp textures, widescreen and bug fixes on modern PCs. The original game stays the original game: story, combat, puzzles, characters and saves are not changed.

> ## 🔁 F12: switch between old and new graphics
> **Press F12 at any time in the game** to switch between the original and the new textures. Press F12 again to switch back. Nothing is deleted or changed.

> **You need your own, legally obtained copy of the game.** You will find no game, no game files and no images made from them here. The **English and German GOG editions** are supported.

## Legal
- *Lands of Lore* and all related names, trademarks, images, sounds, texts and software belong to Electronic Arts Inc. or their respective owners. We claim no rights to them.
- This project is **unofficial**. The name of the game is only used to say what the mod is for. It is not affiliated with, supported by or endorsed by Electronic Arts, Westwood Studios or GOG.
- It is **non-commercial**: no sales, no ads, no donations.
- The download contains only our own code, our own painted sides for the main menu, freely usable CC0 material and the free components listed below. It contains **no** game files, no program code from the game and no textures from paid libraries.
- The game files on your disk are not modified. The mod works in its own copy. No copy protection is bypassed.
- The mod comes without warranty. To the extent permitted by law, we are not liable for damages. Back up your saves.
- **Rights holders:** if anything about this project is a problem, please open an issue. We will look into it promptly and remove the content in question.

## What's new?
- **Fullscreen and widescreen** instead of 4:3, with adapted interface and mouse input
- **New surfaces** for walls, floors, wood, metal, stone and plants, made from free photo scans. In v0.4.0 almost 300 more, across all worlds of the game
- **Upscaled original images** for everything unique: most paintings, weapons, signs, items
- **Reworked effects** such as smoke, fog, lightning and ice. Some stay original because they looked worse when edited
- **New lighting** (from v0.6.0): lamps, torches and lanterns really light up walls and floors, with depth, shine, reflections and soft shadows. The brightness stays as in the original. Can be switched off
- **Ultrawide screens (21:9)** are filled completely
- **Sharp detail in the distance** and smoother transitions
- **Old bugs fixed**, including several crashes and six quests and shops that could get stuck ([full list](BUGS.md), contains spoilers)
- **New in v0.9.1:** Quicksave: F5 saves, F9 loads, also after death. There is one quicksave, listed in the "load" menu. "Saved" appears briefly on screen ([Settings](SETTINGS.md#the-most-important-settings))
- **New in v0.9.1:** Autosave in the "load" list: you can now pick it like any other save
- **New in v0.9.1:** Screen edge speed: the mouse speed slider in the game menu sets how fast the view turns at the edge of the screen ([Settings](SETTINGS.md#the-most-important-settings))
- **New in v0.8.0:** Main menu in full width: with painted sides that match the menu picture
- **New in v0.8.0:** Smoother edges: on walls, roofs and figures, also with the new lighting ([Settings](SETTINGS.md#the-most-important-settings))
- **New in v0.8.0:** Swap items: click an occupied slot with something in your hand, even stack for stack ([Settings](SETTINGS.md#the-most-important-settings))
- **New in v0.8.0:** Settings in English: your own values are taken over, the old German names still work ([Settings](SETTINGS.md#the-most-important-settings))
- **New in v0.8.0:** Many picture errors fixed: a gap in moving pillars, flickering lava, an edge in the sky, blue boxes next to portals, a black line in widescreen, floating hedges
- **New in v0.8.0:** Interrupted updates: the setup continues where it stopped
- **New in v0.7.0:** optional subtitles for conversations, with your own size, colour and background. They appear in the language of your game, English or German. How to: [Subtitles](SETTINGS.md#subtitles).

  ![Subtitles in the English edition](docs/bilder/subtitles.jpg)
- **New in v0.7.0:** right-click the spell book to read the latest conversations again, now also in the English version and displayed properly in widescreen.
- **New in v0.7.0:** the setup offers "bug fixes only": the look of 1999, no download, no calculating. HD can be added later.
- **New in v0.7.0:** adjustable field of view (`FieldOfView`, 60 to 88 degrees), see [Settings](SETTINGS.md).
- **New in v0.7.0:** Shift + left click moves whole stacks in your inventory.
- **New in v0.7.0:** window mode, if you prefer it to fullscreen. How to: [Playing in a window](SETTINGS.md#playing-in-a-window).
- **New in v0.7.0:** more freedom for your keys, right in the game menu: combinations like `Ctrl+1`, side buttons of the mouse and the mouse wheel. How to: [Keys and mouse](SETTINGS.md#choosing-your-own-keys-and-mouse-buttons).
- **New in v0.7.0:** the new lighting on houses and doors no longer switches on suddenly as you come closer. Also fixed: walls that changed their look while walking, shifted textures, gaps at doors and stained glass that changed colour. More in the [full list](CHANGELOG.md).
- **New in v0.7.0, for NVIDIA:** reflections and corner shadows are built more simply, because one player's driver crashed on them. If it still happens, the mod switches both off by itself at the next start: [If the graphics driver crashes](SETTINGS.md#if-the-graphics-driver-crashes). We have no NVIDIA card ourselves, so feedback is very welcome.
- **New in v0.6.2:** vines, trees and fences are shown completely (in the original a piece was missing depending on where you looked, switch it off with `FullFoliage=0`), waterfalls without green streaks, calmer lamps (`LampFlicker`), and lantern light no longer shines through trees
- **Update notice** (from v0.6.2): when started from the icon, the mod asks GitHub whether there is a new version. GitHub sees your IP address, nothing else is sent. Switch it off with `UpdateCheck=0` in `LoL3HD.ini`
- **Crash report** that you can read first and that is only sent when you click

A great deal of manual work went into this. More than 10,000 textures across 18 areas were matched, rebuilt or upscaled, and checked. Objects with several states, such as intact, damaged and broken, were always handled together so that everything stays recognisable.

## How far we have come
Left the original textures, in the middle our new textures, right with the new lighting. Always the same place, the same view and the same resolution. **Click a picture to compare without and with lighting using a slider.**

**Staircase in Gladstone Keep**
[![Staircase in Gladstone Keep](docs/bilder/licht-treppe-paar.jpg)](https://meynti.github.io/lol3-hd-mod/#licht)

**Mirror hall**
[![Mirror hall](docs/bilder/licht-halle-paar.jpg)](https://meynti.github.io/lol3-hd-mod/#licht)

**Lantern in the castle yard**
[![Lantern in the castle yard](docs/bilder/licht-laterne-paar.jpg)](https://meynti.github.io/lol3-hd-mod/#licht)

**City wall at night**
[![City wall at night](docs/bilder/licht-stadtmauer-paar.jpg)](https://meynti.github.io/lol3-hd-mod/#licht)

**Castle yard with fountain**
[![Castle yard with fountain](docs/bilder/licht-burghof-paar.jpg)](https://meynti.github.io/lol3-hd-mod/#licht)

**Room with chandelier**
[![Room with chandelier](docs/bilder/licht-saal-paar.jpg)](https://meynti.github.io/lol3-hd-mod/#licht)

**Torch in the forest**
[![Torch in the forest](docs/bilder/licht-tannenfackel-paar.jpg)](https://meynti.github.io/lol3-hd-mod/#licht)

**Dungeon wall**
[![Dungeon wall](docs/bilder/licht-kerker-paar.jpg)](https://meynti.github.io/lol3-hd-mod/#licht)

## Before and after
Original textures on the left, the mod on the right, both with our renderer. **Click an image to move the slider yourself.**

[![Dragon gate](docs/bilder/drachentor-geteilt.jpg)](https://meynti.github.io/lol3-hd-mod/)

[![Rock wall in the desert](docs/bilder/wueste-geteilt.jpg)](https://meynti.github.io/lol3-hd-mod/)

[![Dungeon under Gladstone](docs/bilder/kerker-geteilt.jpg)](https://meynti.github.io/lol3-hd-mod/)

[![Fountain and ivy in Gladstone](docs/bilder/brunnen-geteilt.jpg)](https://meynti.github.io/lol3-hd-mod/)

[![City gate](docs/bilder/stadttor-geteilt.jpg)](https://meynti.github.io/lol3-hd-mod/)

[![Trees in the forest](docs/bilder/wald-geteilt.jpg)](https://meynti.github.io/lol3-hd-mod/)

[![Alley with timbered house](docs/bilder/gasse-geteilt.jpg)](https://meynti.github.io/lol3-hd-mod/)

[![Portal world of the Ruloi](docs/bilder/ruloi-geteilt.jpg)](https://meynti.github.io/lol3-hd-mod/)

[![Floor in the manor](docs/bilder/holz-geteilt.jpg)](https://meynti.github.io/lol3-hd-mod/)

## Why do characters and creatures look the way they used to?
That is on purpose. *Lands of Lore III* does not draw them as regular 3D models but from many stacked image layers. From these the game assembles a new picture at every moment, to match the viewing angle and distance.

- **Upscaling them in advance does not work:** there is no fixed set of images to replace once.
- **Upscaling during play** was too slow in our tests and, for example, put a stone texture on fur.
- **Custom 3D skeletons** and more finely drawn layers were tried as well. Some of it worked technically, but the characters lost their charm.

So they stay original. These characters are a big part of what makes the game unique.

## How does it work?
**The renderer.** The game talks to the graphics card through *Glide*, the interface of the old 3dfx cards. We replace only that graphics library (`glide2x.dll`) with one we wrote ourselves. It receives the game's drawing commands and outputs them in high resolution through OpenGL. Movement, combat, rules and scripts are still handled by the original.

**The textures.** When the game loads an image, the renderer computes a fingerprint from it. If there is a new image for it, that one is shown, otherwise the original. Every surface stays where it belongs.

**Widescreen and bug fixes.** Some of the game's limits date back to 640 × 480. The renderer adjusts them at startup, in memory only. The game's program file stays unchanged.

## Installation
**You need:** the English or German GOG edition of *Lands of Lore III* installed on your PC, and about 30 GB of free space.

### Windows
1. From [Releases](https://github.com/meynti/lol3-hd-mod/releases/latest) download only **`LoL3-HD-Mod-Setup-English-….exe`**. (The file without “English” is the same setup in German.) The setup fetches the other files itself.
2. Run the setup. If Windows shows a warning, see [Windows warning](#windows-warning-why-it-appears-and-what-you-can-do). Administrator rights are not required.
3. The setup finds your game, checks graphics card and disk space, and estimates the time. Then you decide whether to start.
4. Choose “HD graphics” or [“Bug fixes only”](SETTINGS.md#bug-fixes-only). For HD graphics: include the new lighting or leave it out, then choose best or fast quality. The setup tells you beforehand how long it takes with and without lighting. Your PC now computes the textures itself.
5. Play using **“Play LoL3 HD Mod”** on the desktop or in the start menu.

### Linux
1. Download **`LoL3-HD-Mod-Setup-Linux-English-….run`**, make it executable and run it.
2. Wine, Gamescope and Zenity are required. Developed and tested on Kubuntu.
3. Continue as on Windows.

| | without new lighting | with new lighting |
|---|---|---|
| Fast quality, RX 9070 XT | about 38 minutes | **42 to 47 minutes** (measured, without the download) |
| Best quality, RX 9070 XT | just under 6 hours (estimate) | just under 6 hours (estimate, the lighting adds only 4 minutes) |
| Fast quality without any graphics card, 12-core processor | about 2 hours | about 2 hours and 5 minutes |
| Free disk space while building | about 29 GB | 30 GB |
| Used afterwards | about 20 GB | 22 GB |

The download of about 0.8 GB comes on top. Slower PCs take longer. The setup first measures your PC and tells you the time with and without lighting before it starts.

Want more speed or a different look? All switches are explained in [Settings](SETTINGS.md), with three ready-made examples.

You can stop at any time and continue later from the same point. Updates only recompute what has actually changed.

**Test status:** With v0.9.1 we checked quicksave and quickload in the German game on Linux, also after death and with a damaged file, plus the “bug fixes only” installation. Textures and tools are the same as in v0.8.0. The last complete run with HD graphics and the new lighting was the update from v0.7.0 to v0.8.0 (German GOG edition, Linux). A new installation of the English edition last ran completely with v0.6.2. For Windows, individual parts of the setup have only been checked under Wine; we have not done a complete run on a real Windows PC ourselves yet. We could not test v0.9.1 on NVIDIA or Intel graphics. “Best quality” has not been run from start to finish yet. Please send feedback as an [issue](https://github.com/meynti/lol3-hd-mod/issues).

### English or German?
The language of the **setup** and the language of the **game** are independent. Both setups accept both GOG editions, and the mod never changes the language, voices or texts of your game. All images that the textures are made from are identical in both editions. To change the language of the menus, run the other setup. Saved games from the German edition cannot be loaded in the English one: that is how the original game works.

### What is installed, and why?
Everything goes into its own folder in your user account: `%LOCALAPPDATA%\LoL3-HD-Mod` on Windows, `~/.local/share/LoL3-HD-Mod` on Linux. Your original is only read.

| What | Why |
|---|---|
| A copy of your game | So that your original stays untouched |
| `glide2x.dll` and `LoL3HD.ini` | Our renderer and its settings: draws the game in high resolution and widescreen |
| Launcher and `Waechter.exe` | Starts the game, checks for updates and writes a readable report after a crash |
| Free photo scans and tree images (CC0) | The basis for the new surfaces |
| Python, ONNX Runtime, NumPy, Pillow, OpenCV | Your PC uses them to compute the textures. The setup downloads them directly from python.org, PyPI and the python-build-standalone project and verifies every file. They stay inside the mod's folder and do not affect an existing Python |
| Two upscaling models (PBRify Remix, CC0) | Turn small original images into large ones |
| New textures | Computed by your PC, and they stay on your PC |
| Shortcuts | Play, updates, crash reports and uninstall |

**Uninstall:** use “Uninstall Mod” in the start menu (Linux: “Uninstall LoL3 HD Mod”). Saves are kept and your original is unchanged.

### Windows warning: why it appears and what you can do
Windows may show a warning or block the setup. **Why?** The setup has no purchased certificate, because that costs money every year and this is a free hobby project. The file is also new and not widely used, and it downloads further files and copies programs. Virus scanners treat such behaviour as suspicious to be on the safe side, even when it is harmless.

**First check that your file is genuine.** Only download from this page. Then open PowerShell in your download folder:
```powershell
Get-FileHash .\LoL3-HD-Mod-Setup-*.exe
```
The value must match the line in `SHA256SUMS` in the same release. **If it does not, do not run the file and delete it.**

- **Blue window “Windows protected your PC” (SmartScreen):** click “More info”, then “Run anyway”.
- **The browser holds back the download:** choose “Keep” for the file in the download list.
- **Defender removed the file:** “Windows Security” → “Virus & threat protection” → “Protection history”, open the entry and choose restore or allow under “Actions”. This then applies to this file only.
- **Please do not turn off your virus protection.** It is not necessary.
- **Not sure?** Then do not install. Open an [issue](https://github.com/meynti/lol3-hd-mod/issues) with the name of the detection instead. False positives can be [reported to Microsoft](https://www.microsoft.com/wdsi/filesubmission) free of charge.

The mod checks its own updates: every new setup carries our own digital signature and only starts if it is valid.

### Why does my PC have to do this?
Upscaled images are derived from the game's original images, and those are not ours. That is why we do not distribute them. Your PC creates them from your own copy of the game, and they stay with you. Please do not share them. After the download everything runs offline and no images are sent anywhere.

## Crash report and privacy
After a crash, a window asks whether you want to send a report. You see the exact text first. **Nothing is sent without your click.**
- **Included:** version, operating system, processor, memory, graphics card, driver, resolution, error, area, play time
- **Not included:** name, computer name, folder paths, saves, screenshots
- Sending opens a pre-filled form on GitHub. You submit the report there yourself, as a **public** issue under your own account. Your GitHub name is visible there.

## Material used
- Photo scans from [Poly Haven](https://polyhaven.com) and [ambientCG](https://ambientcg.com), licensed CC0. The full list is in [QUELLEN.tsv](QUELLEN.tsv).
- Two paintings (Bronzino, Géricault) from free CC0 photographs of the very same pictures, and a NASA photo of the Earth. NASA does not endorse this project.
- Upscaling with the *PBRify Remix* models, licensed CC0
- Computation uses [ONNX Runtime](https://onnxruntime.ai), licensed MIT. The setup downloads it and Python directly from the official sources.
- Knowledge of the game's file formats from [KForestland/Lands-of-lore-3-re](https://github.com/KForestland/Lands-of-lore-3-re), licensed MIT
- All licences in detail: [LIZENZEN.md](LIZENZEN.md)
- These providers are not involved in this project and do not endorse it.

AI tools were used during development, for programming, for upscaling the images and for painting the sides next to the main menu.

## Licence
Our own code is released under the [MIT licence](LICENSE). The texture tools are included in readable form in the setup; the renderer and the setup are currently available as finished programs only. The licence covers only that code, not *Lands of Lore III* and not images your PC creates from the game.

## Thanks
To Westwood Studios, for a game that still keeps us busy after all these years.
