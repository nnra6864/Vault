---
title: Tuwunel
summary: Self-hosted Tuwunel Matrix homeserver on Podman, bridged to Discord, Telegram and WhatsApp for the NnSurvival Minecraft community.
status: active
started:
ended:
date_source: unknown
duration: ~1 day
team: solo
stack:
  - Tuwunel
  - Matrix
  - Podman
  - Angie
  - mautrix-discord
  - mautrix-telegram
  - mautrix-whatsapp
tools:
  - Neovim
related:
  - "[[Homelab]]"
  - "[[NnSurvival]]"
  - "[[Angie]]"
tags:
  - work/project
  - devops/homelab
  - devops/container
  - devops/network
---
# Tuwunel

## Overview

A self-hosted [[Matrix]] homeserver running Tuwunel on my server Ergasterion (rootless [[Podman]], see [[Homelab]]), behind
[[Angie]].

## What I built

- Took the official compose file, adjusted it for Podman and made it as minimal and efficient as possible
- Set up the mautrix-discord, mautrix-telegram and mautrix-whatsapp bridges
- A room for the [[NnSurvival]] [[Minecraft]] server, bridged from [[Matrix]] to [[Discord]], [[Telegram]] and [[WhatsApp]]
- Live git commit notifications in that room via webhooks

## Outcome

Active. Initial setup took about a day. Support for calls is still to be implemented.
