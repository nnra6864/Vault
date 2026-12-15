---
title: BananaBot
summary: Python auto-clicker bot using pynput to collect drops in the Steam game Banana.
status: finished
started: 2024-06-23
ended: 2024-06-23
date_source: commits
duration: ~1 day
team: solo
languages:
  - Python
stack:
  - pynput
links:
  repo: https://github.com/nnra6864/BananaBot
metrics:
  commits: 12
  releases: 1
  code_kb: 2
tags:
  - work/project
  - dev/lang/python
  - dev/tool
  - open-source
---
# BananaBot

## Overview

A [[Python]] automation script for collecting banana drops in the [[Steam]] game [Banana](https://store.steampowered.com/app/2923300/Banana/).

## What I built

- Multi-position clicker using `pynput`: record target screen coordinates by hovering and pressing `X`, start with `Enter`, stop with `Escape`
- 3-minute click interval matching the game's drop timer
- Packaged as a Windows `.exe` release alongside manual Python execution

## Outcome

Published on [[GitHub]] with one release; worked as intended for automating banana collection.
