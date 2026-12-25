---
title: Dreamkit
has_children: true
nav_order: 3
---

# Dreamkit

Dreamkit is the modding API. Mods are plain C++, built into a `.so` (Linux) or `.dll` (Windows). Dreambound loads them before the game starts.

Two layers:

- **Dreamkit** (`dreamkit.h`): Heroes, enemies, items, maps, HP, input, menus. Use this
- **wc_mod_api** (`wc_mod_api.h`): Raw hooks and guest memory. It's what Dreamkit was built on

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

- [Getting Started](getting-started.html)
- [mod.toml](mod-toml.html)
- [Dreamkit API](api.html)
- [Raw Hooks](hooks.html)
- [wc_mod_api](wc-mod-api.html)
- [Publishing](publishing.html)
