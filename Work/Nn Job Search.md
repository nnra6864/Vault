---
title: Nn Job Search
summary: n8n workflow that scrapes 4 game-dev job boards, has a local LLM score each new offer against my CV, writes tailored cover letters for good matches and posts them to Matrix.
status: active
started: 2026-04
ended:
date_source: memory
duration: ~1-2 months of work
team: solo
stack:
  - n8n
  - Matrix
  - PostgreSQL
  - llama.cpp
tools: []
ai_assisted: false
metrics:
  platforms: 4
  score_threshold: 60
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
review my CV against the offers it finds, and notifies me through [[Matrix]].

## What I built

A single [[n8n]] workflow, run manually:

1. **Setup:** posts a dated separator to a [[Matrix]] room, reads my CV PDF and converts it to Markdown.
2. **Sources:** four job boards defined as small config nodes (URL with search filters plus CSS selectors for listing,
   title and description): [[LinkedIn]], [[Hitmarker]], Games Jobs Direct and Remote Game Jobs. The filters are remote
   Unity/game-dev roles from entry to intermediate level. New boards are added by copying a node.
3. **Scraping:** fetches each board with browser-like headers, extracts listing links, strips tracking parameters and
   makes the URLs absolute.
4. **Dedupe:** compares listings against a [[Postgres|PostgreSQL]] `jobs` table, so each offer is processed only once.
5. **Per job:** fetches the page, extracts title and description, converts the HTML to Markdown and normalises whitespace.
6. **Scoring:** a local Qwen3.5 9B model (GGUF, through an OpenAI-compatible endpoint) rates the CV against the job from
   0 to 100. The prompt weights hard requirements over nice-to-haves and uses a defined rubric, with strict JSON-schema
   output parsed by a shared sub-workflow. The score is stored in Postgres.
7. **Cover letters:** for scores of 60 or more (configurable), the same model writes a tailored 250–400-word cover
   letter, told never to invent experience. The letter is saved to Postgres.
8. **Notification:** posts the title, score, apply link and cover letter to a Matrix room.

## Technical highlights

- Runs entirely on my [[Homelab]] with a local LLM; no paid API
- Config-driven sources, so adding a platform needs no new logic
- Structured outputs with JSON schemas and retry-on-fail for the LLM steps
