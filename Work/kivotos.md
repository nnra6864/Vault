---
title: kivotos
aliases:
  - Κιβωτός
summary: Single-file Python backup orchestrator built on restic and ZFS/sanoid, using per-service TOML rules for containerized homelab services.
status: active
started: 2026-11-06
ended:
date_source: commits
duration: ~11 days
team: solo
languages:
  - Python
  - Shell
stack:
  - restic
  - ZFS
  - sanoid
  - systemd
  - TOML
tools:
  - Claude
ai_assisted: true
links:
  repo: https://github.com/nnra6864/kivotos
metrics:
  commits: 8
  code_kb: 38
related:
  - "[[Homelab]]"
tags:
  - work/project
  - dev/lang/python
  - dev/tool
  - devops/backup
  - devops/homelab
  - devops/storage
  - linux
  - open-source
---
# kivotos

## Overview

A backup orchestrator (`kivotos`, Κιβωτός) for containerized service directories, running on my homelab server ([[Homelab]]). Each service keeps its own `kivotos.toml` next to its directory so backup rules travel with the service.

## What I built

- Single-file [[Python]] 3.11+ tool (standard library only) with an `install.sh` installer that configures `/etc/kivotos/config.toml`, repo password, and `systemd` service/timer units
- Two backends: `restic` (default, per-service snapshots, retention and `restic check`) and `zfs` (pre/post hooks and dumps around `sanoid` snapshots)
- Per-service pipeline: streamed dumps without temp files, `before` hook, container stop, directory backup with excludes, guaranteed container restart and `after` hook
- CLI commands for `plan`, `run` (including `--dry-run` and selective services), `units`, and `restic` passthrough

## Technical highlights

- Zero-dependency [[Python]] standard library implementation
- Fault-tolerant runs that continue backing up remaining services on failure and report all errors at the end

## Outcome

Running on my server to back up homelab services.

## AI use

Made with [[Claude]] Opus 5.5 from my design and requirements, mostly for personal use.
