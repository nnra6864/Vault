---
title: UnityJSONUtils
aliases:
  - NnJSONUtils
summary: Unity C# module providing JSON deserialization types and UI component definitions via Newtonsoft JSON.
status: active
started: 2025-01-10
ended:
date_source: commits
duration: ~15 months
team: solo
languages:
  - C#
stack:
  - Unity
  - Newtonsoft JSON
links:
  repo: https://github.com/nnra6864/UnityJSONUtils
metrics:
  commits: 53
  code_kb: 51
related:
  - "[[Nisualizer]]"
  - "[[NnUnityTextUtils]]"
  - "[[NnUnityUtils]]"
tags:
  - work/project
  - dev/lang/csharp
  - dev/gamedev/unity
  - dev/lib
  - open-source
---
# UnityJSONUtils

## Overview

A [[C#]] [[Unity]] module acting as a one-way bridge from JSON to Unity types and UI components, built on [[Newtonsoft JSON]] (`com.unity.nuget.newtonsoft-json`) and [[NnUnityTextUtils]].

## What I built

- Custom JSON type wrappers for Unity primitives such as `Color` and `Gradient`
- JSON-driven definitions for Unity UI components such as `Canvas` and `Text`

## Outcome

Actively used across the author's Unity projects (including [[Nisualizer]]) as a git submodule.
