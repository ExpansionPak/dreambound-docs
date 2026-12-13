---
title: mod.toml
parent: dreamkit
nav_order: 2
---

# mod.toml

every mod folder needs one

```toml
id = "stage-warp"
name = "Stage Warp"
version = "0.2.0"
description = "Warp to any room from F10 > Mods > Stage Warp. Needs Dreamkit."
game = "SUKE01"
keep = ["warp.txt"]
depends = ["dreamkit"]

[code]
linux = "code/stage-warp.so"
windows = "code/stage-warp.dll"
```

| key | what |
|---|---|
| `id` | required. same as the folder name |
| `name` | shown in the launcher, defaults to id |
| `version` | used for update checks |
| `description` | shown in the launcher |
| `game` | `SUKE01`. a mod for a different game gets skipped |
| `depends` | ids that have to be on too, else skipped |
| `conflicts` | ids that can't be on at the same time |
| `keep` | files updates leave alone (user config) |
| `default_enabled` | on after install, default `true` |
| `[code]` | library per os: `linux`, `windows` |

no `[code]` = file / texture only mod
