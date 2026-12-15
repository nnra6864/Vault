---
title: declarative-ddns
summary: Single-file Python CLI for declaratively managing Spaceship DNS records from a TOML config with automatic public-IP updates.
status: finished
started: 2026-10-02
ended: 2026-10-02
date_source: commits
duration: ~1 hour
team: solo
languages:
  - Python
stack:
  - Spaceship DNS
  - systemd
  - TOML
tools:
  - Claude
  - Neovim
ai_assisted: true
links:
  repo: https://github.com/nnra6864/declarative-ddns
  mirror: https://git.nnstdios.com/nnra6864/declarative-ddns
metrics:
  commits: 10
  code_kb: 28
related:
  - "[[Homelab]]"
tags:
  - work/project
  - dev/lang/python
  - dev/tool
  - devops/network
  - linux
  - open-source
---
# declarative-ddns

## Overview

A single-file [[Python]] 3.11+ tool with no external dependencies that syncs [Spaceship.com](https://www.spaceship.com) DNS records from a single TOML configuration file, updating any `address = "auto"` record to follow the current public IP.

## What I built

- Declarative `(type, name)` record reconciliation via `sync` (dry-run by default, `--apply` to apply changes), plus `export` and `list` commands
- Automatic setup of `~/.config/declarative-ddns/config.toml`, `secrets.env` (`chmod 600`), and user `systemd` service/timer units (`enable` / `disable`)
- Self-repairing symlink and systemd unit paths if the repository is moved

## Technical highlights

- Zero-dependency [[Python]] 3.11+ single-file script
- Only touches `(type, name)` pairs declared in the config, leaving unmentioned pairs and [[Spaceship]]'s non-custom records untouched

## Outcome

Finished and used to keep dynamic ISP IP records up to date automatically.

## AI use

Built with two prompts to [[Claude]] Sonnet 5.5 Medium from my idea and specification, for personal use.

## Notes

My ISP started changing my dynamic IP every 2–3 days, so I got fed up with it and prompted [[Claude]] to code my idea. It went great, and I no longer have to worry about updating Spaceship DNS records.
