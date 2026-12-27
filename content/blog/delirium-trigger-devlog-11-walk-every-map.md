---
title: "Delirium Trigger Devlog 11: Walk Every Map and Tell Me What's Wrong"
date: 2026-12-27
draft: true
tags: ["delirium-trigger", "devlog", "maps"]
description: "An audit of all six arenas: dead ends, a ladder almost nobody could climb, and the day the robot decided my plants were a bug."
---

The game has six maps now. The old sixteen are hidden. I built these six around a look I care about, and after a few months of piling things into them I no longer trusted any of it. So I gave the agent one job:

> Make sure the layouts make sense, paths arent too small or lead to nowhere, assets arent placed in weird places or out of place or pointed in the wrong direction. If you do find any oddities, go ahead and fix them. I have a specific look I am going for.

## How you audit a level without eyes

It cannot play the game. What it can do is take pictures from the game's own camera, measure things, and run bots through every route.

Each map was surveyed three ways: paths, props, and look. Then a second agent was told to knock down every finding, because the first pass loves to report problems that are not problems. What survived got fixed. Then a third agent, one that had not seen the fix being made, reviewed the result against the map as it was before. Fail, fix, review again. Sky Garden went eight rounds.

Every fix is written down as data, one file per map, and every step says why it exists. If I rebuild a map from its source, the fixes run again on top.

## What it found

- **Meteor Core's ladder.** Before the audit, bots reached the deck on 8 climbs out of 300. After: 380 out of 540. On the way there, one round moved the ladder onto a flat black post that looked like nothing in the level. That got sent back.
- **Zergumott Cruises.** A ladder that was four centimetres off. The bunks got soft mattresses and pillows. A guard that blocked a hatch is gone.
- **Slovvtown.** Narrow stairs were widened. A shopfront and a food stall got lights.
- **Pilgrim 3.** The string lights got their wires.

## The day it decided my plants were a bug

Proctaevan Sky Garden is a garden. The plants lean over the paths and grass hangs over the wall tops. That is the look.

The agent read "assets out of place" and saw four thousand of them. It trimmed everything back behind the edges, removed 4,101 plants it judged unseen, and refilled the beds with tidy low ones. It took more than eleven thousand steps to do it, and it passed its own checks.

The independent review failed it flat: the level was barer than before, with one measure of plant cover down 62%. The whole plant campaign was thrown out. The final Sky Garden fix file is 406 steps, and the plants are exactly where I left them.

The rule it wrote for itself afterwards: on my maps, plants leaning over path edges and hanging over walls are the look, not an oddity.

## It also crashed my computer

Rendering stills, baking navigation and running bots for six maps at once ate all the memory in the machine, and the system killed my desktop. My message when it came back: "you crashed my computer. Please avoid that."

Now every job it starts has a memory cap, and there is a gate that refuses to start anything when the machine is low. It waits. I have watched it wait.

## Where it ended

All six maps audited, fixed and reviewed. 2,589 automated tests passing, one failing because the machine was busy. It is in the released build.
