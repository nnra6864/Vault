---
title: SearXNG
summary: Self-hosted SearXNG metasearch engine with Valkey, running in rootless Podman on my homelab behind NetBird.
status: finished
started:
ended:
date_source: unknown
duration: ~1 day
team: solo
stack:
  - SearXNG
  - Valkey
  - Podman
  - Angie
  - NetBird
tools:
  - Podman
  - Neovim
  - SearXNG
  - Valkey
  - Angie
  - NetBird
links: {}
related:
  - "[[Homelab]]"
  - "[[n8n]]"
  - "[[omnisearch]]"
  - "[[NetBird]]"
  - "[[Angie]]"
tags:
  - work/project
  - devops/homelab
  - devops/container
  - linux
---
# SearXNG

## Overview

The metasearch engine on my [[Homelab]] (server "Ergasterion"), running in rootless [[Podman]].

## What I built

- Took the official SearXNG compose file and adjusted it for [[Podman]], kept as minimal and efficient as possible
- Secured it behind [[NetBird]]

## Outcome

Finished in about a day. [[n8n]] is wired up to it.
