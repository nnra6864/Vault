---
title: zlist Contributions
summary: 9 merged feature pull requests to zlist, a modern ls alternative written in Zig, covering sorting, long view, symlinks, color flag and git output.
status: active
started: 2026-07-02
ended:
date_source: commits
team: upstream open source
role: external contributor
languages:
  - Zig
links:
  repo: https://github.com/here-Leslie-Lau/zlist
metrics:
  prs_merged: 9
  lines_added: 367
  lines_removed: 157
related:
  - "[[lz]]"
tags:
  - work/contribution
  - open-source
  - dev/lang/zig
  - dev/tool
  - linux
---
# zlist Contributions

## Overview

Contributions to [zlist](https://github.com/here-Leslie-Lau/zlist), a modern `ls` alternative written in [[Zig]]. I became
a major contributor with nine feature PRs between July and December 2026. Related: [[lz]].

## Pull requests

### here-Leslie-Lau/zlist

- [Long view flags](https://github.com/here-Leslie-Lau/zlist/pull/68) (+48/−44, 2026-07): CLI flags for the long view
- [Sorting rework](https://github.com/here-Leslie-Lau/zlist/pull/71) (+92/−48, 2026-07): extracted dir-first into a separate `dir-grouping` flag so sort options can be combined
- [Root display](https://github.com/here-Leslie-Lau/zlist/pull/75) (+52/−12, 2026-07): customizable root directory display for the recurse view
- [Header and dynamic col size](https://github.com/here-Leslie-Lau/zlist/pull/77) (+33/−6, 2026-07): optional header for the long view and dynamic column widths
- [Dir symlinks](https://github.com/here-Leslie-Lau/zlist/pull/80) (2026-07): sorting that treats symlinks to directories as directories
- [Color flag](https://github.com/here-Leslie-Lau/zlist/pull/88) (+52/−10, 2026-08): color use flag and support for `CLICOLOR_FORCE=1`
- [More symlink config and more consistent behavior](https://github.com/here-Leslie-Lau/zlist/pull/93) (+56/−16, 2026-08): deeper symlink customization, fixing directory symlinks falling back to the file icon and color
- [Print uid/gid number instead of UNKNOWN](https://github.com/here-Leslie-Lau/zlist/pull/102) (+10/−12, 2026-11)
- [Show git in JSON](https://github.com/here-Leslie-Lau/zlist/pull/106) (2026-12): git status in the JSON output

## Outcome

All nine PRs were merged, most within a few days of opening.
