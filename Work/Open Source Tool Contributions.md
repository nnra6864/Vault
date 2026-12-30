---
title: Open Source Tool Contributions
summary: Smaller contributions to desktop and editor tools, including 6 merged pull requests (hints, my-internet, obsidian.nvim, Quartz) and a merged gpu-screen-recorder-ui change, plus 4 open PRs.
status: active
started: 2025-02
ended:
date_source: commits
team: upstream open source
role: external contributor
stack:
  - Neovim
  - Zen Browser
  - Obsidian
  - mpv
  - Hyprland
metrics:
  prs_merged: 6
  lines_added: 538
  lines_removed: 49
related:
  - "[[Tachytome]]"
  - "[[Hyprland Contributions]]"
  - "[[zlist Contributions]]"
tags:
  - work/contribution
  - open-source
  - dev/tool
  - dev/editor/neovim
  - linux
---
# Open Source Tool Contributions

## Overview

Smaller contributions to desktop and editor tools I use. Larger efforts have their own entries:
[[Hyprland Contributions]] and [[zlist Contributions]].

## Pull requests

### Merged

- hints: [Set the namespace to allow for layer rules and fixed typos](https://github.com/AlfredoSequeida/hints/pull/29) (+6/−5, 2025-02): the app now has its own layer namespace (`hints`) so Hyprland layer rules can target it
- my-internet ([[Zen Browser|Zen browser]] CSS): [Starship.rs](https://github.com/sameerasw/my-internet/pull/1525) (+119/−1, 2025-07), [assetstore.unity.com support](https://github.com/sameerasw/my-internet/pull/1529) (+278, 2025-07)
- [[Quartz|quartz]] obsidian-flavored-markdown: [add support for jxl format](https://github.com/quartz-community/obsidian-flavored-markdown/pull/1) (2026-05)
- [[obsidian.nvim]]: [JXL/JPEG XL support](https://github.com/obsidian-nvim/obsidian.nvim/pull/1017) (2026-11), [perf(completion): complete \[\[note#heading from the cache](https://github.com/obsidian-nvim/obsidian.nvim/pull/1084) (+128/−39, 2026-12, AI-assisted): heading completion uses cached names and headings instead of reading every note that mentions the name; on a synthetic 3,000-note vault the median dropped from 254 ms to 85 ms, and from 3.9 s to 9 ms for a name many notes mention
- gpu-screen-recorder-ui: a merged change (commit 27f5197 on git.dec05eba.com)

### Open

- tv.yazi: [Jump to directory using Zoxide](https://github.com/cap153/tv.yazi/pull/2) (+39/−15, 2026-09) (open); upstream is inactive and I use my fork daily
- awesome-mpv: [Add Tachytome to Video Editing](https://github.com/stax76/awesome-mpv/pull/52) (2026-09) (open); lists [[Tachytome]]
- [[Eclipse-Shader]]: [Various mod support](https://github.com/Merlin1809/Eclipse-Shader/pull/286) (+127/−30, 2026-10) (open)
- [[snacks.nvim]]: [image: tuios support](https://github.com/folke/snacks.nvim/pull/2985) (2026-11) (open)

## Outcome

Six merged [[GitHub]] PRs plus one merged change on another host, across window-manager tooling, [[Zen Browser|Zen browser]] styling,
and image-format support (JPEG XL) and faster [[Neovim]] completion in the [[Obsidian]] ecosystem. I also started a [[Hyprglass|hyprglass]] contribution, but another
person's PR was merged first.
