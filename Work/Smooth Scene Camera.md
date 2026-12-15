---
title: Smooth Scene Camera
aliases:
  - SmoothSceneCamera
summary: Unity Editor asset that adds smooth, configurable scene camera zoom to the Unity Editor.
status: finished
started: 2025-05-31
ended: 2025-10-23
date_source: commits
duration: ~6 months
team: solo
languages:
  - C#
stack:
  - Unity
  - Editor Coroutines
tools:
  - Unity
  - Zed
  - Krita
links:
  repo: https://github.com/nnra6864/SmoothSceneCamera
  store: https://assetstore.unity.com/packages/tools/utilities/smooth-scene-camera-322424
  video: https://www.youtube.com/watch?v=mYaVEQcJrJQ
metrics:
  commits: 50
  releases: 4
  code_kb: 42
tags:
  - work/project
  - dev/lang/csharp
  - dev/gamedev/unity
  - dev/gamedev/tool
  - open-source
---
# Smooth Scene Camera

## Overview

A [[Unity]] Editor tool that brings smooth scene camera zoom to Unity, built with Unity 6.

## What I built

- Smooth scroll-wheel zoom in the Unity Scene view using [[Unity]]'s Editor Coroutines package
- Preferences window with settings for zoom amount, distance power exponent, duration, easing function (default Expo Out), near zoom limit and toggle
- Packaged for installation via Unity Package Manager (git URL), Unity Asset Store, or `.unitypackage` releases

## Outcome

Published on the [[Unity]] Asset Store and [[GitHub]] with four releases and a showcase video on [[YouTube]].
