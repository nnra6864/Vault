---
title: sema
aliases:
  - σῆμα
summary: Host-side alerts to a Matrix room for ZFS faults, failing drives, failed services and SSH logins, running on my own server.
status: active
started: 2026-11-04
ended:
date_source: commits
duration: ~2 weeks
team: solo
languages:
  - Python
  - Shell
stack:
  - Matrix
  - ZFS
  - systemd
  - nftables
ai_assisted: true
links:
  repo: https://github.com/nnra6864/sema
metrics:
  commits: 8
  code_kb: 41
related:
  - "[[Homelab]]"
  - "[[phylax]]"
tags:
  - work/project
  - dev/lang/python
  - dev/lang/shell
  - devops/homelab
  - devops/monitoring
  - devops/security
  - devops/storage
  - linux
---
# sema

## Overview

Host-side alerts sent to a [[Matrix]] room, for the things that must never be missed. [[ZFS]] faults, dying drives,
failed services and SSH logins go straight to Matrix, with no containers involved. The name is Greek
*sema* (σῆμα), "signal". It is made for personal use and runs on my server ([[Homelab]]).

## What I built

- `zed` module: [[ZFS]] disk faults, degraded pools, data errors and scrub results
- `smartd` module: failing drives, failed and scheduled SMART self-tests
- `onfailure` module: alert when any system service fails
- `smart` module: SMART metrics written for node_exporter
- `guard` module: SSH logins that must be approved from Matrix, with timeout, trust window and nftables bans for denied IPs
- `scan` module: runs a user's `phylax` on a schedule (see [[phylax]])
- An idempotent `install.sh` and a single config file; removed modules are turned off cleanly

## Technical highlights

- [[Python]] 3.11+, standard library only
- Hooks into existing system pieces (ZED, smartd, systemd drop-ins, nftables) instead of running a daemon in a container
- Urgent alerts can ping `@room`, a user ID or nobody

## Outcome

Running on my server. Eight commits between Nov 4 and Nov 18, 2026. No support is offered, as it is built for personal use.

## AI use

The README states it was made with Claude Opus 5.5. I directed the design and run it on my own server.
