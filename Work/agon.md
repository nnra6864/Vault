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
  - gamedev
  - gamedev/engine
  - game/cs
---
# agon

## Overview

My current main project, developed together with my engine [[Ousia]] under [[NnStdios]]. A shooter on the latest Zig
(0.17.1) with very high performance and good visuals, and built to be extremely customizable. The style is
CS 1.6, with movement combining CS 1.6, CS:GO and others, taking the best parts of each.
The name is Greek *agon* (Ἀγών), fierce combat and struggle.

## What I built

- The game itself on top of [[Ousia]], 396 commits since Oct 2026, all mine
- Zig bindings it depends on: [[zig-sdl3]] and [[zig-box3d]]
- Patched forks of vulkan-zig and Steam Audio with fixes agon needed

## Outcome

In active development.

## AI use

agon is fully agentically engineered: AI wrote the code under my direction. My work is the design, direction and
review of the result, as with [[Ousia]] and [[Kosm]].

<!-- TODO: current features (rendering, netcode, movement), screenshots or videos -->
