---
title: NetBird
summary: Self-hosted NetBird VPN deployment for the homelab, built from the official NGINX compose file adapted to Podman and Angie.
status: finished
started:
ended:
date_source: unknown
duration: ~1 week
team: solo
stack:
  - NetBird
  - Podman
  - Angie
tools:
  - Podman
  - Neovim
  - NetBird
  - Angie
related:
  - "[[Homelab]]"
  - "[[Angie]]"
  - "[[Monitoring Stack]]"
  - "[[Open WebUI]]"
tags:
  - work/project
  - devops/homelab
  - devops/network
  - devops/container
---
# NetBird

## Overview

A self-hosted NetBird deployment on my server Ergasterion (rootless [[Podman]], see [[Homelab]]). Other services, such as
[[Monitoring Stack]] and [[Open WebUI]], are kept behind it.

## What I built

- Generated the official NetBird compose file for [[NGINX]]
- Adapted it for [[Podman]] and [[Angie]]
- Trimmed it to be as minimal and efficient as possible

## Outcome

Finished in about a week.
