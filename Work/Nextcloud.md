---
title: Nextcloud
summary: Custom rootless Podman compose setup of Nextcloud on my homelab, using Valkey instead of Redis and Angie instead of NGINX.
status: finished
started:
ended:
date_source: unknown
duration: ~1 week
team: solo
stack:
  - Nextcloud
  - Podman
  - PostgreSQL
  - Valkey
  - Collabora
tools:
  - Podman
  - Neovim
  - Nextcloud
  - Nextcloud-Cron
  - PostgreSQL
  - Valkey
  - Collabora
  - Angie
related:
  - "[[Homelab]]"
  - "[[Postgres]]"
  - "[[Angie]]"
tags:
  - work/project
  - devops/container
  - devops/homelab
  - devops/storage
---
# Nextcloud

## Overview

Part of my self-hosted [[Homelab]] on the server Ergasterion (rootless [[Podman]]). I stitched together a custom
Podman compose file that mostly keeps the defaults but uses [[Valkey]] in place of [[Redis]] and [[Angie]] in place of [[NGINX]].

## What I built

- Nextcloud with a cron container, [[Postgres]] as database, [[Valkey]] as cache and [[Collabora]] for document editing
- A dedicated [[ZFS]] dataset with a 1M record size for its data
- Contacts sync to Android through [[DAVX5]]

## Outcome

Finished and running on the server.
