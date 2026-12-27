1. REPLACE THE SECOND FORM WITH "VEER RAKSHAK"
Remove the old body, costume, shield and emblems completely. Don't just recolor them.
- Indian man in his thirties, warm brown skin, athletic, thick black moustache, short beard, strong brows, one amber eye and one grey like Loki.
- Saffron turban with a peacock-feather brooch.
- Steel chest plates engraved with lotus patterns over a cream angarkha (a traditional wrapped coat) with gold embroidery.
- Maroon waist sash, cream dhoti-style trousers, leather and brass forearm guards, brass anklets, curled-toe leather boots.

2. REPLACE HIS SHIELD
- Eight-petal lotus outline with a raised, engraved brass rim, based on the traditional Indian dhal.
- Three horizontal bands: saffron on top, white in the middle, green at the bottom.
- A navy blue Ashoka Chakra with 24 evenly spaced spokes in the centre of the white band. It glows softly when he guards.
- It never cracks, gets dirty or touches the ground.
- Keep the gameplay hitbox the same size.

3. HIS ANIMATION, EFFECTS AND SOUND
- Restyle his poses after Kalaripayattu: low stances, high kicks, spinning strikes. Keep each contact pose on its current hit frame, and match its attack height and reach.
- If a move slams the shield into the ground, change it to a low sweeping kick with the same timing and damage.
- Transformation: green-tinted copper smoke, then a glowing blue wheel of light opens and he steps through with saffron, white and green sparks.
- While he holds Mjolnir, its blue knotwork turns saffron.
- Deep shield thuds, warm brass tones, light anklet bells, and an original dhol and tabla rhythm. No harsh, high-pitched sounds.

4. HAMMER DAMAGE
- When Veer Rakshak throws Mjolnir back and it hits Thor unguarded, it deals exactly 250 health, with no combo scaling.
- Keep the guarded damage, timing, warning and return to Thor unchanged.
- Don't change other moves that happen to deal the same damage as the old throw.

5. LOKI'S COSTUME (first form)
- Add a deep forest-green tunic under his charcoal coat, a moss-green sash replacing the rust-red one, and dark green stitching on the coat's hem and cuffs.
- Add a faint green tint to his smoke. Keep the copper embers.
- Keep his fox-fur collar, copper rings and bone daggers.
- The green must stay readable in the dark arena without glowing.
- Keep his model, animations and moves unchanged.

KEEP UNCHANGED
- The transformation trigger, and all other health, damage, timing and hitbox values
- The rules for catching Mjolnir: only when Thor throws it, and it always returns to him after the throw back
- Computer opponent behaviour

RENAME AND UPDATE
Replace the second form's old name everywhere: HUD, menus, announcements, code, tests and CLAUDE.md. Update the throw's damage in its constant, the tests and CLAUDE.md.

CHECK
- Before editing, list the sections you will change, and tell me Thor's maximum health and what percentage 250 removes.
- Run web_parity.sh, web_weapons.mjs, web_ai.mjs and the Loki tests, if they exist. All must pass.
- Compare the computer's win rates against Loki before and after, and tell me if the 250 damage makes any difficulty unfair.
- In the browser with ?debug, check both forms: idle, attacks, guard, catch, throw, knockdown and transformation. Fix any clothing or shield clipping.
- Confirm that no part of the old second form remains.