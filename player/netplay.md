---
title: netplay
parent: player guide
nav_order: 4
---

# netplay

up to 4 players online, p2p lockstep. needs the netplay mod on to work, obviously

## playing

1. main menu → **online**
2. one person **host game**, gets a room code
3. everyone else **join game**, pick the room
4. once everyone's in, host hits **start game**
5. the game restarts into online mode, host's save gets sent to everyone

## lag

- input delay is picked for you from the worst ping in the room
- everyone gets the same delay
- can't connect direct → goes through a relay after a few seconds of suffering

## while online

- stage warp is off
- if someone drops, you get "a communication error has occurred". kind of blanket though i will admit

## netplay.txt

in `UserData/mods/netplay`, kept across updates

| key | what |
|---|---|
| `name` | name in the lobby |
| `online_delay` | `auto` or a frame count |
| `slot` | lan/manual: your player number |
| `peers` | lan/manual: everyone's address, same order for everyone |
| `delay` | lan/manual: frames of delay, 1-30 |

`slot` + `peers` skips the lobby and connects straight up
