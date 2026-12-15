---
title: Nn Job Search
summary: n8n workflow that searches many job platforms, has an AI review my CV against each offer, and sends notifications through Matrix.
status: active
started:
ended:
date_source: unknown
team: solo
stack:
  - n8n
  - Matrix
  - SearXNG
tools: []
ai_assisted: false
links: {}
related:
  - "[[n8n]]"
  - "[[SearXNG]]"
  - "[[Homelab]]"
tags:
  - work/project
  - dev/ai
  - devops/homelab
---
# Nn Job Search

## Overview

An automation that runs on my self-hosted [[n8n]] ([[Homelab]]). It searches many job platforms, uses an AI model to
review my CV against the offers it finds, and notifies me through Matrix.

## What I built

- An n8n workflow that collects offers from multiple job platforms
- An AI review step that compares each offer with my CV
- Matrix notifications for matches

## Outcome

Planned improvements:

- Connect to a database such as PostgreSQL to filter out offers already sent
- Support notifications through something other than Matrix
It covers about 5 job platforms.
<!-- TODO: start date and the n8n workflow details -->
