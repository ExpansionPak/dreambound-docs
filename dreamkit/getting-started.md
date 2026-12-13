---
title: getting started
parent: dreamkit
nav_order: 1
---

# getting started

this rundown of the modding api assumes you already know how to use c++ and are comfortable writing it

## layout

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

## the sdk

grab `dreamkit/sdk` from the mods repo:

| file | what |
|---|---|
| `dreamkit.h` | the api |
| `dreamkit_hooks.h` | raw hooks + memory |
| `dreamkit_game.h` | game addresses |
| `dreamkit_mod.cpp` | compile this into your mod |
| `wc_mod_api.h` | runtime api |

## code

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

`ModMain` runs once, after every mod is loaded. set up your events there

## build

c++20, `dreamkit_mod.cpp` compiles in with your code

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
description = "does a thing. needs dreamkit" # important that you specify it needs dreamkit, because not all people have base mods
game = "SUKE01"

[code]
linux = "code/my-mod.so"
windows = "code/my-mod.dll"
```

## run it

1. copy the folder into `UserData/mods`
2. turn it on in the launcher, dreamkit too
3. play, `Log` lines show up in `console.log`
