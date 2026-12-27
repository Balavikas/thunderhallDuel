MODEL
- Tall, powerful build, warm brown skin, short black hair with a silver streak, close beard, uncovered face, faintly glowing teal eyes.
- Sleek charcoal combat suit with deep teal armor panels and hammered copper edges.
- Asymmetrical: one heavy armored shoulder, and a short, torn teal half-cape on the other side.
- Emblem: a copper knot of three interlocking links on his belt.
- Copper-plated gauntlets and tall charcoal boots.
- Realistic fabric, metal and lighting, so he fits beside Thor.

SHIELD
- Tall six-sided shield of dark steel with copper edges and teal light running through its seams.
- The seams brighten when he guards. Keep the gameplay hitbox the same size.

ANIMATION, EFFECTS AND SOUND
- Heroic, explosive style: shield bashes, a shoulder charge, big punches and a leaping strike.
- Keep each contact pose on its current hit frame, and match its attack height and reach.
- Hammer catch: he snatches Mjolnir from the air, slides back on one knee, then spins and hurls it. Its knotwork turns teal while he holds it.
- Transformation: green-tinted copper smoke, then his shield unfolds from the smoke plate by plate with teal sparks.
- Deep metal impacts and an original heroic drum and brass theme. No harsh, high-pitched sounds.

KEEP UNCHANGED
- The transformation trigger, the 250 damage hammer throw, its return to Thor, all timings and hitboxes, the computer opponent, and Loki's green costume.

CLEAN UP AND CHECK
- Remove the old second form's model, sounds and poses, and replace its name in the HUD, menus, code, tests and CLAUDE.md.
- Run web_parity.sh, web_weapons.mjs, web_ai.mjs and the Loki tests, if they exist. All must pass.
- In the browser with ?debug, check idle, guard, attacks, catch, throw, knockdown and transformation. Fix any clipping.