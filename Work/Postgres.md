---
title: Postgres
summary: Minimal, hardened rootless Podman setup of PostgreSQL with a pgAdmin web UI on my homelab, reachable only through NetBird.
status: finished
started:
ended:
date_source: unknown
duration: ~1 day
team: solo
stack:
  - PostgreSQL
  - pgAdmin
  - Podman
  - NetBird
tools:
  - Podman
  - Neovim
  - PostgreSQL
  - pgAdmin4
  - Angie
  - NetBird
related:
  - "[[Homelab]]"
  - "[[NetBird]]"
  - "[[Angie]]"
  - "[[Nextcloud]]"
tags:
  - work/project
  - dev/lang/sql
  - dev/database
  - devops/container
  - devops/homelab
  - devops/security
---
# Postgres

## Overview

Part of my self-hosted [[Homelab]] on the server Ergasterion (rootless [[Podman]]). I took the official [[Postgres|PostgreSQL]]
compose file, adjusted it for Podman and made it as minimal and efficient as possible. It serves the database for my services, such as [[Nextcloud]].

## What I built

- A hardened instance where databases cannot see each other
- A [[pgAdmin4]] instance as the web UI
- Access secured behind [[NetBird]]

## Technical highlights

- Revoked all permissions of the `PUBLIC` role on `template1` and the default database, and repeated for each new database (see [[Harden PostgreSQL]])

## Outcome

Finished and running on the server.
