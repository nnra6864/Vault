---
title: zeux
aliases:
  - ζευξ
summary: Native chat client for Matrix, Discord and Mumble written in Rust with a Slint UI, with multi-account support and workspaces; my daily driver while still early.
status: active
started: 2026-12-10
ended:
date_source: commits
duration: ~5 days
team: Trowee and me
role: co-developer
languages:
  - Rust
  - Slint
  - PowerShell
  - Python
  - Shell
stack:
  - Matrix
  - Mumble
  - Discord
  - Slint
ai_assisted: true
metrics:
  commits: 240
  my_commits: 122
  code_kb: 2288
related:
  - "[[NnStdios]]"
  - "[[Mumble]]"
tags:
  - work/project
  - dev/lang/rust
  - dev/tool
  - linux
---
# zeux

## Overview

A chat client for [[Matrix]], [[Discord]] and [[Mumble]], and possibly more later. The name is Greek *zeux* (ζευξ), a stem
meaning "joining". It is an early work in progress and the repository is private until it is ready. It already
works and is my daily driver; the Discord part is not ready.

[[Trowee]] and I work on it equally. I came up with the idea and he wanted the same thing. Whoever wants a feature
implements it. I did most of the design work; he contributed the initial project structure, some ideas and the visuals.
His commit count looks higher because he had lots of Claude usage and told me to use it up, so I worked from his PC.

## What I built

- Native multi-account support, plus workspaces that group accounts
- Native build on all platforms, in [[Rust]] with a [[Slint]] UI
- In-chat previews and many quality-of-life features
- [[Windows]] and [[Linux]] build scripts and CI builds

## Technical highlights

- README describes a themeable glassmorphism design and native screenshare without WebRTC as goals
- Fonts built from my [[Maple Font Build]] fork

## AI use

The project is agentically engineered: AI wrote most of the code under my direction.
