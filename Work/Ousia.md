---
title: Ousia
aliases:
  - Οὐσία
  - Ousia Engine
summary: Modular game engine and framework written in Zig and Slang, developed under NnStdios alongside agon.
status: active
started: 2026-08-19
ended:
date_source: commits
duration: ~3 months
team: solo
languages:
  - Zig
  - Slang
  - Python
  - C++
stack:
  - Zig
  - Slang
  - Box3D
  - Diligent Engine
  - miniaudio
  - Steam Audio
tools:
  - Neovim
ai_assisted: true
links:
  repo: https://github.com/NnStdios/ousia
  mirror: https://git.nnstdios.com/nnra6864/ousia
metrics:
  commits: 71
  my_commits: 71
  code_kb: 2839
related:
  - "[[agon]]"
  - "[[NnStdios]]"
  - "[[zig-box3d]]"
  - "[[zig-sdl3]]"
tags:
  - work/project
  - dev/lang/zig
  - dev/lang/cpp
  - dev/lang/python
  - dev/gamedev/engine
  - open-source
---
# Ousia

## Overview

Ousia (Οὐσία, essence) is a modular game engine and framework written in [[Zig]] 0.17.1 and [[Slang]], developed under [[NnStdios]] alongside [[agon]]. Instead of writing every subsystem from scratch, it is designed around existing components such as Box3D, Diligent Engine, miniaudio and Steam Audio.

## What I built

- Core engine/framework codebase in [[Zig]] with [[Slang]] shaders and [[Python]]/[[C++]] tooling (71 commits)
- Design notes covering modular subsystems (renderer, audio, physics), multiple timelines, Wayland/X11/Windows window layers, and OpenPBR material alignment with [[Blender]]

## Outcome

Actively developed alongside [[agon]].

## AI use

Ousia is fully agentically engineered: AI wrote the code under my direction. My work is the design, direction and
review of the result, as with [[agon]] and [[Kosm]].
