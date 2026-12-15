---
title: hltv-tools
summary: AMX Mod X Pawn plugin for CS 1.6 on ReHLDS that routes all player voice chat to HLTV and tracks active player counts for automated demo recording.
status: finished
started: 2026-11-19
ended: 2026-12-01
date_source: commits
duration: ~2 weeks
team: solo
languages:
  - Pawn
stack:
  - AMX Mod X
  - ReHLDS
  - ReAPI
  - ReGameDLL
  - HLTV
  - CS 1.6
links:
  repo: https://github.com/nnra6864/hltv-tools
metrics:
  commits: 4
  code_kb: 2
related:
  - "[[CS 1.6 Podman]]"
  - "[[goldsrc-demo-tools]]"
  - "[[Counter-Strike]]"
tags:
  - work/project
  - dev/lang/pawn
  - game/cs/cs16
  - open-source
---
# hltv-tools

## Overview

An [[AMX Mod X]] plugin (`hltv_tools.sma`) for recording [[GoldSrc]] [[CS 1.6]] servers on [[ReHLDS]] with [[HLTV]].

## What I built

- Voice routing via [[ReAPI]] and [[ReGameDLL]] (`hltv_tools_voice` cvar) so [[HLTV]] hears every player for demo recording without enabling `sv_alltalk` for players
- Player count tracking (`addons/amxmodx/data/hltv_tools_players.txt`, excluding bots and HLTV) updated on connect and every 2 seconds so external scripts can start and stop HLTV recording only while players are online

## Outcome

Used alongside [[CS 1.6 Podman]] (`scripts/hltv.sh`) and [[goldsrc-demo-tools]] to record and process [[CS 1.6]] demos.
