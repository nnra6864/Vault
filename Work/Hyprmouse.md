---
title: Hyprmouse
summary: Hyprland overlay utility for controlling the mouse cursor with the keyboard using Vim-like motions.
status: finished
started: 2024-03-06
ended: 2024-07-21
date_source: commits
duration: ~1 week
team: solo
languages:
  - Python
stack:
  - Hyprland
  - GTK3
  - Cairo
  - GTK Layer Shell
  - PyGObject
  - ydotool
tools:
  - Neovim
  - Krita
links:
  repo: https://github.com/nnra6864/Hyprmouse
metrics:
  commits: 31
  stars: 5
  code_kb: 12
related:
  - "[[Linux]]"
  - "[[Ricerland]]"
tags:
  - work/project
  - dev/lang/python
  - dev/tool
  - linux/hyprland
  - linux/wayland
  - open-source
---
# Hyprmouse

## Overview

A keyboard-driven mouse control overlay for [[Hyprland]]. It renders a configurable coordinate grid over the screen and moves the cursor using [[Vim]]-like motions (`hjkl`), numeric repeat counts, axis jumps, and undo.

## What I built

- GTK3 + [[GTK Layer Shell]] overlay drawn with [[Cairo]], displaying an optional grid, dots, and coordinate labels
- Cursor movement via `ydotool` (`ydotoold`) with `hjkl`/arrow keys, numeric delta/repeat entry, X/Y axis jumps, center reset, and position undo
- Configuration file at `~/.config/hypr/hyprmouse.conf` for colors, font, grid spacing, FPS, and movement behavior

## Technical highlights

- Uses `gtk-layer-shell` on [[Wayland]]/[[Hyprland]] to render a fullscreen transparent overlay above windows
- Separates movement state (direction, delta, position history) from the Cairo redraw loop

## Outcome

Published on GitHub with 5 stars.

## Notes

Check out [Hyprland](https://hyprland.org/), the best window manager.
