---
title: n8n
summary: Self-hosted n8n workflow automation with task runners, wired to my PostgreSQL and SearXNG and secured behind NetBird, running in rootless Podman.
status: finished
started:
ended:
date_source: unknown
duration: ~1 week
team: solo
stack:
  - n8n
  - n8n-runners
  - PostgreSQL
  - SearXNG
  - Podman
  - Angie
  - NetBird
tools:
  - Podman
  - Neovim
  - n8n
  - PostgreSQL
  - SearXNG
  - Angie
  - NetBird
links: {}
related:
  - "[[Homelab]]"
  - "[[Postgres]]"
  - "[[SearXNG]]"
  - "[[NetBird]]"
  - "[[Angie]]"
  - "[[Nn Job Search]]"
tags:
  - work/project
  - devops/homelab
  - devops/container
  - devops/network
  - linux
---
# n8n

## Overview

The workflow automation service on my [[Homelab]] (server "Ergasterion"), running in rootless [[Podman]].

## What I built

- Took the official n8n compose file and adjusted it for Podman, kept as minimal and efficient as possible
- Added n8n-runners (task runners)
- Wired it to my [[Postgres]] database and to [[SearXNG]]
- Secured it behind [[NetBird]]

## Outcome

Finished in about a week. My [[Nn Job Search]] workflow runs on it.
