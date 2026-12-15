---
title: NnUnityTextureRemapper
summary: Unity editor tool that combines and remaps channels from one or more textures into a new texture, with optional channel inversion.
status: active
started: 2025-04-12
ended:
date_source: commits
duration: ~8 months
team: solo
languages:
  - C#
stack:
  - Unity
links:
  repo: https://github.com/nnra6864/nnunitytextureremapper
metrics:
  commits: 23
  code_kb: 12
related:
  - "[[NnUnityUtils]]"
tags:
  - work/project
  - dev/lang/csharp
  - dev/gamedev/unity
  - dev/gamedev/tool
---
# NnUnityTextureRemapper

## Overview

A [[Unity]] editor window for building a new texture out of channels taken from one or more input textures. It is
made and tested in Unity 6 and installs as a git package. It is in active use.

## What I built

- A `Remap Textures` window, opened from the asset context menu (selected textures are loaded automatically) or from `NnUtils -> Remap Textures`
- Add and remove input textures and per-channel mappings (From channel, To channel)
- An `Invert` option per mapping, e.g. Roughness to Smoothness
- Output saved as a new texture at a chosen path
- README examples for Metallic and Roughness to MetallicSmoothness, and ARM to MAS (the map layout [[Unity]] Terrain expects)

## Technical highlights

- [[Unity]] editor extension in [[C#]]
- Solves a common baking gap: [[Blender]] bakes Metallic and Roughness easily, while Unity expects Metallic in R and Smoothness in A

## Outcome

23 commits between April 2025 and December 2026. No tagged releases.
