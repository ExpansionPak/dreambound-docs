---
title: Raw Hooks
parent: Dreamkit
nav_order: 4
---

# Raw Hooks

For stuff Dreamkit doesn't cover yet. Use `#include "dreamkit_hooks.h"`.

## Hooking

```cpp
using HookFn = bool (*)(HookContext& hook);

bool HookBefore(uint32_t address, HookFn fn);
bool HookAfter(uint32_t address, HookFn fn);
```

- The address is a game function. See `dreamkit_game.h` or the game's `iuk.MAP`
- `HookBefore`: return `false` to skip the game's function
- `HookAfter`: runs after it, and the return value is ignored
- `false` from `HookBefore`/`HookAfter` itself means it couldn't hook

## HookContext

```cpp
uint32_t Arg(int index) const;              // r3 + index
void SetArg(int index, uint32_t value);
double FloatArg(int index) const;           // f1 + index
void SetFloatArg(int index, double value);
uint32_t Call(uint32_t function, std::initializer_list<uint32_t> args = {});
```

`Arg(0)` on a member function is `this`. `Call` runs another game function, but only inside a hook.

```cpp
bool BeforeChangeState(HookContext& hook) {
    Log("state %u", hook.Arg(1));
    return true;
}

void ModMain() {
    HookBefore(Game::StateChangerBase::changeState, BeforeChangeState);
}
```

## Memory

Game memory, with big endian handled for you.

```cpp
uint8_t Read8(uint32_t address);
uint16_t Read16(uint32_t address);
uint32_t Read32(uint32_t address);
float ReadFloat(uint32_t address);
void Write8(uint32_t address, uint8_t value);
void Write16(uint32_t address, uint16_t value);
void Write32(uint32_t address, uint32_t value);
void WriteFloat(uint32_t address, float value);

uint32_t HeroAddress(int slot);   // hero object, 0 = none
```
