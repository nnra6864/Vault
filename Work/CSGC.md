---
title: CSGC
aliases:
  - Counter Strike Global Customization
summary: Idea for a CS:GO customization tool to change the startup intro, menu background and font, with only a stub repository and notes written.
status: idea
started: 2023-07
ended:
date_source: commits
team: solo
languages:
  - C#
metrics:
  commits: 3
related:
  - "[[Counter-Strike]]"
  - "[[Nordic CSGO Intro]]"
tags:
  - work/idea
  - dev/lang/csharp
  - game/cs/csgo
---
# CSGC

## Overview

Counter Strike Global Customization ([[CS:GO]] Global Customizations): a planned tool to customize CS:GO in one place
(replace the intro easily, change the font, everything you can customize). Only a private repository with three commits
(2023-07-30) and a planning note exist.

Planned features, none implemented:

- Changing the startup intro
- Changing the menu background
- Changing the font
- Saving presets
- Changing text colors

The planned approach was replacing video files in `csgo/panorama`: back up the existing `ancient.webm`, then copy
the chosen video over it. The same mechanism would cover the menu background. The README suggested WebM Converter for
preparing videos.

I dropped it when [[CS2]] came out.
