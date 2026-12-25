---
title: wc_mod_api
parent: Dreamkit
nav_order: 5
---

# wc_mod_api

The runtime's C API, `wc_mod_api.h`. Dreamkit was built on it. Use it for a mod without Dreamkit, or from C.

## Entry Points

```c
WC_MOD_EXPORT int wc_mod_init(const WcModApi* api, const WcModInfo* info);   // required, 0 = ok
WC_MOD_EXPORT void wc_mod_ready(void);   // optional, after every mod's init
WC_MOD_EXPORT void wc_mod_exit(void);    // optional, window close
```

- Check `api->version` and `api->size` first
- `info`: `id`, `version`, `root` (your folder, UTF-8), `game_id`
- Imports from other mods resolve in `wc_mod_ready`, not `wc_mod_init`

## Hooks

```c
uint32_t hook_add(uint32_t address, int kind, WcHookFn fn, void* user, int32_t priority);
uint32_t hook_add_ex(const WcModInfo* self, uint32_t address, int kind, WcHookFn fn, void* user,
                     int32_t priority, uint32_t flags);
int hook_remove(uint32_t id);
void call_original(uint32_t address, WcCpu* cpu);
const char* hook_owner(uint32_t address);
```

- `kind`: `WC_HOOK_PRE` / `WC_HOOK_POST`
- A pre hook returning `0` skips the original
- `WcHookCall`: `target`, `lr`, `sp`, `args[8]` (r3-r10)
- An ID of 0 means it was rejected
- Rank: Priority, then modlist order. Later wins
- `WC_HOOK_YIELD`: The hook turns off while a higher-ranked mod hooks the same function, which is useful so you don't thrash other mods

## Registers

```c
uint32_t gpr_get(WcCpu* cpu, int index);
void gpr_set(WcCpu* cpu, int index, uint32_t value);
double fpr_get(WcCpu* cpu, int index);
void fpr_set(WcCpu* cpu, int index, double value);
uint32_t call_guest(WcCpu* cpu, uint32_t address, const uint32_t* args, int count);
```

`call_guest` runs game code from inside a hook. Args go to r3 and up, and registers come back after.

## Memory

```c
int read8(uint32_t address, uint8_t* out);     // also read16, read32, readf32
int write8(uint32_t address, uint8_t value);   // also write16, write32, writef32
const uint8_t* host_pointer(uint32_t address);
```

0 or null means unmapped.

## Input and Frames

```c
int deterministic_enable(void);               // init only
uint32_t frame_hook_add(WcFrameFn fn, void* user);
int input_get(int slot, WcInput* out);
int input_set(int slot, const WcInput* in);
void pump_events(void);
```

- Deterministic mode: Fixed clock, inputs latched once a frame. Netplay uses it
- Frame hooks run once a frame in deterministic mode
- `WcInput`: Wii Remote core `buttons`, `present`, `shake`, `pointer`, `pointer_x`, `pointer_y`
- Call `pump_events` during long waits so the window doesn't hang

## Everything Else

```c
void log(const char* mod_id, const char* message);
void presence_set(const WcPresence* presence);   // null = hand discord back
int export_fn(const WcModInfo* self, const char* name, void* fn);
void* import_fn(const char* name);               // null = nobody exports it
uint32_t menu_add(const WcModInfo* self, const char* label, WcMenuFn fn, void* user);
```

- Exports are by name, `"modid.thing"`. Later mods replace earlier ones
- Menu functions run on the UI thread, so queue game changes
- Newer fields: Check `api->size` before using them

## Minimal Mod

```c
#include "wc_mod_api.h"

static const WcModApi* g_api;

static int OnThing(WcCpu* cpu, const WcHookCall* call, void* user) {
    g_api->log("my-mod", "hit");
    return 1;
}

WC_MOD_EXPORT int wc_mod_init(const WcModApi* api, const WcModInfo* info) {
    if (api->version < WC_MOD_API_VERSION || api->size < sizeof(WcModApi)) return 1;
    g_api = api;
    api->hook_add(0x8034F59C, WC_HOOK_PRE, OnThing, 0, 0);
    return 0;
}
```
