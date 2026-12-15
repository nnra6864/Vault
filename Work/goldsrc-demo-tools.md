---
title: goldsrc-demo-tools
summary: Zig CLI tools for GoldSrc (CS 1.6) demos that extract synced per-player voice chat into .mka, inspect demo metadata, and repair cut-off demos.
status: finished
started: 2026-11-18
ended: 2026-11-19
date_source: commits
duration: ~2 days
team: solo
languages:
  - Zig
  - Shell
  - C
stack:
  - libopus
  - GoldSrc
metrics:
  commits: 33
  code_kb: 237
related:
  - "[[CS 1.6 Podman]]"
  - "[[hltv-tools]]"
tags:
  - work/project
  - dev/lang/zig
  - dev/tool
  - game/cs/cs16
  - media/audio
  - open-source
---
# goldsrc-demo-tools

## Overview

A set of CLI tools written in [[Zig]] for [[GoldSrc]] demos ([[Counter-Strike|CS 1.6]], Condition Zero, Day of Defeat, TFC, HL Deathmatch), primarily to turn in-game voice chat into a synchronized `.mka` file with one track per player.

## What I built

- **`voice`:** Extracts voice chat from a demo into a `.mka` with one track per player (named after them and tagged with their SteamID, continuing the same track across reconnects), or grouped by team / mixed (`--tracks player|team|mix`), ordered by join or team (`--order join|team`), with `--dump` and `--lenient` modes
- **`info`:** Prints script-friendly `key value` demo metadata (`map`, `duration`, `directory`, `end`, `players`, `unidentified`, and per-player SteamID/name lines)
- **`repair`:** Repairs unclosed demos from a server crash or killed [[HLTV]]/container by dropping only a cut-off last frame so the game can play them

## Technical highlights

- Written in [[Zig]] (0.17.1) with `libopus` (1.6.1) for voice decoding and timing-verified test suite (`zig build test`)
- Handles demos from crashed servers that lack a directory

## Outcome

Integrated into [[CS 1.6 Podman]] (alongside [[hltv-tools]]) to automatically repair crashed demos, prune empty ones, and write `.mka` voice tracks after every map.
