---
title: publishing
parent: dreamkit
nav_order: 6
---

# publishing

put your mods in a github repo with releases, anyone can add it to their launcher

## the release

the launcher reads the repo's **latest release**:

1. `index.toml` asset: lists every mod in the release
2. no index: every `<id>-<version>.zip` is a mod
3. one zip, no index: the whole release is one mod, version from the tag

## zips

mod folder at the top:

```
stage-warp-0.2.0.zip
  stage-warp/
    mod.toml
    code/stage-warp.so
    code/stage-warp.dll
```

ship both the .so and the .dll (.dylib later when we support macos, revisit this page)

## index.toml

```toml
[[mod]]
id = "stage-warp"
name = "Stage Warp"
version = "0.2.0"
description = "Warp to any room from F10 > Mods > Stage Warp. Needs Dreamkit."
asset = "stage-warp-0.2.0.zip"
```

`id`, `version` and `asset` are required

## updates

- bump `version` in mod.toml and index.toml, make a new release
- launchers see it next start, show the update banner
- `keep` files in mod.toml survive the update
- several mods in one repo? one release with every zip + index.toml, swap assets for updates
