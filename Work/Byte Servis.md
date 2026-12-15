---
title: Byte Servis
summary: Planned PC repair shop with documented repairs and a hand-written PostgreSQL database schema.
status: archived
started:
ended:
date_source: unknown
duration: ~1 month
team: author, brother, and a friend
role: database design and PC repairs
languages:
  - SQL
stack:
  - PostgreSQL
tools:
  - Zed
  - Neovim
related:
  - "[[Postgres]]"
tags:
  - work/project
  - dev/lang/sql
  - dev/database
---
# Byte Servis

## Overview

A PC repair shop started with the author's brother and a friend. Although the business was archived before full launch, several repairs (including their own machines) were completed and documented, alongside a hand-written [[Postgres|PostgreSQL]] database designed to manage the shop.

## What I built

- Hand-written [[Postgres|PostgreSQL]] schema (~1 week of work) covering users (abstracting customers and employees), devices (type, brand, model, serial number), orders, services, payments/tips, discounts, and contact preferences
- Order and service status history tables, an audit log tracking who made changes, and [[SQL]] views for lookups such as profit
- Data validation constraints (`CHECK`, `UNIQUE`) and JSONB-based service type detail templates
- Completed and documented several PC repairs

## Technical highlights

- Modeled service type options as templates that instantiate per-order service details without coupling to the template
- Unified customer/employee identity via a shared `users` table to simplify audit logging

## Outcome

Archived when the friend decided to step away from the project.
