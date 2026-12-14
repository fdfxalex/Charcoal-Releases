# Charcoal

A node-graph editor for image and FX processing on Windows: flipbooks, optical flow and motion blur, distance fields, channel packing, colour bleed, contrast tools and custom shader nodes.

This repository holds the downloads only. Get the latest build from **[Releases](../../releases)**.

## Running it

1. Download the `.zip` from the latest release.
2. Unzip it anywhere and run `Charcoal.exe`. Keep the `assets` folder next to it.

Nothing is installed: the Visual C++ runtime it needs is included.

## Requirements

- Windows 10 or 11, 64-bit.
- A GPU with OpenGL 4.0. Remote desktop sessions and virtual machines without a real GPU won't work.

## Your files

Settings, window layout, recent files and logs live in `%LOCALAPPDATA%\Charcoal`. Autosave keeps unsaved work in `%LOCALAPPDATA%\Charcoal\Recovery`: if Charcoal closes unexpectedly, it offers that work back the next time it starts.

## Problems

Open an issue here and attach `%LOCALAPPDATA%\Charcoal\Logs\charcoal.log`, along with what you were doing.
