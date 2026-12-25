---
title: Install
parent: Player Guide
nav_order: 1
---

# Install

## You Need

- The launcher from the releases page
- Your own copy of Kirby's Return to Dream Land, the US version (SUKE01)
- A disc image: ISO, WBFS, RVZ, WIA, CISO or GCZ
- Or a folder you already extracted (DolphinTool, for example)

## First Run

The launcher walks you through it:

1. **Location**: where Dreambound goes
2. **Disc**: pick your disc image, and it checks that it's SUKE01
3. **Mods**: asks if you want the stock mods
4. **Install**: extracts the game and grabs the mods
5. **Done**: hit play

## Where Stuff Lives

Everything stays in the install folder, which `portable.txt` marks.

```
<install>/
  portable.txt
  bin/                  game
  UserData/
    Config.toml         settings
    NAND/               saves
    mods/               mods + modlist.toml
    Logs/               one folder per run
```

Move the folder and everything comes with it.

## Settings

- Launcher: resolution, display mode, controls
- In game: F10
- By hand: `UserData/Config.toml`, read at startup
