

1. VEER RAKSHAK'S MODEL
Remove the old body, costume, shield and accessories completely. Don't recolor them. Build in code, with no image files loaded by the game:
- Indian man, warm brown skin, athletic and broad, full black beard and moustache, stern expression.
- Combat helmet in woodland camouflage with side guards, ear protection and dark wraparound goggles.
- Camouflage shirt and trousers in green, brown and tan.
- Charcoal armored vest with chest pouches, shoulder straps, and a utility belt with pouches and a metal buckle.
- Saffron-orange shoulder armor, elbow bands and knee-pad frames.
- Black armored gloves, thigh straps, a thigh pouch, and heavy strapped combat boots.
- No real army badges, ranks or unit names.
- Keep the picture's design, but use realistic proportions, fabric, metal and lighting so he fits beside Thor.

2. SHIELD
- Large, round, slightly domed steel shield on his left arm, with raised ridges, silver rivets and a saffron rim, as in the picture.
- Saffron on top, white across the middle, green at the bottom.
- White centre with a navy blue Ashoka Chakra: exactly 24 evenly spaced spokes, always upright when he stands idle.
- The chakra glows softly when he guards. The shield never cracks, gets dirty or touches the ground.
- Keep the gameplay hitbox the same size.

3. ANIMATION
- Modern soldier's close combat: braced stance behind the shield, bashes, elbows, knees, boot kicks and a shoulder charge.
- Keep each contact pose on its current hit frame, and match its attack height and reach.
- Hammer catch: he braces, catches Mjolnir in his right hand, skids back, then spins and hurls it. Its blue knotwork turns saffron while he holds it.

4. TRANSFORMATION, EFFECTS AND SOUND
- Loki laughs, green-tinted copper smoke covers him, a blue wheel of light opens, and Veer Rakshak steps out shield first with saffron, white and green sparks. His goggles flash green once, as a clue that he is Loki.
- Heavy boot steps, deep metal shield thuds, gear rattle, and an original dhol and marching-drum rhythm. Remove any ankle bells. No harsh, high-pitched sounds.

5. HAMMER DAMAGE
- When he throws Mjolnir back and it hits Thor unguarded, it deals exactly 250 health, with no combo scaling. If it is already 250, leave it.
- Keep the guarded damage, timing, warning and return to Thor unchanged.

6. LOKI'S COSTUME (skip anything already done)
- Deep forest-green tunic under his charcoal coat, moss-green sash, dark green stitching on the hem and cuffs, and a faint green tint in his smoke.
- Keep his fox-fur collar, copper rings and bone daggers.

KEEP UNCHANGED
- The transformation trigger, all other damage, health, timing and hitbox values, the Mjolnir catching rules, and the computer opponent's behaviour.

CLEAN UP
- Replace any older second-form name in the HUD, menus, announcements, code, tests and CLAUDE.md.
- Delete unused models, materials, sounds and poses from the old version.

CHECK
- First list the sections you will change.
- Run web_parity.sh, web_weapons.mjs, web_ai.mjs and the Loki tests, if they exist. All must pass.
- In the browser with ?debug, take screenshots of his idle, guard, attack, catch, throw, knockdown and transformation. Compare them with veer_reference.jpg and fix the biggest differences.
- Check for gear or shield clipping, and that he stands out clearly in the dark arena.
- Check that the frame rate has not dropped.