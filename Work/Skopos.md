---
title: Skopos
aliases:
  - Σκοπός
summary: Keyboard-driven Wayland pointer control tool written in Zig.
status: archived
started: 2026-06-17
ended: 2026-06-29
date_source: commits
duration: ~1 week
team: solo
languages:
  - Zig
stack:
  - Wayland
  - zig-wayland
  - libwayland-client
  - libxkbcommon
  - fontconfig
  - stb_truetype
tools:
  - Neovim
links:
  repo: https://github.com/nnra6864/Skopos
metrics:
  commits: 30
  code_kb: 23
tags:
  - work/project
  - dev/lang/zig
  - dev/tool
  - linux/wayland
---
# Skopos

## Overview

A keyboard-driven [[Wayland]] pointer control utility written in [[Zig]]. The name comes from Greek *skopos* (Σκοπός), the mark or target upon which you fix your eyes.

## Technical highlights

- Direct [[Wayland]] integration via `zig-wayland` and `libwayland-client` using `wlr-virtual-pointer`, `wlr-layer-shell`, `xdg-output`, and `wl_shm`
- Keyboard input handling with `libxkbcommon`
- System font discovery via `fontconfig` and glyph rasterization into a bitmap atlas with `stb_truetype`

## Outcome

Archived after ~1 week of development. Taught me a great deal about Zig ([[Zig Notes]]) and [[Wayland]] protocols, and I will likely pick it up again at some point.
