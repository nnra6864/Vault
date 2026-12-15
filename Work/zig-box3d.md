---
title: zig-box3d
summary: Idiomatic Zig bindings for Erin Catto's Box3D 3D physics engine, compiled from source via build.zig.
status: finished
started: 2026-10-27
ended: 2026-10-27
date_source: commits
duration: ~30 minutes
team: solo
languages:
  - Zig
  - Python
stack:
  - Box3D
tools:
  - Neovim
  - Claude Code
ai_assisted: true
links:
  repo: https://github.com/nnra6864/zig-box3d
  mirror: https://git.nnstdios.com/nnra6864/zig-box3d
metrics:
  commits: 4
  code_kb: 502
related:
  - "[[zig-sdl3]]"
tags:
  - work/project
  - dev/lang/zig
  - dev/lang/python
  - dev/lib
  - dev/gamedev/physics
  - open-source
---
# zig-box3d

## Overview

[[Zig]] bindings for [Box3D](https://github.com/erincatto/box3d) targeting commit `f36d061` (0.1.0 plus later changes) and Zig 0.17.0, structured in the same style as [[zig-sdl3]].

## What I built

- Full public API coverage grouped by topic under `src/box3d/` and re-exported flat from `src/box3d.zig`
- Handle types with methods (such as `world.step(...)`, `body.createSphereShape(...)`) and per-joint handles (`RevoluteJoint`, `WheelJoint`)
- [[Zig]]-friendly signatures using slices instead of pointer+count pairs, direct return values, and `[:0]const u8` names
- Inline math from `math_functions.h` ported to Zig free functions and methods, plus slice accessors for hull, mesh, and height field data
- Zig build integration compiling [[Box3D]] from source without [[CMake]], with options for `double_precision`, `disable_simd`, `validate`, `system_box3d`, and `linkage`

## AI use

Prompted [[Claude Code]] to generate the bindings following the structure and conventions I established in [[zig-sdl3]].
