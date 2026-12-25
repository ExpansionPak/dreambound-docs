---
title: Mods
parent: Player Guide
nav_order: 3
---

# Mods

Mods live in `UserData/mods`, one folder each. The game loads mods before starting.

## Turning Them On and Off

- Use the Mods tab in the launcher
- Order matters. Later mods win when two touch the same thing
- The game reads `modlist.toml`, and the launcher writes it

```toml
[[mod]]
id = "netplay"
enabled = true
```

A folder that isn't in `modlist.toml` gets skipped.

## Stock Mods

| Mod | Does |
|---|---|
| Dreamkit | Modding API, other mods may need it |
| Netplay | Online with up to 4 friends |
| Rich Presence | Discord status with the level you're in |
| Skip Strap Screen | Skips the wrist strap screen at boot |
| HD Character Textures | Sharper character textures, by Cast |

## Repos

- The launcher keeps a list of GitHub repos to pull mods from. The stock repo should be in there already
- Add one from Mods > Get mods
- Each repo's latest release gets checked on start
- A new version shows a "Mod updates available" banner. It takes one click to update
- Files a mod marks as `keep` survive updates (your `netplay.txt`, for example)

## Texture Packs

Dolphin style, `tex1_<w>x<h>_<hash>_..._<format>.png` in a mod's `textures/` folder.

## Riivolution

- File patches from Riivolution XMLs work
- Code patches (`<memory>`) don't. The game refuses to start and tells you which mod
