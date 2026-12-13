---
title: dreamkit
has_children: true
nav_order: 3
---

# dreamkit

dreamkit is the modding api. mods are plain c++, built into a .so (linux) / .dll (windows), dreambound loads them before the game starts

two layers:

- **dreamkit** (`dreamkit.h`): heroes, enemies, items, maps, hp, input, menus. use this
- **wc_mod_api** (`wc_mod_api.h`): raw hooks and guest memory, what dreamkit was built on

```cpp
#include "dreamkit.h"

using namespace Dk;

int TakeOne(int slot, int amount) {
    return 1;
}

void ModMain() {
    SetSpeed(2.0f);
    OnDamage(TakeOne);
}
```

- [getting started](getting-started.html)
- [mod.toml](mod-toml.html)
- [dreamkit api](api.html)
- [raw hooks](hooks.html)
- [wc_mod_api](wc-mod-api.html)
- [publishing](publishing.html)
