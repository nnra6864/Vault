---
title: Ricer
summary: Python templating tool for managing dotfiles and desktop themes from a single TOML configuration.
status: finished
started: 2024-07-03
ended: 2025-04-07
date_source: commits
duration: ~3 days
team: solo
languages:
  - Python
stack:
  - TOML
tools:
  - Neovide
  - Krita
links:
  repo: https://github.com/nnra6864/Ricer
metrics:
  commits: 35
  stars: 1
  code_kb: 21
related:
  - "[[Ricer CS]]"
  - "[[Kosm]]"
  - "[[Ricerland]]"
tags:
  - work/project
  - dev/lang/python
  - dev/tool
  - linux/ricing
  - open-source
---
# Ricer

## Overview

A [[Python]] templating utility that lets you define values, colors and target paths in a single TOML configuration, then substitutes variables across config templates and copies them into place. Built so colors and settings could be shared across applications that do not support sourcing external files.

## What I built

- Single-file TOML configuration per rice (`~/.config/Ricer/Config.toml` by default), supporting multiple rice configs
- Template variable substitution for general values (`int`, `bool`, `string`) and colors (`hex`, `rgb`, `rgb01`, etc.) with modifiers and per-file color formats
- Optional backup creation (`config_name.backup`) before overwriting existing config files
- [[Neovim]] theme hot-reloading and example template generation
- A short-lived [[Unity]] rewrite (`UnityRicer`, private repo, 9 commits in April 2025)

## Outcome

Later succeeded by [[Ricer CS]] and then [[Kosm]].

## Notes

I was disappointed to learn there wasn't a way to source files in all my configs, so I went with templates instead. As usual, I overengineered it with multiple configurations, tons of settings, and complex color parsing—there went 3 days of my life, though I learned a lot about [[Python]].
