---
title: omnisearch
summary: Minimal Alpine-based Podman container for the omnisearch search engine, with branding customization, run on my homelab behind NetBird.
status: finished
started: 2026-03-24
ended: 2026-11-06
date_source: commits
duration: ~1 day
team: solo
languages:
  - Dockerfile
stack:
  - omnisearch
  - beaker
  - Alpine
  - Podman
  - pasta
  - Angie
  - NetBird
tools:
  - Podman
  - Neovim
  - omnisearch
  - Angie
  - NetBird
links:
  repo: https://github.com/nnra6864/omnisearch-podman
metrics:
  commits: 32
  code_kb: 2
related:
  - "[[Homelab]]"
  - "[[SearXNG]]"
  - "[[NetBird]]"
  - "[[Angie]]"
tags:
  - work/project
  - devops/homelab
  - devops/container
  - linux
---
# omnisearch

## Overview

A [[Podman]] setup for [omnisearch](https://git.bwaaa.space/omnisearch/about/) (with its beaker component) on my
[[Homelab]] (server "Ergasterion"). The repo also uses pasta for rootless networking.

## What I built

- A simple Dockerfile and [[Podman]] compose file that builds, runs and installs omnisearch
- Branding customization through an `APP_NAME` env variable that sets the labels and tab name
- [[Alpine]] as the base image for a minimal footprint
- Documented usage: build, run, update and stop with `podman compose`
- Secured behind [[NetBird]]

## Outcome

The first version took about a day. The repository has 32 commits between 2026-03 and 2026-11.
