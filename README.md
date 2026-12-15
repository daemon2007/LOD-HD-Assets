# Legend of Dragoon HD Contributor Assets

> **Just want to play the game?** You do **not** need anything from this repository — download [**LOD HD Player (`v0.1.5-beta`)**](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.5-beta) instead.  
> **Unofficial, noncommercial community asset repository.** Original PS1 game data is never included — contributors supply their own retail game media locally.

Pair these archives with **[LOD Character Studio (`v0.3.3-beta`)](https://github.com/daemon2007/LOD-Studio/releases/tag/v0.3.3-beta)** (authoring & 9-character battle/field import) and **[LOD HD Player (`v0.1.5-beta`)](https://github.com/daemon2007/LOD-HD-Player/releases/tag/v0.1.5-beta)** (playing the HD remaster).

## 🎨 Your first Studio project

1. Extract the [Studio app](https://github.com/daemon2007/LOD-Studio/releases/download/v0.3.3-beta/LOD-Character-Studio-v0.3.3-beta-win64.zip) into a writable folder.
2. Extract [Starter Assets](https://github.com/daemon2007/LOD-HD-Assets/releases/download/v0.1.0-beta/M3-4B1_STUDIO_STARTER_ASSETS.zip) into that same folder. Check that `library` sits beside `LOD Character Studio.exe`.
3. Run `Launch Studio.cmd`, select your extracted NTSC-U `files` folder and press **F1** for the Interactive Academy.

[Follow the Studio walkthrough](https://github.com/daemon2007/LOD-HD-Documentation/blob/main/STUDIO_FIRST_STEPS.md) · [Browse all asset files](https://github.com/daemon2007/LOD-HD-Assets/releases/tag/v0.1.0-beta)

## Which Asset Archive Do I Need?

Download from **[LOD-HD-Assets `v0.1.0-beta`](https://github.com/daemon2007/LOD-HD-Assets/releases/tag/v0.1.0-beta)** *(this is the current Assets release — separate from the older Player `v0.1.0-beta`)*:

| Archive | Size | Who needs it |
| --- | ---: | --- |
| **Studio Starter Assets** ([`M3-4B1_STUDIO_STARTER_ASSETS.zip`](https://github.com/daemon2007/LOD-HD-Assets/releases/download/v0.1.0-beta/M3-4B1_STUDIO_STARTER_ASSETS.zip)) | 43.7 MiB | **Everyone starting LOD Character Studio** — extract into the folder containing `LOD Character Studio.exe`. |
| **Authoring Assets Part 1 & 2** ([`M3-4B1_AUTHORING_ASSETS_01.zip`](https://github.com/daemon2007/LOD-HD-Assets/releases/download/v0.1.0-beta/M3-4B1_AUTHORING_ASSETS_01.zip), [`M3-4B1_AUTHORING_ASSETS_02.zip`](https://github.com/daemon2007/LOD-HD-Assets/releases/download/v0.1.0-beta/M3-4B1_AUTHORING_ASSETS_02.zip)) | 1.64 GiB + 288 MiB | **9-character animators & artists** — extract into the same Studio root (their `library/` folders merge). Keep your edits under `state/`. |
| **Player Payloads & Packaging Inputs** (`M3-4B1_PLAYER_PAYLOADS.zip`, `M3-4B1_PLAYER_PACKAGING_INPUTS.zip`) | 1.58 GiB + 1.5 MiB | **Engine maintainers & release builders** — content-addressed inputs for [building Player media](https://github.com/daemon2007/LOD-HD-Player/blob/main/BUILD_AND_PACKAGE.md). |

## Prepared Battle Animation Timelines (Local Generation — Option A)

Original-game-derived battle animation timelines (`.anim.json`) are **not** distributed as a downloadable ZIP. Contributors generate all **350 prepared timelines** locally from their own extracted NTSC-U retail data using `ExportBattleAnimation` in `LOD-HD-Player`.

- **[Battle Clip Library Policy & Local Generation Commands](BATTLE_CLIP_LIBRARY_POLICY.md)**
- **Reference Inventories:** [Addition Coverage Matrix](ADDITION_COVERAGE_MATRIX.csv) · [Battle Timeline Identity Crosswalk](BATTLE_TIMELINE_IDENTITY_CROSSWALK.csv) · [Standard Battle Animation Inventory](STANDARD_BATTLE_ANIMATION_INVENTORY.csv) · [Asset Distribution Manifest](CONTRIBUTOR_ASSET_DISTRIBUTION_MANIFEST.json)
- **Guides:** [Studio First Steps](https://github.com/daemon2007/LOD-HD-Documentation/blob/main/STUDIO_FIRST_STEPS.md) · [Academy Practice](https://github.com/daemon2007/LOD-HD-Documentation/blob/main/ACADEMY_PRACTICE.md) · [Share a Correction](https://github.com/daemon2007/LOD-HD-Documentation/blob/main/CONTRIBUTING.md)
