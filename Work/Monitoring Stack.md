---
title: Monitoring Stack
summary: Podman compose setup of Prometheus, Grafana, Loki, Alloy and Node Exporter for the homelab, with a custom container-logs dashboard, secured behind NetBird.
status: finished
started:
ended:
date_source: unknown
duration: ~1 week
team: solo
stack:
  - Podman
  - Prometheus
  - Grafana
  - Loki
  - Alloy
  - Prometheus Node Exporter
  - Angie
  - NetBird
tools:
  - Neovim
related:
  - "[[Homelab]]"
  - "[[NetBird]]"
  - "[[Angie]]"
  - "[[Prometheus and Grafana setup]]"
tags:
  - work/project
  - devops/homelab
  - devops/monitoring
  - devops/container
  - linux
---
# Monitoring Stack

## Overview

Monitoring for my self-hosted server Ergasterion (rootless [[Podman]], see [[Homelab]]). The stack is reachable only
behind [[NetBird]], with [[Angie]] in front.

## What I built

- My own [[Podman]] compose file, based on the official docs, for [[Prometheus]], [[Grafana]], [[Loki]], Alloy and Prometheus Node Exporter
- A custom Grafana graph for monitoring the logs of all containers
- A public guide written from the setup: [[Prometheus and Grafana setup]], covering Prometheus, Grafana and Node Exporter with Podman, plus adding [[Linux]] and [[Windows]] machines

## Outcome

Finished in about a week and used for monitoring the homelab.
