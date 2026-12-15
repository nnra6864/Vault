---
title: Kosm
aliases:
  - kosm
  - Kosm_CS
  - kosm-glm
summary: Zig-based desktop configuration and theming system that configures an entire Linux setup from a single source of truth via an ecosystem of ~43 app and format plugins.
status: active
started: 2026-11-05
ended:
date_source: commits
duration: ~1 month
team: solo
ai_assisted: true
languages:
  - Zig
  - Lua
  - CSS
  - JavaScript
  - Python
  - Shell
stack:
  - Hyprland
  - Wayland
  - Neovim
  - GTK
  - Qt
  - Firefox
  - Zen Browser
links:
  repo: https://github.com/ktisigonos/kosm
  org: https://github.com/ktisigonos
metrics:
  commits: 425
  code_kb: 1896
related:
  - "[[Ricer]]"
  - "[[Ricer CS]]"
  - "[[Ricerland]]"
  - "[[Linux]]"
  - "[[Neovim Config]]"
  - "[[Hyprmouse]]"
  - "[[Ghostty Cursor Shaders]]"
tags:
  - work/project
  - dev/lang/zig
  - dev/lang/lua
  - dev/tool
  - linux/ricing
  - linux/hyprland
  - open-source
---
# Kosm

## Overview

The [[Zig]] successor to [[Ricer]] and [[Ricer CS]], hosted under the `ktisigonos` (κτισίγονος) [[GitHub]] organization. Kosm configures an entire desktop setup from a single source of truth without maintaining duplicate template files. The name comes from the Greek stem *kosm* (κοσμ, meaning order; root of *kosmos* and *kosmetikos*). Planned to replace [[Ricerland]] via a future Ktisis configuration built on Kosm.

## What I built

- Core [[Zig]] library and CLI (`ktisigonos/kosm`), `kosm_look` for shared themes, fonts, and design values, and `kosm_base` for wiring all official apps together
- Format adapters (`kosm_json`, `kosm_toml`, `kosm_yaml`, `kosm_xml`, `kosm_ini`, `kosm_css`, `kosm_lua`, `kosm_glsl`, `kosm_userjs`, `kosm_keyvalues`) supporting in-place value editing, file generation, and managed `kosm:begin`/`kosm:end` blocks
- ~43 plugin repositories (`kosm_<app>`) covering compositors and desktop tools (`kosm_hyprland`, `kosm_hyprpaper`, `kosm_hyprtoolkit`, `kosm_hyprmouse`, `kosm_wlr_which_key`, `kosm_tuios`), terminals (`kosm_kitty`, `kosm_ghostty`, `kosm_foot`), apps (`kosm_nvim`, `kosm_blender`, `kosm_equibop`, `kosm_commet`, `kosm_vicinae`, `kosm_dunst`, `kosm_fastfetch`, `kosm_oh_my_posh`, `kosm_starlight`, `kosm_adwsteamgtk`), browsers (`kosm_firefox`, `kosm_zen`, `kosm_darkreader`), toolkits and assets (`kosm_gtk`, `kosm_qtct`, `kosm_kde`, `kosm_icons`, `kosm_cursor`, `kosm_fontconfig`), and games (`kosm_counter_strike`, `kosm_counter_strike_2`)
- `kosm_firefox` browser extension and native messaging relay (`kosm relay`) for live theme and preference updates in [[Firefox]] and [[Zen Browser]]
- Earlier prototypes: `Kosm_CS` ([[C#]], 2026-04, abandoned after building only the custom config parser) and `kosm-glm` (archived Zig prototype vibe-coded with GLM 5.3 between 2026-08 and 2026-11 to validate the design)

## Technical highlights

- In-place config editing via format-specific adapters that preserve existing comments, layout, and user-owned keys
- `kosm_look` and `kosm_base` abstraction separating theme palette, typography, and design values from individual app configs
- Live reload support across applications (SIGUSR1/SIGUSR2 for kitty and ghostty, `hyprctl reload`, `dunstctl reload`, native messaging for Zen/Firefox, and a [[Blender]] startup script)

## Outcome

Active ecosystem with 425 commits in the core repository and 43 companion plugin and adapter repositories under `ktisigonos`.

## AI use

Kosm and the other `ktisigonos` projects are fully agentically engineered: AI wrote the code under my direction. My
work is the design, direction and review of the result, as with [[agon]] and [[Ousia]].
