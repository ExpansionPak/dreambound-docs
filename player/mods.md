---
title: mods
parent: player guide
nav_order: 3
---

# mods

mods live in `UserData/mods`, one folder each. the game loads mods before starting

## turning them on and off

- launcher, mods tab
- order matters, later mods win when two touch the same thing
- the game reads `modlist.toml`, the launcher writes it

```toml
[[mod]]
id = "stage-warp"
enabled = true
```

a folder that isn't in `modlist.toml` gets skipped

## stock mods

| mod | does |
|---|---|
| dreamkit | modding api, other mods may need it |
| netplay | online with up to 4 friends |
| rich-presence | discord status with the level you're in |
| stage-warp | warp to any room from F10 > mods |
| kirby-hd | hd character textures, by cast |

## repos

- launcher keeps a list of github repos to pull mods from, stock repo should be in there already
- add one from mods > get mods
- each repo's latest release gets checked on start
- new version → "mod updates available" banner, one click to update
- files a mod marks as `keep` survive updates (your warp.txt, netplay.txt etc)

## texture packs

dolphin style, `tex1_<w>x<h>_<hash>_..._<format>.png` in a mod's `textures/` folder

## riivolution

- file patches from riivolution xmls work
- code patches (`<memory>`) don't, the game refuses to start and tells you which mod
