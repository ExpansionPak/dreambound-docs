---
title: Troubleshooting
parent: Player Guide
nav_order: 5
---

# Troubleshooting

## Logs

`UserData/Logs/<run>/console.log`, with one folder per run. Old ones get cleared after 4 days.

Grab it when reporting a bug.

## Common Stuff

**"One or more of your mods contain a code mod"**
A mod has Riivolution code patches, and those can't run. Turn it off.

**Disc not accepted**
Has to be the US version, SUKE01. PAL and JP won't work.

**A mod isn't doing anything**
- Is it on in the launcher?
- Check the log for `skipped`: wrong game, missing a mod it needs, or a conflict
- Mods that say "Needs Dreamkit" need Dreamkit on too

**Stuttering at first**
Shaders build the first time you see something. It goes away after.
