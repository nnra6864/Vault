---
title: Forgejo
summary: Self-hosted Forgejo git server running in rootless Podman on my homelab, from the official compose file trimmed down.
status: finished
started:
ended:
date_source: unknown
duration: ~1 week
team: solo
stack:
  - Forgejo
  - Podman
  - Angie
tools:
  - Podman
  - Neovim
  - Forgejo
  - Angie
links:
  site: https://git.nnstdios.com/
related:
  - "[[Homelab]]"
  - "[[declarative-forgejo-mirrors]]"
  - "[[Angie]]"
tags:
  - work/project
  - devops/homelab
  - devops/container
  - devops/git
  - linux
---
# Forgejo

## Overview

The git server for my [[Homelab]] (server "Ergasterion"), reachable at git.nnstdios.com. It runs in rootless [[Podman]]
behind [[Angie]].

## What I built

- Took the official Forgejo compose file and adjusted it for Podman
- Made it as minimal and efficient as possible

## Outcome

Finished in about a week. See also [[declarative-forgejo-mirrors]].
