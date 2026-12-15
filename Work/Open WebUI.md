---
title: Open WebUI
summary: Self-hosted Open WebUI deployment on Podman with SearXNG search and crawl4ai crawling, secured behind NetBird.
status: finished
started:
ended:
date_source: unknown
duration: ~3 days
team: solo
stack:
  - Open WebUI
  - Podman
  - crawl4ai
  - SearXNG
  - Angie
  - NetBird
tools:
  - Neovim
related:
  - "[[Homelab]]"
  - "[[SearXNG]]"
  - "[[NetBird]]"
  - "[[Angie]]"
  - "[[Open WebUI - JSON.parse unexpected character at line 1 column 1 of the JSON data]]"
tags:
  - work/project
  - dev/ai
  - devops/homelab
  - devops/container
---
# Open WebUI

## Overview

A self-hosted Open WebUI instance on my server Ergasterion (rootless [[Podman]], see [[Homelab]]), reachable behind
[[NetBird]].

## What I built

- Took the official compose file, adjusted it for [[Podman]] and made it as minimal and efficient as possible
- Connected my own [[SearXNG]] instance for web search
- Added [[crawl4ai]] for crawling
- Secured it behind [[NetBird]], with [[Angie]] in front

## Outcome

Finished in about 3 days. A related troubleshooting note: [[Open WebUI - JSON.parse unexpected character at line 1 column 1 of the JSON data]].
