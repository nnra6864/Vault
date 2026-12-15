---
title: Hyprland Plugin Fixes
summary: 13 merged pull requests keeping third-party Hyprland plugins compiling across breaking Hyprland API changes (hash checking, commit 40d8fa8, Window Rules V3).
status: active
started: 2025-10
ended:
date_source: commits
team: upstream open source
role: external contributor
languages:
  - C++
stack:
  - Hyprland
  - Wayland
links:
  org: https://github.com/hyprwm
metrics:
  prs_merged: 13
  repos: 9
related:
  - "[[Hyprland Contributions]]"
  - "[[Hyprland Support]]"
tags:
  - work/contribution
  - open-source
  - linux/hyprland
  - dev/lang/cpp
---
# Hyprland Plugin Fixes

## Overview

[[Hyprland]] plugins are built against the compositor's headers, so API changes in Hyprland break them. I sent fixes to
third-party plugin repos so they kept compiling after three changes: the new hash checking (Hyprland PR 12110,
see [[Hyprland Contributions]]), the API change in commit 40d8fa8, and Window Rules V3.

## Pull requests

### Updated hash checking (2025-10)

- [hypr-dynamic-cursors](https://github.com/VirtCode/hypr-dynamic-cursors/pull/103) (+4/−3)
- [hyprgrass](https://github.com/horriblename/hyprgrass/pull/292) (+4/−4)
- [hy3](https://github.com/outfoxxed/hy3/pull/247) (+36/−33)
- [hyprland-virtual-desktops](https://github.com/levnikmyskin/hyprland-virtual-desktops/pull/100) (+4/−2)
- [hyprtasking](https://github.com/r00t3g/hyprtasking/pull/1) (+3/−2)
- [hyprtoplr](https://github.com/SsubezZ/hyprtoplr/pull/1) (+3/−2)
- imgborders on [[Codeberg]] (zacoons/imgborders #8)

### Fixes for 40d8fa8 (2025-11)

- [hy3](https://github.com/outfoxxed/hy3/pull/255) (+57/−54)
- [hyprgrass](https://github.com/horriblename/hyprgrass/pull/303) (+43/−40)
- [hyprmodoro](https://github.com/0xFMD/hyprmodoro/pull/8) (+16/−13)
- [hyprtoplr](https://github.com/SsubezZ/hyprtoplr/pull/2) (+11/−10, merged 2026-01)
- [hyprtasking (raybbian)](https://github.com/raybbian/hyprtasking/pull/84) (open)

### Window Rules V3 (2025-11)

- [hyprland-easymotion](https://github.com/zakk4223/hyprland-easymotion/pull/32)
- imgborders on [[Codeberg]] (zacoons/imgborders #9)

## Outcome

Thirteen merged fixes across nine plugins. One PR (hyprtasking, 40d8fa8) is still open.
