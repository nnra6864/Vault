---
title: Hyprland Contributions
aliases:
  - hyprwm
summary: 19 merged pull requests across six hyprwm repositories (Hyprland, its wiki, official plugins and companion apps), from wiki fixes to build tooling and Serbian localization.
status: active
started: 2024-04-10
ended:
date_source: commits
team: upstream open source
role: external contributor
languages:
  - C++
  - Markdown
stack:
  - Hyprland
  - Wayland
  - CMake
links:
  org: https://github.com/hyprwm
metrics:
  prs_merged: 19
  repos: 6
  lines_added: 526
  lines_removed: 221
related:
  - "[[Hyprland Plugin Fixes]]"
  - "[[Hyprland Support]]"
tags:
  - work/contribution
  - open-source
  - linux/hyprland
  - dev/lang/cpp
  - docs
  - i18n
---
# Hyprland Contributions

## Overview

Contributions to [Hyprland](https://hyprland.org), the dynamic tiling [[Wayland]] compositor, and the rest of the
hyprwm ecosystem. They grew out of daily use and community support work ([[Hyprland Support]]).

## Pull requests

### Hyprland

- [Replace generateVersion.sh](https://github.com/hyprwm/Hyprland/pull/12110) (+119/−94, 2025-10): replaced the version generation script used by the build
- [i18n: Add Serbian Translations](https://github.com/hyprwm/Hyprland/pull/12341) (+84, 2025-11)
- [Changed the default value of decoration:blur:ignore_opacity to true](https://github.com/hyprwm/Hyprland/pull/8418) (2024-11): changed a default setting, with the matching wiki update

### hyprland-plugins (official)

- [Window rules V3 Fixes](https://github.com/hyprwm/hyprland-plugins/pull/541) (2025-11)
- [Fixes for 40d8fa8](https://github.com/hyprwm/hyprland-plugins/pull/549) (+83/−55, 2025-11): ported the plugins to a breaking upstream API change

### Companion apps

- hyprpwcenter: [Support for node names](https://github.com/hyprwm/hyprpwcenter/pull/53) (2026-08), [Serbian translations](https://github.com/hyprwm/hyprpwcenter/pull/29) (2025-11)
- hyprlauncher: [Serbian translations](https://github.com/hyprwm/hyprlauncher/pull/78) (2025-11)
- hyprscreenshot: [Serbian translations](https://github.com/hyprwm/hyprscreenshot/pull/6) (2026-12)

### Wiki (9 PRs, 2024-04 to 2026-12)

- [Popups at cursor position](https://github.com/hyprwm/hyprland-wiki/pull/589)
- [FAQ: fix for Discord binds not working](https://github.com/hyprwm/hyprland-wiki/pull/947)
- [Additional Window Rule V3 fixes](https://github.com/hyprwm/hyprland-wiki/pull/1290) (+54/−50)
- [Updated plugin hash checking](https://github.com/hyprwm/hyprland-wiki/pull/1262)
- [Added glaze to Arch manual-install packages](https://github.com/hyprwm/hyprland-wiki/pull/917), [fixed build order](https://github.com/hyprwm/hyprland-wiki/pull/1731)
- [activemon → focusedmon](https://github.com/hyprwm/hyprland-wiki/pull/865), [blur default docs](https://github.com/hyprwm/hyprland-wiki/pull/857), [broken link](https://github.com/hyprwm/hyprland-wiki/pull/851), [typo](https://github.com/hyprwm/hyprland-wiki/pull/858)

## Outcome

Serbian localization across [[Hyprland]] and three companion apps, a build tooling change in core, and kept
the official plugins and docs in step with Window Rules V3 and other breaking API changes.
