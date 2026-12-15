---
title: Mail Sender
aliases:
  - MailSender
summary: C# desktop utility for sending batch emails from multiple sender accounts to multiple recipients with configurable intervals and HTML support.
status: finished
started: 2022-12-21
ended: 2022-12-21
date_source: commits
duration: ~1 week
team: solo
languages:
  - C#
tools:
  - Visual Studio
  - Photoshop
links:
  repo: https://github.com/nnra6864/MailSender
metrics:
  commits: 9
  releases: 1
  code_kb: 371
tags:
  - work/project
  - dev/lang/csharp
  - dev/tool
  - open-source
---
# Mail Sender

## Overview

A [[C#]] desktop utility for sending emails from a list of sender accounts to a list of recipient addresses. Built for academic purposes and as a learning project.

## What I built

- Sender and receiver list loading from text files (sender email/app-password pairs and recipient addresses)
- **Interval** option to repeat the sending process after a set number of seconds, and **Repeat** option for how many emails each sender sends to each receiver per interval
- **Pause** delay on send failure
- Plain text and HTML email body support, with loading from a text file
- Sent and failed counters with reset

## Outcome

Published on [[GitHub]] with one release.
