

LOKI (first form)
- Lean and quick: ash-brown braids, scarred lips, fox-fur collar, charcoal leather, copper rings, twin bone daggers.
- Fast, short-range attacks, a smoke sidestep, and a decoy that fades after one hit.

TRANSFORMATION
- Triggers once per round when Loki has lost 40% of his health (60% left). Make this a constant.
- He keeps his current health. A blow that would knock him out still does.
- End any combo, push Thor back safely, and hold both fighters for about 60 frames. Loki can't be hurt during it. Use copper smoke and cracking runes.
- Each new round starts as Loki.

BRYNGAR THE OATHWALL (second form)
- Broad and heavy: shaved head, grey forked beard, slate-blue lamellar armor, wolf pelt, and a tall oak tower shield with iron bands and a wolf-head boss.
- Slower and stronger: shield bash, shield charge, low shield slam, and a strong frontal guard that throws, sweeps and Skyrender can beat.

CATCHING MJOLNIR
- Only Bryngar can catch it, and only while it is flying after Thor throws it. He can't take it from Thor's hand or off the ground, and he can never catch Skyrender.
- Catching is a timed action with a visible wind-up and recovery. If he mistimes it, he is hit normally.
- Add a CAUGHT weapon state. Thor can't use or recall Mjolnir during it; show this on the HUD.
- Bryngar must throw it back within 180 frames. If he is knocked down first, he drops it and it returns to Thor.
- His throw has a clear warning and can be blocked, ducked or jumped.
- An unguarded hit deals exactly 150 health to Thor, with no combo scaling. A guarded hit deals 30.
- Hit, blocked or missed, Mjolnir then returns to Thor's hand.
- Reset ownership at the end of every round.

CODE RULES
- Put all fight rules in DuelSim: whole numbers only, idiv, and no Math.random, real time, Three.js or DOM between the test markers.
- MOVES_CSV must still match Moves.csv, so put the new moves in a separate browser-only table. Give each one a MOVE_POSES entry.
- Put the new numbers in LOKI and BRYNGAR constants beside HRIMGAR.
- Extend Brain for both forms. It must react with its normal delay, never read player inputs, and catch less often on easier levels.
- Build both models before the fight, so boot() compiles their shaders and nothing is allocated mid-fight.
- Send sound and effects through sim.events. Avoid sharp, high-pitched sounds.
- Add an opponent choice to the title screen.

TESTS
- Run web_parity.sh, web_weapons.mjs and web_ai.mjs. All must still pass.
- Add web_loki.mjs covering: the change at 60% health, once per round; catching only a thrown Mjolnir; exactly 150 damage unguarded and 30 guarded; Mjolnir always returning to Thor; and round resets.
- Check that throwing nonstop doesn't beat Hard against Loki.
- Check both forms in the browser with ?debug.

First show me a short plan and Thor's maximum health. Then build in this order: rules and tests, computer opponent, models and animation, sound and menus.