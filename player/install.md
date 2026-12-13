---
title: install
parent: player guide
nav_order: 1
---

# install

## you need

- the launcher from the releases page
- your own copy of kirby's return to dream land, us version (SUKE01)
- disc image: iso, wbfs, rvz, wia, ciso or gcz
- or a folder you already extracted (DolphinTool, for example)

## first run

the launcher walks you through it:

1. **location**: where dreambound goes
2. **disc**: pick your disc image, it check that it's SUKE01
3. **mods**: asks if you want the stock mods
4. **install**: extracts the game, grabs the mods
5. **done**: hit play

## where stuff lives

everything stays in the install folder, `portable.txt` marks it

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

move the folder and everything comes with it

## settings

- launcher: resolution, display mode, controls
- in game: F10
- by hand: `UserData/Config.toml`, read at startup
