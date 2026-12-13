---
title: troubleshooting
parent: player guide
nav_order: 5
---

# troubleshooting

## logs

`UserData/Logs/<run>/console.log`, one folder per run, old ones get cleared after 4 days

grab it when reporting a bug

## common stuff

**"one or more of your mods contain a code mod"**
a mod has riivolution code patches, those can't run. turn it off

**disc not accepted**
has to be the us version, SUKE01. pal and jp won't work

**a mod isn't doing anything**
- is it on in the launcher
- check the log for `skipped`: wrong game, missing a mod it needs, or a conflict
- mods that say "needs dreamkit" need dreamkit on too

**stuttering at first**
shaders build the first time you see something, goes away after
