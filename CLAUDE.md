# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"Thunderhall: Duel of the Nine", a side-on 1v1 3D fighter (Thor against Hrimgar) that lives entirely in `index.html`. Three.js 0.170 comes from a CDN through the import map; every model, texture and sound is generated in code, with no asset files.

It depends on two sibling folders:
- `../ThunderhallDuel`: the Unreal Engine version. Its C++ simulation is the reference for the fight rules here, and **the tests for this page live in its `Tests/` folder**.
- `../thunderhall`: an earlier single-file arena brawler with a similar rig, materials and audio. `specs/improvegraphics.md` there is the brief for this game.

Thrown weapons, rounds and the computer opponent exist only in the browser version.

## Commands

There is no build, lint or package manager.

```
open index.html                                 # play; file:// works, but Three.js needs internet

# Tests: Node, no browser needed. Run from this folder.
../ThunderhallDuel/Tests/web_parity.sh          # 100 random fights, page against C++; also needs a C++17 compiler
node ../ThunderhallDuel/Tests/web_weapons.mjs   # thrown weapons
node ../ThunderhallDuel/Tests/web_ai.mjs        # computer against scripted players; prints win rates
```

Each test takes an optional path to another copy of the page (absolute for `web_parity.sh`, which changes directory). There is no filter for running a single check.

| Changed | Run |
|---|---|
| Anything between the `SIM` markers | all three |
| `Brain` or `LEVELS` | `web_ai.mjs` |

Rendering, audio and UI have no automated tests. Check them in a browser with `?debug`.

### Scripted checks with `?debug`

`index.html?debug` exposes `window.TD` (`Game`, `Duel`, `sim`, `UI`, `Input`, `CONFIG`, `ST`, `IN`, ...). Wait for `window.__ready`, then take over the loop:

```js
document.getElementById('btrain').click();   // training; 'bfight' starts a match
TD.Game.manual = true;                       // stops the real-time loop
TD.Input.tapped |= TD.IN.Heavy;              // press for one step; Input.held takes key codes such as 'KeyD'
TD.step(20);                                 // simulate 20 frames without drawing
TD.draw();                                   // update the HUD and render, e.g. before a screenshot
```

In training, keys 1 to 5 and 0 show hitboxes, change the dummy, freeze, advance one frame, slow down and reset.

## Architecture

The game is one ES module split by banner comments: config, fight rules, computer opponent, renderer and materials, arena, rig, effects, audio, key poses, fighter views, controls, the fight loop, screens, boot. Everything shares module scope, so a `const` used at load time must be defined above its use.

**Rules and display are separate.** `DuelSim` owns all fight state and advances it with `step(in0, in1)`, where each input is a bitmask of `IN` flags. The display reads `sim` and never changes it. `Duel.step()` connects them: it gathers inputs, steps the sim, runs the match referee, then turns `sim.events` and state changes into sound and effects. New feedback belongs there, not in the sim.

**The sim is a deterministic port of `../ThunderhallDuel/Source/ThunderhallDuel/Sim/DuelSim.cpp`.**
- Whole numbers only: use `idiv` for division, and no `Math.random` or real time.
- `MOVES_CSV` must match `../ThunderhallDuel/Data/Moves.csv`. Change shared rules or moves in both versions.
- Parity runs without the throw buttons, rounds or `stage.power`, so it can't catch mistakes there. Browser-only rules must leave the shared behaviour unchanged when they are unused.

**Test markers.** The tests cut out the text between `/*SIM-BEGIN*/` and `/*SIM-END*/`, and between `/*AI-BEGIN*/` and `/*AI-END*/`, and evaluate it in Node. Keep the markers, and don't use Three.js, the DOM or helpers defined outside them (`clamp`, `lerp`, `rand`, ...) between them. The sim has its own `bound`, `sgn` and `idiv`.

**Units.** The sim uses 1/100 cm (`UNITS = 100`), the move table and `CONFIG.camera` use cm, and the scene uses metres. Multiply sim values by `M` to get metres. Move times are frames at 60 per second, and a move first hits on frame `Startup + 1`.

**Time.** `simulate(real)` accumulates real time into fixed 1/60 s steps, and views interpolate between `px`/`py` and `x`/`y` with `alpha`. During hitstop the sim holds both fighters but still buffers presses.

**Computer opponent.** `Brain.input(sim)` returns the same button bits a player would. It sees Thor as he was `react` frames ago and must not read the player's inputs. Randomness goes through `this.rnd` so the tests can seed it. Difficulty is in `LEVELS`.

**Match flow.** `Duel.match` is null in training. Otherwise its `phase` runs `intro`, `fight`, `after`, then the next round or `over`. `Game.state` is `boot`, `title` or `play`; pause, settings and the result are screens tracked by `UI.open`, and the fight stops while one is open.

**Animation.** Both fighters share one `Rig`. A pose is a flat array indexed by `PI` (pose indices, not the number); limbs use two-bone IK. Characters face +Z, so the right hand is on -X. `MOVE_POSES` maps each move name to its wind-up, contact, follow-through and end poses, and `moveKeys` places the contact pose on the first frame that can hit. A new row in the move table therefore needs a `MOVE_POSES` entry. Per-fighter variations are in `THUNDER` and `FROST`.

**Where numbers go.** Presentation and match settings go in `CONFIG`. Fight numbers go in the move table, `WEAPONS`, `THOR`, `HRIMGAR` and `STAGE`.

**Performance.** Effects are pooled, so don't allocate meshes during a fight. `boot()` draws every hidden mesh once to compile shaders before play starts. Bloom's threshold is set so that only light sources glow, never the characters.

## Gotchas

- Settings persist in `localStorage` under `thunderduel`, so changed defaults don't show in a browser that has already saved settings.
- `_a` to `_h` are shared scratch vectors, and the rig helpers overwrite several of them. Don't hold a value in one across a call.
