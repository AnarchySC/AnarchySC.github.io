---
title: "Delirium Trigger Devlog 12: Light Through the Hole in the Roof"
date: 2026-12-27
draft: true
tags: ["delirium-trigger", "devlog", "lighting", "maps"]
description: "A lighting pass on six maps: sun rays that cost less than the fakes they replaced, puddles like spilt milk, and one very strange tree."
image: "blog/delirium-trigger/light-pilgrim-rays.jpg"
---

With the maps fixed (devlog 11), I asked for the fun part:

> I want dynamic and beautiful lighting and shadows and crepuscular rays and reflection and all that where it's appropriate.

"Where it's appropriate" turned out to be the hard part.

## One map first

The plan was not to do all six at once: build the shared code, prove each effect and what it costs, then do one map, show me, and only then do the rest.

The pilot was Pilgrim 3, an old settlement under a broken roof. It had fake light shafts, see-through models standing in the holes. They were replaced with 21 real rays that follow the sun.

![Pilgrim 3, before on top and after below](/blog/delirium-trigger/light-pilgrim-rays.jpg)

The surprise was the cost. Looking at the hole in the roof at 4K, a frame went from 25.5 milliseconds to 11. The real rays are cheaper than the fakes.

## Three failed reviews

Every map's lighting was checked by a second agent that did not make it. The pilot failed three reviews. Among the reasons:

- The sky glow turned every shadow brown.
- Removing the ugly white dots that lamps left on wet floors also removed the wet shine.
- A reflection in a pool came out black.
- A wet film on the street left pale patches. The reviewer called it spilt milk.

The fix for the last one was to delete it. That happened a lot. I said "lookin good" to the fourth version, and that became the recipe.

## The other five

- **Slovvtown.** The first version put a grey wash over the whole street. The one that shipped is much gentler: the street stays warm and the lanterns and signs show faintly in the wet. Rays were tried and cut. Under cage lights they read as smoke.
- **Zergumott Cruises.** A patterned light through a glass medallion flooded the room blue on low settings. On low it now uses the pattern's average colour.
- **Ammertad Commons.** Rays at dawn and dusk. Night puddles were tried and cut. They looked like smears.
- **Meteor Core.** Two moon rays on the west rim. The moonlit patch is a cheat: an asteroid sits in the way of the real moon, so a spotlight plays the part.
- **Proctaevan Sky Garden.** Three rays and a sharper sun shadow. I was asked whether I wanted the edge soft or sharp. "Sharp is good."

![Slovvtown, before on top and after below](/blog/delirium-trigger/light-slovvtown-street.jpg)

What I did not get: real street reflections. Every try looked worse than the wet shine that was already there, so the shine stayed.

## The tree

In the middle of this I found a tree generator that runs in a browser tab (TreeGen Studio, free, MIT licence) and sent the link with the note "DUDE check this out." Then: "Try making an alien tree. Something really weird."

It was weird. I said it looked dope and asked for one or two in the maps where they make sense. One went on the rubble heap behind Pilgrim 3, one in a roof bed on Ammertad Commons.

![The alien tree on Pilgrim 3](/blog/delirium-trigger/tree-pilgrim.jpg)

## The honest part

A lot of this pass is the agent making something, a second agent saying it looks bad, and the first one taking it back out. Each map's lighting is a small file layered on top of the map, so taking things out is cheap. More was cut than kept, and the maps look better for it.
