---
title: Ricer CS
summary: C# rewrite of the Ricer dotfile templating tool featuring a custom language, tokenizer, and parser.
status: abandoned
started: 2025-10-06
ended: 2026-02-27
date_source: commits
duration: ~5 months
team: solo
languages:
  - C#
tools:
  - Neovim
links:
  repo: https://github.com/nnra6864/ricer_cs
metrics:
  commits: 133
  code_kb: 48
related:
  - "[[Ricer]]"
  - "[[Kosm]]"
  - "[[Ricerland]]"
tags:
  - work/project
  - dev/lang/csharp
  - dev/tool
  - linux/ricing
  - open-source
---
# Ricer CS

## Overview

A [[C#]] rewrite of [[Ricer]] built because I was more familiar with C# than [[Python]]. It included a custom configuration language, tokenizer, and AST parser.

## What I built

- Custom configuration language, tokenizer, and AST parser in [[C#]]
- Design notes for inline find-and-replace operations (`Ricer.Find(...)`) and flow control to simplify templates

## Outcome

Abandoned after ~5 months when I pivoted to a new approach—defining targeted replacements instead of maintaining full template files—which led to [[Kosm]].
