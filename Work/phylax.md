---
title: phylax
summary: Python vulnerability sweep tool for Linux servers with LLM triage, running on the author's homelab server.
status: active
started: 2026-11-18
ended:
date_source: commits
duration: ~1 day
team: solo
languages:
  - Python
  - Shell
stack:
  - trivy
  - arch-audit
  - Podman
  - Docker
  - systemd
  - Claude Code
tools:
  - Claude Code
ai_assisted: true
links:
  repo: https://github.com/nnra6864/phylax
metrics:
  commits: 3
  stars: 1
  code_kb: 26
related:
  - "[[sema]]"
  - "[[Homelab]]"
  - "[[Angie]]"
tags:
  - work/project
  - dev/lang/python
  - dev/lang/shell
  - dev/tool
  - dev/ai
  - devops/security
  - devops/homelab
  - linux
  - open-source
---
# phylax

## Overview

A [[Linux]] server vulnerability scanner in [[Python]] 3.11+ (standard library only) with LLM-assisted triage. Named from Greek *phylax* (φύλαξ, guard/watchman). It inspects the host, running containers, and front-facing web servers, then uses an LLM to determine which findings actually apply to the machine and how to address them.

## What I built

- Auto-discovery across [[Arch Linux|Arch]], Debian/Ubuntu, Fedora/RHEL, openSUSE, and [[Alpine]] (`/etc/os-release`)
- Host package CVE checks (`trivy`, `arch-audit`), pending update checks, AUR version comparison, and upstream version checks for web servers ([[Angie]], [[NGINX|nginx]], Caddy, Traefik, Apache, HAProxy) and OpenSSH
- Container image vulnerability scanning (`trivy --scanners vuln` across [[Podman]] and [[Docker]]), listening socket/port/service inspection (`ss`, `systemctl`), and `sshd` login setting extraction
- LLM triage via `claude -p` (restricted to `WebFetch`/`WebSearch`, no file or command access) with optional Markdown context files and provider switching (`claude`, `glm`)
- CLI modes (`--no-llm`, `--dry-run`, `--skip-images`, `-p`), lock serialization for `trivy`'s cache, and weekly alert integration via [[sema]]

## Technical highlights

- Zero external [[Python]] dependencies (Python 3.11+ standard library only)
- Filters out secrets and sensitive data before triage (runs `trivy` with `--scanners vuln` and extracts only boolean `sshd` switches)

## Outcome

Running on the author's [[Homelab]] server, triggered weekly by [[sema]] to report actionable findings to [[Matrix]].

## AI use

Built with Claude (noted as Claude Opus 5.5 in the README) under the author's direction for personal server use.
