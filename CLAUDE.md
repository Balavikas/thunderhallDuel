# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"Thunderhall: Duel of the Nine", a side-on 1v1 3D fighter (Thor, Hrimgar and Ironvow; the player picks either side) that lives entirely in `index.html`. Three.js 0.170 comes from a CDN through the import map; every model, texture and sound is generated in code, with no asset files. The one embedded image is the favicon, a base64 PNG on line 7.

It depends on two sibling folders:
- `../ThunderhallDuel`: the Unreal Engine version. Its C++ simulation is the reference for the fight rules here, and **the tests for this page live in its `Tests/` folder**.
- `../thunderhall`: an earlier single-file arena brawler with a similar rig, materials and audio. `specs/improvegraphics.md` there is the brief for this game.

Thrown weapons, rounds, the computer opponent, Ironvow and playing with a friend exist only in the browser version.

Ironvow began as the second form of Loki, a fighter the user later had removed completely. The briefs in `specs/` for the two are therefore partly out of date; the later one wins where they differ, and nothing in them about Loki, the transformation, smoke or decoys applies any more:
1. `loki.md`: Ironvow's rules under an old name, with the old throw damage (150).
2. `cpatainindia.md`: set the 250 damage.
3. `veerRaksh.md`: a replaced look. `veer_reference.jpg` belonged to it; the game must never load that picture.
4. `captainamerica.md`: Ironvow. The user later changed his look: a round shield instead of six-sided, a blue suit, fair skin and blond hair and beard with no silver streak. He is an original hero and must not resemble any existing film, comic or game character, in his look, his emblem or how he moves.

## Commands

There is no build, lint or package manager.

```
open index.html                                 # play; file:// works, but Three.js needs internet

# Tests: Node, no browser needed. Run from this folder.
../ThunderhallDuel/Tests/web_parity.sh          # 100 random fights, page against C++; also needs a C++17 compiler
node ../ThunderhallDuel/Tests/web_weapons.mjs   # thrown weapons
node ../ThunderhallDuel/Tests/web_ai.mjs        # computer against scripted players; prints win rates
node ../ThunderhallDuel/Tests/web_ironvow.mjs   # Ironvow: rules, then win rates
node ../ThunderhallDuel/Tests/web_roster.mjs    # thrown shield, and all six pairings from both sides
node ../ThunderhallDuel/Tests/web_swap.mjs     # Thor and Ironvow exchanging weapons (M)
node ../ThunderhallDuel/Tests/web_net.mjs      # playing with a friend: two copies over a bad connection
../ThunderhallDuel/Tests/run.sh                 # the C++ rules on their own; needs a C++17 compiler
```

Each `web_*` test takes an optional path to another copy of the page (absolute for `web_parity.sh`, which changes directory). There is no filter for running a single check.

| Changed | Run |
|---|---|
| Anything between the `SIM` markers | all seven `web_*` tests |
| `DuelSim.cpp` or `Moves.csv` in the Unreal version | `run.sh` and `web_parity.sh` |
| `Brain` or `LEVELS` | `web_ai.mjs`, `web_ironvow.mjs`, `web_roster.mjs` and `web_swap.mjs` |
| `Lockstep` | `web_net.mjs`, then a real match between two browser windows |
| `ThunderBrain` | `web_roster.mjs` and `web_swap.mjs` |
| `VowBrain` or `IRONVOW` | `web_ironvow.mjs`, `web_roster.mjs` and `web_swap.mjs` |

`web_ai.mjs` is also the balance check for weapon changes: its `thrower` player only throws, and must not beat Hard. `web_ironvow.mjs` also checks players who throw only the hammer or only the axe; Hard Hrimgar is known to lose to axe-only throwing.

No test compares the Hrimgar fight with an earlier version of the page. After changing shared rules or `Brain`, save the old page with `git show HEAD:index.html`, load the marked parts of both versions as the tests do, give them the same seeded presses (all 12 button bits) and compare `f`, `weapons` and `events` every frame.

Rendering, audio and UI have no automated tests. Check them in a browser with `?debug`.

### Scripted checks with `?debug`

`index.html?debug` exposes `window.TD` (`Game`, `Duel`, `sim`, `UI`, `Input`, `CONFIG`, `ST`, `IN`, ...). Wait for `window.__ready`, then take over the loop:

```js
TD.settings.me = 'thor'; TD.settings.foe = 'ironvow';   // keys of ROSTER, never the same one twice; set before starting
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

**Test markers.** The tests cut out the text between `/*SIM-BEGIN*/` and `/*SIM-END*/`, between `/*AI-BEGIN*/` and `/*AI-END*/`, and between `/*NET-BEGIN*/` and `/*NET-END*/`, and evaluate it in Node. Keep the markers, and don't use Three.js, the DOM or helpers defined outside them (`clamp`, `lerp`, `rand`, ...) between them. The sim has its own `bound`, `sgn` and `idiv`.

**Thrown weapons.** Rules are in `moveWeapons`, `release`, `call`, `applyHit` and `breakIn`; the numbers are the constants around `WEAPONS`. A weapon's state is `HELD`, `OUT`, `FALLING`, `LYING`, `RETURNING`, `STUCK`, or (Ironvow only) `CAUGHT` or `HURLED`.
- Both: an unguarded hit from close range (`CLOSE`) sticks in the opponent, drives him back (`CLOSE_PUSH`), then returns by itself without a second hit. A rested Skyrender instead carries him along with it for `CARRY` (4 m, half its flight, whatever his weight; the user asked for this), then rests for `CARRY_WAIT`. See `ride`.
- Mjolnir (key U) is thrown at the legs (`low`), from the crouching throw poses `tl1` and `tl2`; the opponent's hurled one still flies high.
- Mjolnir otherwise drops where it hits, lies there, then returns. If a close throw is guarded it bounces off.
- Skyrender (key O; players call it the storm breaker) has `storm: true` and never drops. It cuts through him, or glances over a guard, flies on a little and turns back.
- Skyrender must always work when he is near (`STORM_NEAR`), whatever Thor is doing unless he is knocked down. `breakIn` skips the wait and cancels his current action, blows don't interrupt the throw, and it goes through a guard for half damage. `RUSHED` weakens throws made during the wait (half damage, a short shove and no ride) instead of blocking them, because otherwise throwing over and over beats every difficulty.
- Damage the user set for Thor: K 110 (standing, crouching or in the air), O 80, U 80. K's is `THOR.heavy`, not the shared move table, so the C++ version keeps its own. For balance Hrimgar has `heavy` 100 and 1400 health, and Ironvow 1150 health; the C++ Hrimgar still has 80 and 1200, so `web_parity.mjs` puts the old values back. The computer's Thor is still scaled by the level's `power`.
- The two weapons share code, so put axe-only changes behind `storm` and check that the hammer still behaves the same.

**Who fights.** Side 0 is on the left. The player is `Duel.me`: always 0, except for the friend who joined a room. Never write 0 for the player in the display. Either side can be any fighter in `ROSTER` (spec, computer, health bar, text and the controls shown on the title screen and in the pause menu). A new or changed move needs its line in `keys` there. Never assume Thor is side 0: use `sim.thor()`, `sim.vow()` (-1 if he isn't in this fight) and `look(i)`. The two sides can't be the same fighter, because `weapons`, `asked` and `disc` exist only once.

**Playing with a friend.** Thor against Ironvow only, always on equal terms (no difficulty). There is no game server: PeerJS (loaded from the CDN only when needed, with an integrity hash) introduces the two browsers through its free public service, then they talk directly.
- Both run the same fight and exchange only button presses (`Lockstep`): a press counts `delay` frames later on both sides, and a side without the other's presses waits. So the sim **and** `Duel.referee` must depend only on ticks and presses: no real time, `Math.random`, settings or `Duel.me`. `Net.check` compares checksums every 30 ticks and stops the match if they differ. Add new sim state to it.
- The host is side 0 on both screens. `Net` holds the room, toss, choice and rematch; its screen is `#war`, one `data-step` at a time. The host decides the toss and starts each match.
- `RULES` is a hash of the rules; pages with different rules refuse to play. Add new rule constants to it.
- The fight can't be paused. While a tab is hidden, the friend's packets move it on (`background()`).
- Everything from the friend is untrusted: check it in `Net.hear` and `Lockstep.take`, and never put it in HTML.

**Exchanging weapons (key M, `IN.Swap`).** Switched off at the user's request: `SWAP.on` is false, which stops the key, the computer's own exchanges, the HUD chip and the help line. The code stays, and `web_swap.mjs` switches it on to test it. When on: only when Thor fights Ironvow; either side may ask, the computer too (`TRADE`). `sim.exchange()` flips `sim.swapped`: Ironvow then has Mjolnir, Thor has the shield and keeps Skyrender. Asking again, or a new round, gives them back. It waits until both weapons are at home, whoever asked is free and the other isn't attacking or throwing.
- Never work out who has a weapon from the fighter's spec. Ask `sim.owner(k)` for Mjolnir (0) and Skyrender (1), and `sim.bearer()` for the shield; `sim.gear` is the spec with the shield's numbers.
- While exchanged, both use the shared move table and the `VOW` poses, with the weapon in the right hand (Skyrender too). Thor's U throws the shield; he can't kick it. Ironvow can't catch, and `VowBrain` hands over to `Brain.input`.
- `Duel.trade` and `FighterView.arrive` are only the picture of the weapons flying across.

**Ironvow.** The fight with Hrimgar must stay exactly as it is, so everything special hangs on optional fields of the fighter spec (`moves`, `shield`, `weight`, `catch`, `toss`, `punt`, `hurl`) that Hrimgar doesn't have.
- His moves are in `IRONVOW_CSV`, not `MOVES_CSV`; use `table(i)` for the right one. He has none in the air. `Lift` in that table makes a move a leap (his shield smash, K, and his flying kick, L): `y` stays 0, but the bottom of his hurt box rises while `leaping()`, the fifth pose in `MOVE_POSES` is the way up, and `FighterView.hang` carries the shield in both hands or on his boot. The throw buttons are his tricks: Hammer is the shield kick, or the catch while Mjolnir is on its way to him (`coming`), then the throw back; Axe is the shield throw. `sim.asked` remembers those presses for a few frames.
- His guard (`shield`) stops every swing from the front except sweeps, and shoves the attacker back. Thrown weapons get through it, the axe at half damage.
- Ironvow catches Mjolnir only while it is `OUT` (`grab`). While it is `taken(k)`, Thor can't use or call it. His throw does exactly 250 (a quarter of Thor's 1000 health), or 30 guarded, because `exact` skips the level's `power`. There is no combo scaling: `combo` only drives the hit counter and the music.
- The thrown shield is `sim.disc` (`HELD`, `OUT` or `RETURNING`; numbers in `IRONVOW.toss`). It always comes back by itself and hits at most once per throw; events call it weapon `SHIELD` (2). While it is away his guard is ordinary and his shield blows are `bare`. The throw (O, state `Toss`): he lets it hang in the air (`FighterView.hang`) and punches it away; it flies face first, and after a hit `DiscView` breaks it into its plates, which swirl home and lock together on his arm. The kick (U, state `Punt`, numbers in `IRONVOW.punt`, `disc.kicked`) works against every opponent: slower, lower and harder than the throw. It starts from a film still the user supplied (`puntW`: leaning over the low shield, free arm high, fire behind him from `fxBlaze`), and the shield flies flat, spinning and whole. The user asked for that pose, so keep it although it recalls a known character. `DiscView` lifts its way home into an arc only after it has hit, when it can't hurt anyone.
- His shield is `PlateShield`: round, radius `SHIELD_R`, made of six curved plates and a core. Keep it plain steel with the copper knot: no star, and no red and white rings. `forge(open, turn, reach)` spreads or closes them on its way home after a hit. After posing him, `FighterView` pushes the shield forward clear of his body and lifts it to `CONFIG.ironvow.clear` above the floor, so pose it roughly and let that code finish. If you add gear that sticks out in front, add a point for it to the push list there. It is display only; the hitboxes are in the sim.
- Light comes from `uGlow`: 1 on his body keeps his eyes faintly lit, and the shield's seams are dim when idle and bright when he guards. The knotwork on Mjolnir turns teal while he holds it.
- `meshRig` uses parts such as `uaR`/`uaL` when a body has them, for gear on one side only: his heavy shoulder is on the right arm. The torn half-cape on the left is `Cape`, a strip of cloth moved every frame.
- `Snd.heroic`, set in `Duel.stage()`, switches the music to his drum and brass theme.
- `sim.endRound()` gives Mjolnir back. The sim calls it on a knockout, `Duel.referee` on time.
- Entries in `sim.events` with a `kind` are not blows and have no `attacker`: skip them when counting hits. `Duel.told` turns them into sound and effects.
- On screen, `Duel.cast` holds all three bodies, built in `boot()`, and `Duel.stage()` picks the two that match `sim.spec` and sets each view's side `i`. `LOOKS` has each body's sounds and colours.
- A new body needs: a spec beside `HRIMGAR`, a `*Parts()` builder, a pose set, a `CONFIG` entry (scale and weapon trail), a `LOOKS` entry, a view in `Duel.cast`, and a `ROSTER` entry so it can be chosen. `Duel.cast` and `LOOKS` are keyed by the spec's `name`, so renaming a fighter means renaming those keys too.

**Units.** The sim uses 1/100 cm (`UNITS = 100`), the move table and `CONFIG.camera` use cm, and the scene uses metres. Multiply sim values by `M` to get metres. Move times are frames at 60 per second, and a move first hits on frame `Startup + 1`.

**Time.** `simulate(real)` accumulates real time into fixed 1/60 s steps, and views interpolate between `px`/`py` and `x`/`y` with `alpha`. During hitstop the sim holds both fighters but still buffers presses.

**Computer opponent.** `Brain.input(sim)` returns the same button bits a player would. It sees the other fighter as he was `react` frames ago and must not read the player's inputs. Randomness goes through `this.rnd` so the tests can seed it. Difficulty is in `LEVELS`. `ThunderBrain` extends it for Thor, who also throws. `VowBrain` extends it for Ironvow, and also remembers throws it has seen, so it can time a catch against someone who keeps throwing. The user wants Thor and Ironvow equal: between two computers at the same level and equal power, each wins about half. Two fields in `LEVELS`, used only against Thor, do this: `open` (Easy: Ironvow waits with his shield down) and `space` (Hard: he waits just outside the hammer's reach). It is sensitive (5 cm of `space` moves it by about 10 points), so measure again over several hundred fights after changing either fighter or his computer player.

**Match flow.** `Duel.match` is null in training. Otherwise its `phase` runs `intro`, `fight`, `after`, then the next round or `over`. `Game.state` is `boot`, `title` or `play`; pause, settings, the war room and the result are screens tracked by `UI.open`, and the fight stops while one is open, except against a friend.

**Animation.** All fighters share one `Rig` class. A pose is a flat array indexed by `PI` (pose indices, not the number); limbs use two-bone IK. Characters face +Z, so the right hand is on -X. `MOVE_POSES` maps each move name to its wind-up, contact, follow-through and end poses, and `moveKeys` places the contact pose on the first frame that can hit. A new row in the move table therefore needs a `MOVE_POSES` entry. Per-fighter variations are in `THUNDER`, `FROST` and `VOW`.

**Where numbers go.** Presentation and match settings go in `CONFIG`. Fight numbers go in the move tables, `WEAPONS`, `THOR`, `HRIMGAR`, `IRONVOW` and `STAGE`.

**Performance.** Effects are pooled, so don't allocate meshes during a fight. `boot()` draws every hidden mesh once to compile shaders before play starts. Bloom's threshold is set so that only light sources glow, never the characters.

## Gotchas

- On phones and tablets the page shows only the `#phone` note ("best on a computer") and `boot()` never gets past `window.__phone`. The user wants no way around it until there is a mobile version.
- Settings persist in `localStorage` under `thunderduel`, so changed defaults don't show in a browser that has already saved settings. The default fighters (Thor against Ironvow) are the exception: raise the `pairs` number beside `settings` to make every browser drop its saved choice once.
- Rain is audible only through `Snd.rain()`, a deliberately soft, muffled loop with its own slider (`softRain`). The original hissing rain was removed as irritating; don't bring back sharp, high-pitched noise.
- Damage numbers project with the camera, so in `?debug` runs call `TD.draw()` after `TD.step()` before judging where they appear.
- `_a` to `_h` are shared scratch vectors, and the rig helpers overwrite several of them. Don't hold a value in one across a call.
