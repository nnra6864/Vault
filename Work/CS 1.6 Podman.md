---
title: CS 1.6 Podman
aliases:
  - counter-strike-podman
  - CS_1.6_Podman
summary: Rootless Podman container for hosting Counter-Strike 1.6 servers with ReHLDS, ReGameDLL, AMX Mod X, layered env presets and demo recording.
status: active
started: 2026-01-25
ended:
date_source: commits
duration: ~1 week
team: solo
languages:
  - Shell
  - Awk
  - Dockerfile
stack:
  - Podman
  - passt
  - ReHLDS
  - ReGameDLL
  - Metamod-R
  - AMX Mod X
  - ReAPI
tools:
  - Podman
  - Neovim
links:
  repo: https://github.com/nnra6864/counter-strike-podman
metrics:
  commits: 95
  stars: 1
  code_kb: 138
related:
  - "[[goldsrc-demo-tools]]"
  - "[[hltv-tools]]"
  - "[[Homelab]]"
tags:
  - work/project
  - dev/lang/shell
  - devops/container
  - game/cs/cs16
  - open-source
---
# CS 1.6 Podman

## Overview

A [[Podman]] container setup built from scratch for hosting [[Counter-Strike|Counter-Strike 1.6]] servers using `pasta`, [[ReHLDS]], [[ReGameDLL]], [[Metamod-R]], [[AMX Mod X]] and [[ReAPI]], with [[goldsrc-demo-tools]] and plugins pulled in as submodules.

## What I built

- Multi-stage `Dockerfile` building [[ReHLDS]], [[ReGameDLL]], [[Metamod-R]], [[AMX Mod X]], [[ReAPI]], custom plugins and [[goldsrc-demo-tools]]
- Layered configuration via `presets/defaults.env`, `presets/competitive.env` (5v5 with 10 players, HLTV and `.mka` voice recording with T/CT tracks) and gitignored `compose.override.yaml`
- `./server` helper script (`up`, `update`) that tags long-lived cache stages (`localhost/counter-strike-cache:steam` and `:demo-tools`) so `podman image prune` does not trigger re-downloading CS via [[SteamCMD]]

## Technical highlights

- Rootless [[Podman]] networking with `passt` (`pasta`)
- Relative submodule layout compatible with both GitHub and self-hosted mirrors

## Outcome

Active on [[GitHub]] with 95 commits and 1 star; used to host my CS 1.6 servers ([[Counter-Strike Servers]]).
