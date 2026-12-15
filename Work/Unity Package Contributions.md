---
title: Unity Package Contributions
summary: 24 merged pull requests and 3 open pull requests across 20 open-source Unity packages, porting them to Unity 6.4/6.5/6.7 and Unity 7 API changes and adding editor features.
status: active
started: 2025-05-03
ended:
date_source: commits
team: upstream open source
role: external contributor
languages:
  - C#
stack:
  - Unity
metrics:
  prs_merged: 24
  prs_open: 3
  repos: 20
related:
  - "[[Unity Project Rules]]"
  - "[[Unity Support]]"
tags:
  - work/contribution
  - open-source
  - dev/gamedev/unity
  - dev/lang/csharp
---
# Unity Package Contributions

## Overview

Bug fixes, API compatibility ports for [[Unity]] 6.4, 6.5, 6.7, and Unity 7, and editor feature additions across open-source Unity packages.

## Pull requests

### Artifice Toolkit (`AbZorbaGames/artificetoolkit`, 3 merged)

- [Validate Input Attribute](https://github.com/AbZorbaGames/artificetoolkit/pull/39) (+610/−33, 2025-05): implemented `[ValidateInput]` attribute with field, property, and method conditions
- [6.5 Fixes](https://github.com/AbZorbaGames/artificetoolkit/pull/210) (+42/−10, 2026-04): [[Unity]] 6.5 `EntityId` compatibility
- [V7 fixes](https://github.com/AbZorbaGames/artificetoolkit/pull/237) (+787/−164, 2026-12): fixes for Unity 7 errors

### Mulligan Renamer (`redbluegames/unity-mulligan-renamer`, 3 merged)

- [6.5 Fixes](https://github.com/redbluegames/unity-mulligan-renamer/pull/297) (+53/−13, 2026-03)
- [Switched min #if version to 6.4 to avoid obsolete warnings](https://github.com/redbluegames/unity-mulligan-renamer/pull/298) (2026-04)
- [Unity 6.7 fixes](https://github.com/redbluegames/unity-mulligan-renamer/pull/299) (+52/−17, 2026-08)

### Easy Text Effects (`LeiQiaoZhi/Easy-Text-Effects-for-Unity`, 2 merged)

- [Live Reload](https://github.com/LeiQiaoZhi/Easy-Text-Effects-for-Unity/pull/15) (+239/−1, 2025-06): event-based live reload for text effects
- [Moved ListenForEffectChanges to Refresh](https://github.com/LeiQiaoZhi/Easy-Text-Effects-for-Unity/pull/18) (2025-06): fixed effect change listening when added via script

### Asset Usage Detector (`yasirkula/UnityAssetUsageDetector`, 2 merged)

- [6.5 Fixes](https://github.com/yasirkula/UnityAssetUsageDetector/pull/49) (2026-03)
- [fix: .gitignore for Unity 7](https://github.com/yasirkula/UnityAssetUsageDetector/pull/53) (2026-12)

### UnitySingleton (`UnityCommunity/UnitySingleton`, 2 merged)

- [Fixed the existing instance being deleted in Awake](https://github.com/UnityCommunity/UnitySingleton/pull/22) (2025-09)
- [Added `[DefaultExecutionOrder(-50)]` to MonoSingleton](https://github.com/UnityCommunity/UnitySingleton/pull/23) (2025-09)

### Other packages (12 merged, 3 open)

- `andrumak/MyBox`: [6.5 Fixes](https://github.com/andrumak/MyBox/pull/279) (+111/−15, 2026-05)
- `TylerTemp/SaintsField`: [6.5 Fixes](https://github.com/TylerTemp/SaintsField/pull/374) (+95/−6, 2026-04)
- `annulusgames/Alchemy`: [6.5 Fixes](https://github.com/annulusgames/Alchemy/pull/135) (+60/−8, 2026-07)
- `Alaxxxx/CustomToolbar`: [6.5 Fixes](https://github.com/Alaxxxx/CustomToolbar/pull/26) (+42/−10, 2026-04)
- `WooshiiDev/HierarchyDecorator`: [6.5 Fixes](https://github.com/WooshiiDev/HierarchyDecorator/pull/145) (+48/−2, 2026-05)
- `arimger/Unity-Editor-Toolbox`: [6.5 Fixes](https://github.com/arimger/Unity-Editor-Toolbox/pull/152) (+28/−1, 2026-04)
- `apyra/nvim-unity`: [Made the Save method static to fix an error](https://github.com/apyra/nvim-unity/pull/38) (+11/−12, 2026-04)
- `codewriter-packages/Tri-Inspector`: [6.5 Fixes](https://github.com/codewriter-packages/Tri-Inspector/pull/232) (2026-04)
- `annulusgames/LitMotion`: [6.5 Fixes](https://github.com/annulusgames/LitMotion/pull/276) (2026-05)
- `handzlikchris/FastScriptReload`: [Replaced GetInstanceID() with GetEntityId() for Unity 6.4 API changes](https://github.com/handzlikchris/FastScriptReload/pull/201) (2026-04)
- `mob-sakai/UIEffect`: [fix: Better .gitignore for Unity 7](https://github.com/mob-sakai/UIEffect/pull/417) (2026-12)
- `Ravbug/UnityHubNative`: [Showing the `Editor Versions/Install New` button on Linux](https://github.com/Ravbug/UnityHubNative/pull/54) (2025-07)
- `ValveSoftware/steamvr_unity_plugin`: [Unity 6 Fixes](https://github.com/ValveSoftware/steamvr_unity_plugin/pull/1133) (+177/−27, 2025-12) (open)
- `SadnessMonday/BetterPhysics`: [6.5 Fixes](https://github.com/SadnessMonday/BetterPhysics/pull/4) (+50/−3, 2026-03) (open)
- `lukakldiashvili/Unified-Universal-Blur`: [fix: .gitignore for Unity 7](https://github.com/lukakldiashvili/Unified-Universal-Blur/pull/61) (2026-12) (open)

## Outcome

24 pull requests merged across 17 repositories (plus 3 open PRs), keeping widely used [[Unity]] editor and runtime packages compatible with Unity 6.4–6.7 and Unity 7, alongside a custom fork of [OpenFracture](https://github.com/nnra6864/OpenFracture) (13 commits, 2025-06).
