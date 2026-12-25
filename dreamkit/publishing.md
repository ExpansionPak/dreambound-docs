---
title: Publishing
parent: Dreamkit
nav_order: 6
---

# Publishing

Put your mods in a GitHub repo with releases, and anyone can add it to their launcher.

## The Release

The launcher reads the repo's **latest release**:

1. `index.toml` asset: lists every mod in the release
2. No index: every `<id>-<version>.zip` is a mod
3. One zip, no index: the whole release is one mod, with the version from the tag

## Zips

Mod folder at the top:

```
my-mod-0.2.0.zip
  my-mod/
    mod.toml
    code/my-mod.so
    code/my-mod.dll
```

Ship both the `.so` and the `.dll` (`.dylib` later when we support macOS, so revisit this page).

## index.toml

```toml
[[mod]]
id = "my-mod"
name = "My Mod"
version = "0.2.0"
description = "Does a thing. Needs Dreamkit."
asset = "my-mod-0.2.0.zip"
```

`id`, `version` and `asset` are required.

## Updates

- Bump `version` in `mod.toml` and `index.toml`, then make a new release
- Launchers see it on the next start and show the update banner
- `keep` files in `mod.toml` survive the update
- Several mods in one repo? One release with every zip and `index.toml`, then swap assets for updates
