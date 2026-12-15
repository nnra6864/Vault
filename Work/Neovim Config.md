---
title: Neovim Config
aliases:
  - nvim
summary: Personal Neovim configuration in Lua with multi-language LSP/debugging, Obsidian-compatible vault note-taking, Orthodox Bible lookup, and live theme integration.
status: active
started: 2026-11-05
ended:
date_source: commits
duration: ~1 month
team: solo
languages:
  - Lua
stack:
  - Neovim
tools:
  - Neovim
links:
  repo: https://github.com/nnra6864/nvim
metrics:
  commits: 119
  code_kb: 172
related:
  - "[[Kosm]]"
  - "[[Linux]]"
tags:
  - work/project
  - dev/lang/lua
  - dev/editor/neovim
  - linux
  - open-source
---
# Neovim Config

## Overview

Personal [[Neovim]] configuration written in [[Lua]] (earlier based on `kickstart.nvim`), organized with one file per plugin in `lua/plugins` and centralized keymaps in `lua/config/keymaps.lua`.

## What I built

- Multi-language LSP, Treesitter, formatting, and debugging for C/C++, [[C#]], [[Zig]], [[Dart]]/Flutter, [[Python]], Lua, Bash, fish, Markdown, Typst, and YAML, skipping uninstalled servers
- [[Obsidian]]-compatible vault workflow: links, backlinks, link-updating file renames, timestamped notes, TODO carryover, vault-scoped autosave, last-note session restore, list/checkbox/quote continuation, and pinned heading/task context
- Orthodox Bible integration across five languages with unified verse numbering, hover translations, parallel splits, and cross-references
- Theme integration with [[Kosm]] (live-reloaded colors and an oh-my-posh-style statusline)
- [[Git]] tooling (`lazygit`, commit-to-commit diffs, history, blame, gutter hunks), `yazi` file management, context-aware auto-closing pairs, animated scrolling, and per-buffer indent detection

## Outcome

Actively developed and used daily as both a code editor and [[Obsidian]] vault replacement.
