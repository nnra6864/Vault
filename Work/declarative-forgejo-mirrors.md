---
title: declarative-forgejo-mirrors
summary: Python 3.11+ CLI utility for declaratively mirroring repositories, users and organizations from Git platforms into Forgejo.
status: finished
started: 2026-11-02
ended: 2026-11-10
date_source: commits
duration: ~1 hour
team: solo
languages:
  - Python
stack:
  - Forgejo
tools:
  - Claude
  - Neovim
ai_assisted: true
links:
  repo: https://github.com/nnra6864/declarative-forgejo-mirrors
metrics:
  commits: 18
  code_kb: 26
related:
  - "[[Forgejo]]"
tags:
  - work/project
  - dev/lang/python
  - dev/tool
  - devops/git
  - open-source
---
# declarative-forgejo-mirrors

## Overview

A [[Python]] 3.11+ utility script for declaratively mirroring repositories and entire users or organizations from Git platforms ([[GitHub]], [[GitLab]], Forgejo/[[Codeberg]], and generic Git/cgit URLs) into [[Forgejo]].

## What I built

- TOML-based configuration (`~/.config/declarative-forgejo-mirrors/config.toml`) supporting multiple target [[Forgejo]] servers
- Mirroring of individual repos, full user accounts and organizations into matching Forgejo orgs (`owner/repo`) so relative submodule URLs stay compatible across providers
- Per-mirror and global options for sync `interval`, `rescan`, `forks`, `archived`, `actions`, custom `org` / `name`, and wildcard `exclude` patterns
- Token management via Secret Service keyring ([[KeePassXC]], [[GNOME Keyring]], [[KWallet]]) with `chmod 600` file fallback for headless servers, plus optional read-only source API tokens

## Technical highlights

- Preserves source `owner/repo` paths by creating per-owner Forgejo organizations
- Scoped to a non-admin mirror bot user with only organization and repository read/write permissions

## Outcome

Used to maintain mirrors on my self-hosted [[Forgejo]] instance (`git.nnstdios.com`).

## AI use

Built with [[Claude]] for personal use, under my design and direction.

## Notes

I was tired of manually setting up mirrors for hundreds of repos I actively use, so I made a declarative way of doing it that's 100x easier. Having an org per mirrored user/org means URLs match the source (`person/repo` instead of `nnra6864-mirrors/repo`), which avoids naming conflicts and makes relative paths like `../repo` work across git providers.
