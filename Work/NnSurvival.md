---
title: NnSurvival
summary: Vanilla-like Minecraft Fabric 26.3 modpack and self-hosted server managed with packwiz, Podman and a customized Eclipse-Shader fork.
status: finished
started: 2026-10-05
ended: 2026-10-31
date_source: commits
duration: ~3 days
team: solo
languages:
  - Shell
stack:
  - Minecraft Fabric
  - packwiz
  - Podman
  - Eclipse-Shader
tools:
  - Minecraft
  - packwiz
  - Podman
  - Neovim
links:
  repo: https://github.com/nnra6864/NnSurvival
metrics:
  commits: 72
  code_kb: 1
related:
  - "[[Nordic Haven]]"
  - "[[Homelab]]"
  - "[[Open Source Tool Contributions]]"
tags:
  - work/project
  - game/minecraft
  - devops/container
  - devops/homelab
  - open-source
---
# NnSurvival

## Overview

A vanilla-like Minecraft survival modpack built on [[Minecraft]] [[Fabric]] for 26.3 for my friend group, succeeding [[Nordic Haven]].

## What I built

- Assembled and configured over 150 mods and 10 resource packs, including Tectonic and Terralith terrain generation, Macaw's Mods and building-block variations, optimization mods, and ambience/audio/particle mods
- Source-controlled the pack with `packwiz` for zero-input client updates and automatic server updates on restart
- Customized an [Eclipse-Shader fork](https://github.com/nnra6864/Eclipse-Shader) to support the modpack's mods (with an open upstream PR `Merlin1809/Eclipse-Shader#286`)
- Hosted the server in [[Podman]] on `ergasterion` ([[Homelab]])

## Outcome

Finished and hosted for my friend group.
