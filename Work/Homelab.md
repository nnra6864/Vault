---
title: Homelab
summary: Self-hosted infrastructure on a home server named Ergasterion, running its services in rootless Podman on ZFS, with VPN, monitoring and a firewall.
status: active
started: 2025-04
ended:
date_source: memory
team: solo
stack:
  - Podman
  - ZFS
  - CachyOS
  - UFW
  - NetBird
  - Prometheus
  - Grafana
  - Sanoid
  - Restic
tools:
  - Neovim
related:
  - "[[Angie]]"
  - "[[Forgejo]]"
  - "[[Monitoring Stack]]"
  - "[[Mumble]]"
  - "[[n8n]]"
  - "[[NetBird]]"
  - "[[Nextcloud]]"
  - "[[omnisearch]]"
  - "[[Open WebUI]]"
  - "[[Postgres]]"
  - "[[SearXNG]]"
  - "[[Tuwunel]]"
  - "[[File Browser]]"
  - "[[CS 1.6 Podman]]"
  - "[[NnSurvival]]"
  - "[[kivotos]]"
  - "[[phylax]]"
  - "[[sema]]"
  - "[[declarative-ddns]]"
  - "[[declarative-forgejo-mirrors]]"
  - "[[Linux]]"
tags:
  - work/experience
  - devops/homelab
  - devops/container
  - devops/storage
  - devops/security
  - devops/network
  - devops/monitoring
  - devops/backup
  - linux
---
# Homelab

## Overview

My self-hosted infrastructure. The server is called Ergasterion (hostname `ergasterion`) and runs everything in
rootless [[Podman]]. My devices are named in Greek: Nous (PC), Ergasterion (server), Synekdemos and Egregoros (laptops),
Polytropos (phone), Theoros (tablet).

The current install dates from about a year and a half ago (the machine-id is dated 2025-04-23), but I am not sure
exactly.

## Hardware and system

Read on 2026-12-15:

- Gigabyte H81M-D2V, Intel Core i7-4770 (4c/8t, 3.4 GHz), 16 GB RAM, Radeon HD 6770 plus the Intel iGPU
- Kingston A400 240 GB SSD ([[ZFS]] pool `zroot`, 220 GB)
- WD Red Plus 10 TB (ZFS pool `tank`, 9.09 TB, 1.56 TB used)
- [[Arch Linux]] with the `linux-cachyos-server` kernel 7.3.8

## What I run

- Services, each in its own entry: [[Angie]] (reverse proxy), [[Forgejo]], [[Nextcloud]], [[Postgres]], [[Mumble]],
  [[Tuwunel]], [[SearXNG]], [[omnisearch]], [[Open WebUI]], [[n8n]], [[File Browser]], [[CS 1.6 Podman]], [[NnSurvival]]
- Access and monitoring: [[NetBird]] VPN, [[Monitoring Stack]] (Prometheus and Grafana, see [[Prometheus and Grafana setup]])
- My own server tools: [[sema]] (alerts to Matrix), [[phylax]], [[kivotos]], [[declarative-ddns]], [[declarative-forgejo-mirrors]]

## Containers

40 [[Podman]] containers, grouped:

- [[Forgejo]] (+ Anubis, DinD, runner)
- [[Matrix]]: [[Tuwunel]] plus [[Discord]], Telegram and WhatsApp bridges and a receiver
- [[Mumble]]
- [[NetBird]] (server + dashboard)
- OpenCloud (+ Collabora, imagor)
- Monitoring ([[Monitoring Stack]]): Prometheus, Grafana, Loki, Alloy, Alertmanager, node_exporter, podman_exporter
- [[Postgres]] + pgAdmin
- [[SearXNG]] (+ Valkey), [[omnisearch]], Miniflux
- [[declarative-ddns]]
- Game servers: counter-strike-NnCompetitive ([[Counter-Strike Servers]]), nn-survival, the Minecraft server ([[NnSurvival]])
- Sites and apps: nnstdios, 3dprintsrbija, zakazivanje, cenoskop, eds

## Technical highlights

- Storage: [[ZFS]] pool `tank` on a single disk, created with `ashift=12`, zstd compression and `atime=off`, on the `linux-cachyos-server` kernel with ARC limited to 2 GiB
- Datasets for services, Forgejo, Nextcloud, media and backups, plus a 100G reservation so the pool never fills up
- Monthly scrubs, [[Sanoid]] snapshots (hourly, daily, monthly retention) and [[Restic]] backups into a backups dataset
- Firewall: [[UFW]] with per-application profiles; SSH limited to the LAN and NFSv4 allowed only on the NetBird interface (see [[Hardening Linux]])
- Practical notes in [[Podman Tips]] and [[Podman Socket Binding]]

## Outcome

Running and in daily use. It is the self-hosted base for my chat, files, git mirrors, search, monitoring and game servers.
