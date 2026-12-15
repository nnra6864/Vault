---
title: Katana
summary: Unity game project under NnStdios, started for the Pirate Software Game Jam, which I led and mostly built before dropping it.
status: abandoned
started: 2025-01-16
ended:
date_source: commits
duration: ~2 years
team:
  - nnra6864
  - Apo-lab
  - Trowee
role: project lead and developer
languages:
  - C#
  - ShaderLab
  - HLSL
  - Shell
stack:
  - Unity
  - OpenFracture
tools:
  - Unity
  - Blender
  - Rider
  - Neovim
  - Krita
  - Reaper
links:
  repo: https://github.com/NnStdios/Katana
  mirror: https://git.nnstdios.com/nnstdios/katana
  gitlab: https://gitlab.com/nnstdios/katana
metrics:
  commits: 988
  my_commits: 947
  code_kb: 845
related:
  - "[[NnStdios]]"
  - "[[NnUnityUtils]]"
tags:
  - work/project
  - dev/lang/csharp
  - dev/lang/hlsl
  - dev/gamedev/unity
  - dev/gamedev/shader
  - open-source
---
# Katana

## Overview

A [[Unity]] game project developed under [[NnStdios]] with `Apo-lab` and `Trowee`. It began as an entry for the Pirate Software [[game jam|Game Jam]]; after deciding not to submit, three of the four original members continued developing it.

## What I built

- Core gameplay systems, custom [[shader|shaders]] ([[ShaderLab]]/[[HLSL]]) and tooling across 947 of the 988 commits in the main repository
- Separate `KatanaSourceAssets` repository for source assets (39 commits, 37 by me)
- Patched fork of `OpenFracture` (`nnra6864/OpenFracture`, 13 commits) for mesh slicing/fracturing
- Project lead work covering the [[Unity]] asset pipeline and [[Git]] workflow (LFS, submodules, relative paths)

## Outcome

Abandoned by me. The repository is on [[GitHub]], [[Forgejo]] and [[GitLab]]. I have reopened it a few times since to update [[Unity]]
and contribute to the packages we used. [[eldrejko]] has since taken it over and is vibe coding it with an AI model.

## Notes

Regardless of whether this project is ever finished, it's been the single greatest learning experience for me—from learning just about every aspect of [[Unity]], to truly understanding [[Git]] (LFS, submodules, relative paths), to being the project lead and figuring out the entire asset pipeline.

I carried it for over a year, building nearly all of it with little help, and kept being told "tomorrow" and then
waiting a month. After [[eldrejko]] called me lazy for refusing to adjust a model he asked me to adjust, I dropped it. I am
not sure how I feel about him vibe coding it now, since I let it die.
