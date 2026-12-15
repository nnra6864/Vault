---
title: Nisualizer
summary: Unity-based audio-reactive desktop wallpaper engine and music visualizer for Linux and Windows.
status: abandoned
started: 2024-10-30
ended: 2025-06-29
date_source: commits
duration: ~9 months
team: solo
languages:
  - C#
  - HLSL
  - ShaderLab
stack:
  - Unity
  - Unity VFX Graph
  - PipeWire
  - PulseAudio
  - WASAPI
  - playerctl
tools:
  - Rider
  - Zed
  - Krita
links:
  repo: https://github.com/nnra6864/Nisualizer
  video: https://www.youtube.com/watch?v=V6RLddVE4zE
metrics:
  commits: 299
  stars: 2
  code_kb: 209
related:
  - "[[SystemAudioMonitor]]"
  - "[[UnityJSONUtils]]"
  - "[[Linux]]"
tags:
  - work/project
  - dev/lang/csharp
  - dev/lang/hlsl
  - dev/gamedev/unity
  - dev/gamedev/shader
  - linux/audio
  - media/audio
  - open-source
---
# Nisualizer

## Overview

A cross-platform desktop music visualizer and wallpaper engine built in [[Unity]], combining audio-reactive visualizers (like [[GLava]] and [[Cava]]) with animated wallpaper engines (like [[Wallpaper Engine]] and [[Lively]]).

## What I built

- System audio capture on [[Linux]] (via [[PipeWire]]/[[PulseAudio]]) and [[Windows]] (via [[WASAPI]])
- Music-reactive particle systems, [[Unity]] VFX Graph scenes (e.g., Snowstorm, Chaotic Cubes), and post-processing volume
- JSON configuration with live reload via file system watchers, multi-file sourcing, per-scene configs, and CLI arguments for multi-display setups
- Modular UI with custom/local backgrounds, custom fonts, clock/date, media info via `playerctl`, and dynamic shell/weather text
- Background-layer window integration via `hyprwinwrap`/`xwinwrap` on Linux and native/[[Lively]] support on Windows

## Technical highlights

- Cross-platform system audio capture and windowing integration across [[Linux]] (X11/Wayland) and [[Windows]]
- Live-reloading JSON configuration driving multiple [[Unity]] scenes and VFX Graph parameters

## Outcome

Archived and abandoned after ~9 months due to [[Unity]] limitations (particularly its windowing system). A companion `NisualizerWiki` repo was created but never populated. The author noted plans to potentially revisit the idea in [[Zig]].

## Notes

I decided to archive/abandon this project due to many [[Unity]] limitations, such as its windowing system, and I might revisit it in the future, likely as a [[Zig]] project. Regardless, it's been a valuable learning experience, teaching me everything from different windowing systems on [[Linux]] and [[Windows]], using system audio via [[PipeWire]]/[[PulseAudio]]/[[WASAPI]], file system watchers, configs, and a great amount of Unity VFX Graph.
