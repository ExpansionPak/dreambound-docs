---
title: Dreamkit API
parent: Dreamkit
nav_order: 3
---

# Dreamkit API

Everything is in `namespace Dk`, from `dreamkit.h`.

Slots are hero slots, `0` to `MaxHeroes - 1` (8). IDs are enemy or item IDs, up to 128 each.

## Basics

```cpp
void Log(const char* format, ...);   // printf style, goes to console.log
const char* ModFolder();             // your mod's folder
void Export(const char* name, void* thing);
void* Import(const char* name);
```

`Export` and `Import` share stuff between mods by name, like `"mymod.thing"`.

## Heroes

```cpp
bool HeroExists(int slot);
int HeroPlayer(int slot);
Kind HeroKind(int slot);
const char* KindName(Kind kind);

Vec3 Position(int slot);
void SetPosition(int slot, Vec3 position);
Vec3 Velocity(int slot);
```

`Kind`: `KirbyPink`, `KirbyYellow`, `KirbyBlue`, `KirbyGreen`, `MetaKnight`, `Dedede`, `WaddleDee`.

## Movement

Global multipliers, `1.0` is normal.

```cpp
float Speed();
void SetSpeed(float multiplier);
float Jump();
void SetJump(float multiplier);
```

## Actions

What a hero is doing right now.

```cpp
const char* Action(int slot);
int ActionCount();
const char* ActionName(int index);
```

## Abilities

```cpp
Ability CurrentAbility(int slot);
const char* AbilityName(Ability ability);
void SetAbility(int slot, Ability ability);
```

`Ability`: `None`, `Sword`, `Cutter`, `Leaf`, `Whip`, `Fire`, `Needle`, `Beam`, `Spark`, `Stone`, `Sleep`, `Parasol`, `Water`, `HighJump`, `Tornado`, `Bomb`, `Spear`, `Hammer`, `Ice`, `Wing`, `Ninja`, `Fighter`, `Crash`, `Mike`, `Landia`, `UltraSword`, `MonsterFlame`, `FlareBeam`, `GrandHammer`, `SnowBowl`, `Meta`, `Dedede`, `Dee`.

## Health

```cpp
int Hp(int slot);
int HpMax(int slot);
void SetHp(int slot, int hp);
void Damage(int slot, int amount);
```

## Input

```cpp
uint32_t ButtonsHeld(int slot);
uint32_t ButtonsPressed(int slot);
```

`Button::Up`, `Down`, `Left`, `Right`, `One`, `Two`, `A`, `B`, `Minus`.

```cpp
if (ButtonsPressed(0) & Button::Minus) Log("minus");
```

## Maps

```cpp
int MapCount();
int MapCurrent();                  // -1 outside a level
const char* MapPath(int map);
const char* MapName(int map);
int MapFind(const char* path);
bool Warp(int map, int entrance = 0);
int WarpPending();                 // -1 = none
```

Warping from a menu waits for the next level load.

## Enemies

```cpp
bool EnemyExists(int id);
bool EnemyIsBoss(int id);
int EnemyKind(int id);
const char* EnemyName(int id);
const char* EnemyKindName(int kind, bool boss = false);
const char* EnemyGameName(int id);
const char* EnemyKindGameName(int kind, bool boss = false);
int EnemyCount();
Vec3 EnemyPosition(int id);
void SetEnemyPosition(int id, Vec3 position);
const char* EnemyAction(int id);
Ability EnemyAbility(int id);
int EnemyHp(int id);
int EnemyHpMax(int id);
void SetEnemyHp(int id, int hp);
void DefeatEnemy(int id);
```

`EnemyName` is the English name, `EnemyGameName` is the game's internal one.

## Items

```cpp
bool ItemExists(int id);
bool ItemIsCarry(int id);
int ItemKind(int id);
const char* ItemName(int id);
const char* ItemKindName(int kind, bool carry = false);
int ItemCount();
Vec3 ItemPosition(int id);
void SetItemPosition(int id, Vec3 position);
const char* ItemAction(int id);
int ItemHolder(int id);            // slot, -1 = nobody
void RemoveItem(int id);
```

## Events

Pass a function, and it gets called when the thing happens.

| Event | Args |
|---|---|
| `OnSpawn` | Slot |
| `OnDespawn` | Slot |
| `OnAction` | Slot, action, previous |
| `OnAbility` | Slot, ability, previous |
| `OnHp` | Slot, HP, previous |
| `OnDamage` | Slot, amount. Return the new amount |
| `OnMap` | Map, previous |
| `OnUpdate` | – |
| `OnFrame` | – |
| `OnMainMenu` | – |
| `OnEnemySpawn` | ID |
| `OnEnemyDespawn` | ID |
| `OnEnemyAction` | ID, action, previous |
| `OnEnemyDamage` | ID, amount. Return the new amount |
| `OnEnemyDefeat` | ID |
| `OnItemSpawn` | ID |
| `OnItemDespawn` | ID |
| `OnItemCollect` | ID, slot |
| `OnItemPickUp` | ID, slot |
| `OnItemDrop` | ID, slot |

- `OnUpdate`: Every game update while in a level
- `OnFrame`: Every frame, menus too
- `OnMainMenu`: When the main menu opens

Damage events chain, so each mod gets the last one's amount. Return `0` or less to block it.

```cpp
int NoDamage(int slot, int amount) { return 0; }

void ModMain() {
    OnDamage(NoDamage);
}
```

## Discord

```cpp
struct Presence {
    const char* details;
    const char* state;
    const char* largeImage;
    const char* largeText;
    uint32_t partySize;
    uint32_t partyMax;
};

void SetPresence(const Presence& presence);
void ClearPresence();               // back to the default
```

Null or 0 fields keep what Dreambound shows.

## Menus

Adds an entry under F10 > Mods. `draw` runs every frame while it's open.

```cpp
void AddMenu(const char* label, void (*draw)());
```

Inside `draw`, use `Dk::Ui`:

```cpp
void Text(const char* format, ...);
void TextDim(const char* format, ...);
bool Button(const char* label);
bool Selectable(const char* label, bool selected);
bool Checkbox(const char* label, bool& value);
bool SliderInt(const char* label, int& value, int min, int max);
bool SliderFloat(const char* label, float& value, float min, float max);
bool InputText(const char* label, char* buffer, uint32_t size);
void Separator();
void SameLine();
bool BeginList(const char* id, float width, float height);
void EndList();                     // always, even if BeginList was false
bool BeginMenu(const char* label);
void EndMenu();                     // only if BeginMenu was true
void PushId(int id);
void PopId();
```

`true` means clicked or changed.

```cpp
bool g_moon = false;

void Draw() {
    Ui::Checkbox("Moon jump", g_moon);
    if (Ui::Button("Full hp")) SetHp(0, HpMax(0));
}

void ModMain() {
    AddMenu("My Mod", Draw);
}
```

Menus run on the UI thread, so keep game changes small.
