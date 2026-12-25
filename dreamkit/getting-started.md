---
title: Getting Started
parent: Dreamkit
nav_order: 1
---

# Getting Started

This rundown of the modding API assumes you already know how to use C++ and are comfortable writing it.

## Layout

```
my-mod/
  mod.toml
  code/
    my-mod.cpp
    build.sh
    my-mod.so
    my-mod.dll
  files/        optional, replaces game files
  textures/     optional, texture pack
```

## The SDK

Grab `dreamkit/sdk` from the mods repo:

| File | What |
|---|---|
| `dreamkit.h` | The API |
| `dreamkit_hooks.h` | Raw hooks and memory |
| `dreamkit_game.h` | Game addresses |
| `dreamkit_mod.cpp` | Compile this into your mod |
| `wc_mod_api.h` | Runtime API |

## Code

```cpp
#include "dreamkit.h"

using namespace Dk;

void Spawned(int slot) {
    Log("%s spawned", KindName(HeroKind(slot)));
}

void ModMain() {
    OnSpawn(Spawned);
}
```

`ModMain` runs once, after every mod is loaded. Set up your events there.

## Build

Use C++20. `dreamkit_mod.cpp` compiles in with your code.

```sh
sdk=path/to/dreamkit/sdk
flags="-I$sdk -std=c++20 -O2 -shared"

# linux
c++ $flags -fPIC -fvisibility=hidden -o my-mod.so my-mod.cpp $sdk/dreamkit_mod.cpp

# windows (llvm-mingw)
x86_64-w64-mingw32-clang++ $flags -static -o my-mod.dll my-mod.cpp $sdk/dreamkit_mod.cpp
```

## mod.toml

```toml
id = "my-mod"
name = "My Mod"
version = "0.1.0"
description = "Does a thing. Needs Dreamkit." # important that you specify it needs dreamkit, because not all people have base mods
game = "SUKE01"

[code]
linux = "code/my-mod.so"
windows = "code/my-mod.dll"
```

## Run It

1. Copy the folder into `UserData/mods`
2. Turn it on in the launcher, and Dreamkit too
3. Play. `Log` lines show up in `console.log`
