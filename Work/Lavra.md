---
title: Lavra
summary: Modular, transportable 3D-printed PC case built procedurally in Blender Geometry Nodes and Python.
status: active
started: 2026-11-25
ended:
date_source: commits
duration: ~3 weeks
team: solo
languages:
  - Python
stack:
  - Blender
  - Geometry Nodes
tools:
  - Blender
metrics:
  commits: 84
  code_kb: 723
tags:
  - work/project
  - dev/lang/python
  - media/3d
  - making/3d-print
---
# Lavra

## Overview

A modular, transportable, 3D-printed PC case built in [[Blender]] 5.3 [[Geometry Nodes]] and driven by [[Python]] build and verification scripts, customizable via modifier properties.

## What I built

- `Stand-ins` collection with parameterized hardware models (motherboard with RAM, GPU, PCIe riser, AIO radiator/fans/pump, case fan, PSU, HDD) that output screw-hole, slot and seat mount points
- `Lavra_Layout` object placing stand-ins with configurable GPU mounting (riser over the board or direct slot), clearances and cable/AIO tube routing volumes
- `Lavra_Core` six-piece interlocking shell (base tray, board wall, side wall, front frame, rear frame, top bridge) using dovetail joints, heat-set insert mounts, vent grilles, air guide mounts and a GPU support channel
- Four test coupons (`Core_Dovetail_Coupon`, `Bridge_Corner_Coupon`, `Board_Post_Coupon`, `GPU_Channel_Coupon`) cut directly from the core geometry for test prints
- Headless [[Blender]] [[Python]] scripts for building (`build.py`), layout studies (`layout_study.py`), automated geometry/dimension checks (`check_build.py`, `check_standins.py`, `check_study.py`, `check_layout.py`, `check_core.py`), preview rendering and STL/print export (`export.py`)

## Technical highlights

- Global printer settings on `Lavra_Settings` with build protection against overwriting hand-edited node groups
- Mesh attributes exported for inspection in [[Blender]]'s Spreadsheet: `vent_area`, `intake_area`, `key_screw_length` and `board_screw_length`

## Outcome

Work in progress (private repository).
