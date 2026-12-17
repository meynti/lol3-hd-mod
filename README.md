# Lands of Lore III visual remaster

An unofficial fan project to modernize the visuals of Lands of Lore III while keeping the original game in charge of gameplay.

**Development build only. There is no public playable release.**

[December 2026 development update](DEVLOG-2026-12.md) · [Original vs. upscaled screenshots](DEVLOG-2026-12.md#in-game-screenshots)

## Current development build

The original Windows executable runs under Wine and loads our custom `glide2x.dll`. The library translates Glide drawing calls to OpenGL and uses higher-resolution textures where replacements are available. The original executable still handles movement, combat, collision, scripts and inventory. The current build does not use Unreal Engine; those tests were earlier experiments.

- The texture work spans all 18 maps. The December snapshot tracks 1,518 images using Fab materials, 2,320 upscaled originals and 2,472 unchanged images.
- For objects and plants that change appearance, the texture work covers each visual state. The starting area has been revised.
- A keyboard shortcut in the internal test build loads each map entrance. We used it to visit and walk around all 18 maps in-game. That was a visual check across the maps, not a full campaign playthrough.

## What we're working on now

Our first character prototype is a Gladstone guard with a 3D skeleton and higher-resolution textures. The aim is smoother animation while staying faithful to the original design. The prototype is being tested outside the game and has not been integrated into the build. We're also checking remaining visual issues and map transitions.

## About this repository

This repository documents the development work. It contains no game executable, original game files, extracted game assets or marketplace source files. The project is not affiliated with the original developers or publishers.
