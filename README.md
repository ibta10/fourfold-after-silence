# AFTER THE SILENCE

**Keep quiet. Keep her close.**

A post-apocalyptic stealth survival game for the browser. You are Wren, walking north across a dead city with a nine-year-old girl named Mira, toward a radio tower on a hill. The Hollowed cannot see you. They only listen.

**Play it now:** https://after-the-silence-3tm36e-preview.freebuff.site/

Built for FOURFOLD. Deadline 31 January 2027.

---

## The story

Fourteen months ago the sound stopped. Not the world, the people. Those who made it through came back wrong: blind, patient, and hungry for noise.

Mira is sure her mother is still calling from the Relay at the top of the hill. You have ten chapters to get her there, keep her fed, and decide what to do with the truth about Project HUSH.

Four endings. Which one you get depends on what you learned, who trusted you, and which gate you left open.

## Chapters

1. The Pharmacy
2. The Underpass
3. Hearthlight
4. The Green Mile
5. The Foundry
6. The Archive
7. Quarantine Row
8. The Black Site
9. The Siege
10. The Relay

## How it plays

- **Sound is the enemy.** Sprinting, forcing a door, and breaking glass all carry. Sneak, crawl, or throw a bottle to move a group away.
- **Three kinds of Hollowed.** A slow hearer, a fast blind runner that chases a thrown bottle, and a guard that cannot be lured away.
- **Survival with teeth.** Hunger, thirst, wounds and infection. Bad water makes you sick unless you boil it. A hurt companion slows you down.
- **People, not props.** Mira and Dax each have a three-beat arc. Trust decides the ending, and trust is easy to lose.
- **Notes that add up.** Six documents across the city explain what happened. Read all six and you will see the ending coming.
- **A city that changes.** The settlement at Hearthlight grows, trades, and can be defended or abandoned.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | WASD or arrow keys | left stick (push far to run) |
| Sneak | C (hold) | SNEAK button toggles |
| Interact | E | ACT |
| Throw | F | THROW, then tap a spot |
| Mira stays or follows | Q | STAY |
| Dax hold or lure | 1 / 2 | HOLD / LURE |
| Pack | I | Pack button |
| Pause, mute | P, M | pause and speaker buttons |

## Features for players

- Three difficulties: Story, Standard, Hard.
- Quick start, chapter select, three save slots, and a journal.
- Graphics presets from Low to Very High, with reduced motion, larger text, colour-blind safe cues, and keyboard remap.
- Runs on a phone in a browser. Touch controls appear automatically.
- Fully procedural art and audio, no external assets to download.

## How it is built

Plain JavaScript, Canvas 2D and the Web Audio API. No engine, no build step, no dependencies.

```
index.html
styles.css
src/main.js      boot, screens, HUD, saves
src/game.js      simulation: player, AI, stealth, inventory, campaign
src/render.js    drawing, lighting, weather, atmosphere
src/levels.js    the ten chapters and their set-pieces
src/story.js     dialogue, notes, people, endings
src/audio.js     procedural ambience, music, footsteps
src/world.js     map, collision, pathing
src/items.js     items and crafting
src/input.js     keyboard, mouse and touch
src/config.js    tunables
src/rng.js       seeded random
```

Open `index.html` through any static server and it runs.

## Status

Playable from chapter one to all four endings. Work on performance, accessibility and bug hardening continues up to the deadline.

## Credits

Design, code, art and audio made for FOURFOLD by the AFTER THE SILENCE team. Everything is generated in code, so there is no third-party asset licence to carry.
