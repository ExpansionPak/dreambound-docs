---
title: wc_mod_api
parent: dreamkit
nav_order: 5
---

# wc_mod_api

the runtime's c api, `wc_mod_api.h`. dreamkit was built on it. use it for a mod without dreamkit, or from c

## entry points

```c
WC_MOD_EXPORT int wc_mod_init(const WcModApi* api, const WcModInfo* info);   // required, 0 = ok
WC_MOD_EXPORT void wc_mod_ready(void);   // optional, after every mod's init
WC_MOD_EXPORT void wc_mod_exit(void);    // optional, window close
```

- check `api->version` and `api->size` first
- `info`: `id`, `version`, `root` (your folder, utf-8), `game_id`
- imports from other mods resolve in `wc_mod_ready`, not `wc_mod_init`

## hooks

```c
uint32_t hook_add(uint32_t address, int kind, WcHookFn fn, void* user, int32_t priority);
uint32_t hook_add_ex(const WcModInfo* self, uint32_t address, int kind, WcHookFn fn, void* user,
                     int32_t priority, uint32_t flags);
int hook_remove(uint32_t id);
void call_original(uint32_t address, WcCpu* cpu);
const char* hook_owner(uint32_t address);
```

- `kind`: `WC_HOOK_PRE` / `WC_HOOK_POST`
- pre hook returning `0` skips the original
- `WcHookCall`: `target`, `lr`, `sp`, `args[8]` (r3-r10)
- 0 id = rejected
- rank: priority, then modlist order, later wins
- `WC_HOOK_YIELD`: hook turns off while a higher ranked mod hooks the same function, useful as to not thrash other mods

## registers

```c
uint32_t gpr_get(WcCpu* cpu, int index);
void gpr_set(WcCpu* cpu, int index, uint32_t value);
double fpr_get(WcCpu* cpu, int index);
void fpr_set(WcCpu* cpu, int index, double value);
uint32_t call_guest(WcCpu* cpu, uint32_t address, const uint32_t* args, int count);
```

`call_guest` runs game code from inside a hook, args go to r3.., registers come back after

## memory

```c
int read8(uint32_t address, uint8_t* out);     // also read16, read32, readf32
int write8(uint32_t address, uint8_t value);   // also write16, write32, writef32
const uint8_t* host_pointer(uint32_t address);
```

0 / null = unmapped

## input and frames

```c
int deterministic_enable(void);               // init only
uint32_t frame_hook_add(WcFrameFn fn, void* user);
int input_get(int slot, WcInput* out);
int input_set(int slot, const WcInput* in);
void pump_events(void);
```

- deterministic mode: fixed clock, inputs latched once a frame. netplay uses it
- frame hooks run once a frame in deterministic mode
- `WcInput`: wiimote core `buttons`, `present`, `shake`, `pointer`, `pointer_x`, `pointer_y`
- `pump_events` during long waits so the window doesn't hang

## everything else

```c
void log(const char* mod_id, const char* message);
void presence_set(const WcPresence* presence);   // null = hand discord back
int export_fn(const WcModInfo* self, const char* name, void* fn);
void* import_fn(const char* name);               // null = nobody exports it
uint32_t menu_add(const WcModInfo* self, const char* label, WcMenuFn fn, void* user);
```

- exports are by name, `"modid.thing"`, later mods replace earlier ones
- menu fns run on the ui thread, queue game changes
- newer fields: check `api->size` before using them

## minimal mod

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
