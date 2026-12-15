---
created: 2026-06-13 16:36
tags:
  - type/tip
  - type/guide
  - making/3d-print
aliases:
---
This is almost certainly caused by a somewhat hidden, enabled by default, [[Orca Slicer]] setting.
1. Enable `Process -> Show/Hide advanced parameters`
	![[../Assets/Orca_Slicer_-_Advanced_Parameters_Toggle.jxl]]
2. Disable `Others -> G-code output -> Reduce infill retraction`
	![[../Assets/Orca_Slicer_-_Reduce_infill_retraction.jxl]]

Test to confirm it no longer scrapes the infill.
