---
title: Tachytome
aliases:
  - tachytome
summary: Keyboard-driven video cutter built into the mpv player, rendering AV1/H.265/H.264 or lossless cuts in the background while you keep watching.
status: active
started: 2026-08-05
ended:
date_source: commits
duration: ~4 months
team: solo
languages:
  - Lua
  - Shell
  - PowerShell
stack:
  - mpv
  - FFmpeg
tools:
  - Neovim
  - Gemini
ai_assisted: true
links:
  repo: https://github.com/nnra6864/tachytome
  mirror: https://git.nnstdios.com/nnra6864/tachytome
  docs: https://wiki.tachytome.nnstdios.com
  video: https://youtu.be/PoyvYFPhrfI
metrics:
  commits: 561
  releases: 2
  stars: 5
  code_kb: 1235
related:
  - "[[Tomos]]"
  - "[[mpv Config]]"
tags:
  - work/project
  - dev/lang/lua
  - dev/tool
  - media/video
  - linux
  - open-source
---
# Tachytome

## Overview

An [[mpv]] script that turns the video player into a cutting tool. You mark in, mark out and press Enter, and the
clip renders in the background while playback continues. Built to process ~1 TB of personal gameplay clips.
The name combines Greek *tachos* (τάχος, speed) and *tome* (τομή, cut).

## What I built

- In/out marking with frame-accurate cuts and a "go to" syntax (`1m`, `90%`, `[-5`)
- Encoding to AV1, H.265 or H.264 on the CPU or on Nvidia, AMD and Intel GPUs, plus lossless cuts that take about a second
- Chained resolution operations: scaling, cropping, automatic black-bar removal (`auto 720p`)
- Audio track management: keep, drop, mix and rename tracks (e.g. game and mic merged into one)
- Effects (fades, blurs, any [[FFmpeg]] filter) and a render queue that survives crashes
- Optional deletion of the source after cutting, screenshots straight to the clipboard, URL and [[YouTube]] input
- User-defined menus, presets, packs and translations (English, Serbian and Russian included)
- Cross-platform installers (`install.sh` for Linux/macOS, `install.ps1` for Windows) that offer to install missing dependencies
- A documentation wiki (separate repo, tachytome-wiki)

## Technical highlights

- Pure [[Lua]] inside [[mpv]]'s scripting API; [[FFmpeg]] pipelines built and queued from the script
- Hardware encoder selection across three GPU vendors, with a CPU fallback
- Crash-safe persistent render queue

## Outcome

Two releases (1.0.0 and 2.0.0, Nov 2026) and listed in the awesome-mpv list (PR pending). It's my daily tool for clip management.
Replaced my earlier [[Zig]] attempt, [[Tomos]].

## AI use

Most of the code was written by AI and tested by me. The idea, design, logic, structure and most of the docs are mine.
The repo is CC0.

## Notes

Cutting clips was always an exhausting chore: clip something, find it, open an editor, paste the path...
with ~1 TB of clips. Tachytome makes it fun, easy and fast.
