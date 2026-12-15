---
title: Hyprland Unity Fix
aliases:
  - HyprlandUnityFix
summary: Collection of Hyprland window rules and helper scripts to fix Unity Editor popup, focus and reload issues on Wayland.
status: active
started: 2025-01-15
ended:
date_source: commits
duration: ~2 years
team:
  - nnra6864
  - Spebby
role: author
languages:
  - Lua
  - Nix
  - Shell
stack:
  - Hyprland
  - Wayland
  - Unity
tools:
  - Neovim
links:
  repo: https://github.com/nnra6864/HyprlandUnityFix
metrics:
  commits: 56
  my_commits: 53
  stars: 10
  code_kb: 8
related:
  - "[[Linux]]"
  - "[[Hyprland Contributions]]"
  - "[[Hyprland Support]]"
tags:
  - work/project
  - linux/hyprland
  - linux/wayland
  - dev/gamedev/unity
  - dev/lang/lua
  - dev/lang/shell
  - open-source
---
# Hyprland Unity Fix

## Overview

A collection of [[Hyprland]] window rules, [[Nix]] integration and shell scripts that work around [[Unity]] Editor issues on [[Wayland]] (such as popups instantly closing, tooltips stealing focus and UI stalls).

## What I built

- [[Hyprland]] window rules in both [[Lua]] and Hyprlang (`UnityFix.conf`) so [[Unity]] windows keep input focus, tooltips do not steal focus, and pickers open near the cursor
- `ReloadUnity.sh`: opens a small floating `wev` window and rapidly toggles focus with Unity to trigger a reload
- `ListNewWindows.sh`: uses `hyprctl` to inspect newly opened windows that close immediately
- [[NixOS]] / Home Manager flake module (contributed by Spebby)

## Outcome

10 stars on [[GitHub]]. I stopped using [[Unity]] due to its SaaS business model, so the README notes that users should test whether the fixes are still needed on newer Unity versions.

## Notes

Collection of fixes and workarounds needed due to [[Unity]] devs being highly competent.
