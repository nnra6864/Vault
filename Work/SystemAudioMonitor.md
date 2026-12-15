---
title: SystemAudioMonitor
summary: C# library that captures the loudness of system audio on Linux (PulseAudio via parec) and Windows (WASAPI code adapted from NAudio).
status: maintained
started: 2025-02-22
ended:
date_source: commits
duration: ~13 months
team: solo
languages:
  - C#
stack:
  - PulseAudio
  - NAudio
  - WASAPI
tools: []
links:
  repo: https://github.com/nnra6864/SystemAudioMonitor
metrics:
  commits: 21
  code_kb: 35
related:
  - "[[Nisualizer]]"
tags:
  - work/project
  - dev/lang/csharp
  - dev/lib
  - media/audio
  - linux/audio
---
# SystemAudioMonitor

## Overview

A [[C#]] project that captures the loudness of whatever the system is playing. It works on [[Linux]] and [[Windows]].

## What I built

- [[Linux]] capture through [[PulseAudio]], reading audio with `parec`
- [[Windows]] capture using code taken from [[NAudio]]'s CoreAudio ([[WASAPI]]) classes

## Technical highlights

- Two platform backends behind one purpose: loudness of the system output
- Windows capture code comes from [NAudio](https://github.com/naudio/NAudio), credited in the README

## Outcome

Not actively maintained, but it should still work. Last commit 2026-03. It is used by [[Nisualizer]].
