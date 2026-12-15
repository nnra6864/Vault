---
title: Shifter
summary: Python transitioning utility triggered via SIGUSR1, designed for use with Ricer.
status: finished
started: 2024-07-24
ended: 2024-07-24
date_source: commits
duration: 1 day
team: solo
languages:
  - Python
tools:
  - Neovide
links:
  repo: https://github.com/nnra6864/Shifter
  video: https://youtu.be/3OWSWnBabnE
metrics:
  commits: 2
  code_kb: 2
related:
  - "[[Ricer]]"
tags:
  - work/project
  - dev/lang/python
  - dev/tool
  - linux/ricing
  - open-source
---
# Shifter

## Overview

A [[Python]] transitioning utility designed to pair with [[Ricer]].

## What I built

- Background [[Python]] script that waits for a `SIGUSR1` signal (`kill -SIGUSR1 $pid`) to trigger a screen transition
- Shell integration example in [[Fish]]

## Outcome

Published on [[GitHub]] with a showcase video on [[YouTube]].
