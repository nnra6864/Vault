---
title: Homelab
summary: Self-hosted infrastructure on a home server named Ergasterion, running its services in rootless Podman on ZFS, with VPN, monitoring and a firewall.
status: active
started:
ended:
date_source: unknown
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

My self-hosted infrastructure. The server is called Ergasterion and runs everything in rootless Podman. My
devices are named in Greek: Nous (PC), Ergasterion (server), Synekdemos and Egregoros (laptops), Polytropos (phone), Theoros (tablet).

## What I run

- Services, each in its own entry: [[Angie]] (reverse proxy), [[Forgejo]], [[Nextcloud]], [[Postgres]], [[Mumble]],
  [[Tuwunel]], [[SearXNG]], [[omnisearch]], [[Open WebUI]], [[n8n]], [[File Browser]], [[CS 1.6 Podman]], [[NnSurvival]]
- Access and monitoring: [[NetBird]] VPN, [[Monitoring Stack]] (Prometheus and Grafana, see [[Prometheus and Grafana setup]])
- My own server tools: [[sema]] (alerts to Matrix), [[phylax]], [[kivotos]], [[declarative-ddns]], [[declarative-forgejo-mirrors]]

## Technical highlights

- Storage: ZFS pool `tank` on a single disk, created with `ashift=12`, zstd compression and `atime=off`, on the `linux-cachyos-server` kernel with ARC limited to 2 GiB
- Datasets for services, Forgejo, Nextcloud, media and backups, plus a 100G reservation so the pool never fills up
- Monthly scrubs, Sanoid snapshots (hourly, daily, monthly retention) and Restic backups into a backups dataset
- Firewall: UFW with per-application profiles; SSH limited to the LAN and NFSv4 allowed only on the NetBird interface (see [[Hardening Linux]])
- Practical notes in [[Podman Tips]] and [[Podman Socket Binding]]

## Outcome

Running and in daily use. It is the self-hosted base for my chat, files, git mirrors, search, monitoring and game servers.

<!-- TODO: when the homelab was started and the server hardware specs -->
