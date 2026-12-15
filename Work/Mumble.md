---
title: Mumble
summary: Minimal rootless Podman setup of the Mumble voice chat server on my homelab, using passt networking for low latency.
status: finished
started:
ended:
date_source: unknown
duration: ~3 days
team: solo
stack:
  - Mumble
  - Podman
  - passt
tools:
  - Podman
  - Neovim
  - Mumble
  - passt
  - Angie
related:
  - "[[Homelab]]"
  - "[[Angie]]"
  - "[[zeux]]"
tags:
  - work/project
  - devops/container
  - devops/homelab
---
# Mumble

## Overview

Part of my self-hosted [[Homelab]] on the server Ergasterion (rootless [[Podman]]). I took the official Mumble compose
file, adjusted it for Podman and made it as minimal and efficient as possible.

## Technical highlights

- Switched to [[passt]] for minimal latency and overhead
- Behind [[Angie]]

## Outcome

Finished and running. Mumble is also one of the protocols my chat client [[zeux]] supports.
