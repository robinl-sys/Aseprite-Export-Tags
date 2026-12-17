# Aseprite Export Tags — Export Sprite Tags as PNG Strips & Animations

A free **Aseprite Lua script** that exports every tag in your active sprite as a separate image strip or animation file. It is built for a fast pixel-art workflow with game engines like **Godot**, **GameMaker**, Unity, and other 2D engines — no manual slicing or repeated File → Export commands.

## Features

- Exports **all tags at once**, or one tag of your choice.
- **Strips** mode: packs all frames of each tag into a single horizontal or vertical sprite sheet strip.
- **Animation** mode: exports each tag as its own animated file.
- **File type picker**: choose the output format directly in the dialog — `png`, `gif`, `ase`, `aseprite`, `bmp`, `jpeg`, or `jpg`.
- **Simple naming toggle** for clean, engine-ready filenames like `player-walk.png`.
- Works on **Windows, Linux, and macOS** (handles both `\` and `/` paths).

## Installation

1. Download `Export Tags.lua`.
2. In Aseprite, go to **File → Scripts → Open Scripts Folder**.
3. Copy `Export Tags.lua` into that folder (or any subfolder).
4. Restart Aseprite, or refresh the scripts list.

## Usage

1. Open a sprite that contains at least one **tag** in Aseprite.
2. Run **File → Scripts → Export Tags**.
3. Configure the options in the dialog:
   - **Tags** — export all tags or a single tag.
   - **Export Type** — `Strips` (packed sprite sheet strip) or `Animation` (animated file).
   - **Strip Direction** — `Horizontal` or `Vertical` (visible for Strips only).
   - **File Type** — output format: `png`, `gif`, `ase`, `aseprite`, `bmp`, `jpeg`, or `jpg`.
   - **Simple names (filename-tag.ext)** — enabled by default. Produces `filename-tag.ext`; disable it to use the original suffix format.
   - **Output File picker** — choose the output directory and enter a **base filename** (for example `player`). The extension chosen in the picker is ignored; the **File Type** dropdown decides the actual format.
4. Click **Export**.

> Tip: For Godot or similar engines, keep **Simple names** checked and choose **File Type: png** with **Export Type: Strips**. You will get one ready-to-import `player-walk.png`, `player-idle.png`, etc. per tag.

## Output Naming

### Simple names enabled (default)

| Export Type | Example filename |
| --- | --- |
| Strips | `player-walk.png` |
| Animation (GIF) | `player-walk.gif` |
| Animation (ASE/ASEPRITE) | `player-walk.ase` |

### Simple names disabled (legacy naming)

| Export Type | Example filename |
| --- | --- |
| Strips | `player_walk_strip4.png` |
| Animation (GIF) | `player_walk.gif` |
| Animation (ASE/ASEPRITE) | `player_walk.ase` |

## Supported Export Types

| Export Type | Supported File Types |
| --- | --- |
| Strips | `png`, `bmp`, `jpeg`, `jpg` |
| Animation | `gif`, `ase`, `aseprite` |

The dialog shows a warning and disables the Export button for unsupported combinations (for example, `gif` as a strip, or `png` as an animation).

## Why These Changes Were Made

- **Explicit file type dropdown:** The earlier script guessed the export format from the extension of the path typed in the file picker. That made it hard to switch to PNG and produced Aseprite files when the picker path kept its default extension. Now the file type is an explicit choice, so the output format is always predictable.
- **Simple naming toggle:** The script previously always appended `_strip{frame count}` to strip filenames (for example `player_walk_strip4.png`). For engines such as Godot, that suffix is unwanted noise. The new toggle (on by default) produces `filename-tagname.ext` (for example `player-walk.png`) for direct drop-in use, while the old behavior remains available when unchecked.
- **Format validation follows the selected type:** Warnings for unsupported combinations now react to the selected file type instead of the picker path, preventing failed exports.
- **Cross-platform path handling:** Path splitting now supports both Windows and Unix-style separators, so the script behaves consistently across operating systems.

## Keywords

Aseprite script, Aseprite export tags, Aseprite tag export PNG, Aseprite sprite sheet export, Aseprite animation export GIF, Godot sprite import, GameMaker sprite strips, pixel art export tool, Aseprite Lua script.
