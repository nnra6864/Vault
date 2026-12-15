---
title: agon
aliases:
  - Agon
  - Ἀγών
summary: Competitive shooter in Zig built on the author's own engine Ousia, aiming for very high performance, good visuals and deep customizability, with movement blending CS 1.6, CS:GO and others.
status: active
started: 2026-10-23
ended:
date_source: commits
duration: ~2 months
team: solo
languages:
  - Zig
  - Python
  - Lua
  - Shell
stack:
  - Ousia
  - Vulkan
  - SDL3
  - Box3D
  - Steam Audio
tools:
  - Neovim
ai_assisted: true
links:
  repo: https://github.com/NnStdios/agon
metrics:
  commits: 396
  code_kb: 1208
related:
  - "[[Ousia]]"
  - "[[zig-sdl3]]"
  - "[[zig-box3d]]"
  - "[[NnStdios]]"
  - "[[Counter-Strike]]"
tags:
  - work/project
  - dev/lang/zig
  - dev/gamedev
  - dev/gamedev/engine
  - game/cs
---
# agon

## Overview

My current main project, developed together with my engine [[Ousia]] under [[NnStdios]]. A shooter on the latest [[Zig]]
(0.17.1) with very high performance and good visuals, and built to be extremely customizable. The style is
[[Counter-Strike|CS 1.6]], with movement combining CS 1.6, [[CS:GO]] and others, taking the best parts of each.
The name is Greek *agon* (Ἀγών), fierce combat and struggle.

## What I built

- The game itself on top of [[Ousia]], 396 commits since Oct 2026, all mine
- [[Zig]] bindings it depends on: [[zig-sdl3]] and [[zig-box3d]]
- Patched forks of [[vulkan-zig]] and [[Steam Audio]] with fixes agon needed

## Technical highlights

From the project's architecture docs:

- **One codebase, client and headless dedicated server.** Instant startup, small footprint, fully offline except for
  joining remote servers. Singleplayer runs a local in-process server through the same code path.
- **Simulation:** fixed ticks (128 Hz default, set per server), rendering at any frame rate with interpolation, and mouse
  look sampled per frame. Simulation state is plain pointer-free data, so it can be sent, diffed and stored.
- **Movement:** CS-style axis-aligned box player (edgebugs work). Ground friction and acceleration, air acceleration,
  surfing on steep slopes, smooth crouching, auto bunnyhop and input buffering, all driven by one `MovementParams`
  struct with defaults tuned to feel like [[Counter-Strike|CS 1.6]]. Players can ride doors, elevators and platforms with prediction.
  A guide converts CS 1.6 maps and movement configs, with matching hull and step sizes.
- **Netcode, own UDP protocol in [[Zig]]:**
  - server-authoritative, whole ticks with no subtick (as in 1.6)
  - client prediction with reconciliation
  - delta-compressed, bit-packed, quantized snapshots, with redundant input commands so a lost packet costs nothing
  - adaptive interpolation, lag compensation with hitbox history, per-client interest management with line of sight
  - encrypted connections with connect tokens
- **Physics:** [[Box3D]] for grenades, props, corpses and world queries. Hitscan weapons are ray casts.
- **Modules:** all content (weapons, grenades, game modes, HUD, AI) is modules. Each has a versioned manifest,
  dependencies, sandboxed [[Lua]] 5.5 scripts and a SHA-256 content hash that the server checks on clients. First-party
  modules use the same API as community ones.
- **Maps** are authored in [[Blender]] with no add-ons and exported as GLB.
- **Visual goal:** no motion smearing (no TAA by default). Every effect is built properly, with cheaper approximations
  offered as options rather than replacements.

## Outcome

In active development.

## AI use

agon is fully agentically engineered: AI wrote the code under my direction. My work is the design, direction and
review of the result, as with [[Ousia]] and [[Kosm]].

