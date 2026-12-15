---
title: Vault
aliases:
  - NnVault
summary: Public Obsidian vault published automatically via Quartz, CI workflows, rsync, and Angie.
status: finished
started: 2026-04-30
ended: 2026-11-25
date_source: commits
duration: ~1 week
team: solo
stack:
  - Quartz
  - Podman
  - Angie
  - rsync
tools:
  - Neovim
links:
  repo: https://github.com/nnra6864/Vault
  site: https://vault.nnstdios.xyz
metrics:
  commits: 96
related:
  - "[[Angie]]"
  - "[[Homelab]]"
tags:
  - work/project
  - devops/container
  - devops/homelab
  - docs
---
# Vault

## Overview

My public [[Obsidian]] vault ("NnVault") built with [[Quartz]] to share notes and guides online.

## What I built

- Automated publishing pipeline: pushing to the public notes repository triggers a build workflow in the Vault repository (`quartz-Vault`), which `rsync`s the generated static site into a persistent path served by [[Angie]]

## Outcome

Live at [vault.nnstdios.xyz](https://vault.nnstdios.xyz).
