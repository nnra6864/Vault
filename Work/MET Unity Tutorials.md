---
title: MET Unity Tutorials
summary: Serbian-language Unity tutorial scripts written for Metropolitan University, covering lerping with easing and URP post processing.
status: finished
started: 2024-02-05
ended: 2024-02-07
date_source: commits
duration: ~2 days
team: solo
languages:
  - C#
  - HLSL
  - ShaderLab
stack:
  - Unity
  - URP
metrics:
  commits: 5
  code_kb: 116
related:
  - "[[Metropolitan University]]"
  - "[[Metropolitan Unity Workshop]]"
tags:
  - work/teaching
  - dev/gamedev/unity
  - university/metropolitan
  - teaching
---
# MET Unity Tutorials

## Overview

Video tutorial scripts in Serbian, made for [[Metropolitan University]]. A private demo project ("LerpingTutorial",
5 commits, 2024-02-05 to 2024-02-07) accompanied the lerp tutorial.

## What I built

- **Lerp**: linear interpolation in [[Unity]], implemented with a coroutine and a clamped lerp position over a set duration, applied to position, rotation and color. It then covers easing (SineIn, CubicOut and similar, formulas from easings.net), implemented with an `AnimationCurve` and `LerpUnclamped`
- **Post Processing**: step-by-step [[URP]] setup: creating a project, installing URP, configuring the URP asset and Graphics/Quality settings, adding a Global Volume with a Bloom override, and testing it with an emissive material
- Planned but not written: how to morph images, and how to add UI blur

## Outcome

Two tutorial scripts written. The videos were recorded but never published, because I left the university before they
were.
