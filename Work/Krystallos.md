---
title: Krystallos
aliases:
  - κρύσταλλος
summary: The main dark and light ice-blue theme for Kosm, with per-app overrides across desktop, terminal, and creative tools.
status: active
started: 2026-11-22
ended:
date_source: commits
duration: ~3 weeks
team: solo
ai_assisted: true
languages:
  - Lua
  - Zig
stack:
  - Kosm
metrics:
  commits: 12
  my_commits: 12
  code_kb: 34
related:
  - "[[Kosm]]"
  - "[[Ricerland]]"
  - "[[Ricer]]"
tags:
  - work/project
  - dev/lang/lua
  - dev/lang/zig
  - linux/ricing
  - media/theme
---
# Krystallos

## Overview

Krystallos (*κρύσταλλος*, ice) is the main theme for [[Kosm]], hosted in the `ktisigonos` organization across three repositories: `krystallos`, `krystallos_base`, and `krystallos_zig`. The code was agentically engineered; I designed the palette entirely. It comes from my Kyanos theme for [[Ricer]], which was itself a variation of my Frost theme.

## What I built

- **`krystallos`:** Plain-data `kosm_look.Look` definitions (`look` for dark, `light_look` with hues 0.12 darker in [[OKLCH]] lightness) using a deep blue-black (`#041c26`) and ice-white (`#a3c5cc` / `#d8ecf1`) palette, blue/cyan accents, alpha `0.5` translucency, [[Maple Font Build|Maple Mono NFP]] at size 13, 2 px borders, rounded corners, and shadow/glow/blur parameters
- **`krystallos_base`:** Per-app overrides on top of `kosm_base` for [[Hyprland]] (borders, unfocused dim, frost blur, motion blur, wobbly windows), kitty, Ghostty, Zen, foot, Equibop, AdwSteamGtk, hyprtoolkit, GTK, KDE, qt6ct/qt5ct, [[Counter-Strike]], and [[Blender]]
- **`krystallos_zig`:** A [[Zig]] port of the look and `kosm_base` configuration used as an example for comparing languages (while the [[Lua]] version is the one in active use)

## Outcome

In active use as the main theme for [[Kosm]].
