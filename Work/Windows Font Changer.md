---
title: Windows Font Changer
summary: C# desktop utility that replaces the default Windows Segoe UI system font via the registry.
status: finished
started: 2022-12-18
ended: 2022-12-22
date_source: commits
duration: ~1 day
team: solo
languages:
  - C#
stack:
  - Windows Registry
tools:
  - Visual Studio
  - Photoshop
links:
  repo: https://github.com/nnra6864/WindowsFontChanger
metrics:
  commits: 11
  releases: 1
  code_kb: 6
related:
  - "[[Windows 10 Setup]]"
tags:
  - work/project
  - dev/lang/csharp
  - dev/tool
---
# Windows Font Changer

## Overview

A small [[Windows]] desktop app in [[C#]] that changes the default system font (Segoe UI) to any installed font.

## What I built

- Dropdown to select any installed font and apply it across [[Windows]]
- Registry replacement for all Segoe UI font mappings
- Single-button reset back to the default Segoe UI font

## Outcome

Published on [[GitHub]] with one release.

## Notes

I absolutely love customizing the appearance of everything. [[Windows]] doesn't even allow you to change the system font, so I decided to do the job for them.
