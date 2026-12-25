---
title: Netplay
parent: Player Guide
nav_order: 4
---

# Netplay

Up to 4 players online, using peer to peer lockstep. Needs the Netplay mod on to work, obviously.

## Playing

1. From the main menu, pick **Online**
2. One person picks **Host Game** and gets a room code
3. Everyone else picks **Join Game** and then the room
4. Once everyone's in, the host hits **Start Game**
5. The game restarts into online mode, and the host's save gets sent to everyone

## Good to Know

- Online is peer to peer, so players in a room can see each other's IP address. Play with people you trust
- Everyone needs the same version of the game and of Netplay
- Everyone plays with the host's mods. Missing ones are sent over and deleted afterwards

## Lag

- Input delay is picked for you from the worst ping in the room
- Everyone gets the same delay
- If you can't connect directly, it goes through a relay after a few seconds of suffering

## While Online

- If someone drops, you get "A communication error has occurred." Kind of blanket though, I will admit

## netplay.txt

In `UserData/mods/netplay`, and kept across updates.

| Key | What |
|---|---|
| `name` | Name in the lobby |
| `online_delay` | `auto` or a frame count |
| `slot` | LAN or manual: Your player number |
| `peers` | LAN or manual: Everyone's address, same order for everyone |
| `delay` | LAN or manual: Frames of delay, 1-30 |

`slot` and `peers` together skip the lobby and connect straight up.
