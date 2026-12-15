---
title: Angie
summary: Complete Angie web server setup for the self-hosted homelab, with HTTP/2, ACME, compression, NetBird support and reusable config snippets.
status: finished
started:
ended:
date_source: unknown
duration: ~1 week
team: solo
stack:
  - Angie
  - NetBird
  - ACME
tools:
  - Neovim
  - Angie
  - NetBird
related:
  - "[[Homelab]]"
  - "[[NetBird]]"
  - "[[Monitoring Stack]]"
  - "[[Open WebUI]]"
tags:
  - work/project
  - devops/homelab
  - devops/network
  - devops/container
---
# Angie

## Overview

The Angie web server and reverse proxy setup for my self-hosted server Ergasterion, which runs everything in rootless
[[Podman]] ([[Homelab]]). Services such as [[NetBird]], [[Monitoring Stack]] and [[Open WebUI]] are fronted by it.

## What I built

- A complete Angie configuration with HTTP/2 and HTTP/3 (HTTP/3 is temporarily disabled because of slow speeds on my motherboard)
- ACME certificate handling
- Compression
- [[NetBird]] support
- Reusable snippets for HTTP/3, ACME, security and WebSockets

## Outcome

Finished in about a week and in use for the homelab services.
