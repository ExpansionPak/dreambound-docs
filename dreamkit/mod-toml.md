---
title: mod.toml
parent: Dreamkit
nav_order: 2
---

# mod.toml

Every mod folder needs one.

```toml
id = "my-mod"
name = "My Mod"
version = "0.2.0"
description = "Does a thing. Needs Dreamkit."
game = "SUKE01"
keep = ["my-mod.txt"]
depends = ["dreamkit"]

[code]
linux = "code/my-mod.so"
windows = "code/my-mod.dll"
```

| Key | What |
|---|---|
| `id` | Required. Same as the folder name |
| `name` | Shown in the launcher, defaults to `id` |
| `version` | Used for update checks |
| `description` | Shown in the launcher |
| `game` | `SUKE01`. A mod for a different game gets skipped |
| `depends` | IDs that have to be on too, or the mod gets skipped |
| `conflicts` | IDs that can't be on at the same time |
| `keep` | Files updates leave alone (user config) |
| `default_enabled` | On after install, default `true` |
| `[code]` | Library per OS: `linux`, `windows` |

No `[code]` means the mod only has files or textures.
