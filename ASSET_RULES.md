# Grimfall asset rules

One page that both the Creation Studio and the Grimfall game follow. If a rule changes, change it here (a copy lives next to the Studio as `ASSET_RULES.md`).

## The two bodies

Every character, armor piece and animation is made for one of these two files. Nothing else counts as "the standard body".

| Body | File | Height |
|---|---|---|
| Woman | `Grimfall_base_female.glb` (Studio model 00425, eyes painted) | 1.8 m |
| Man | `Grimfall_base_male.glb` (Studio model 00445, second export) | 1.8 m |

- Both use the same 52-bone skeleton with mixamorig bone names, finger bones included.
- Both carry the same 42 animations (Idle, Walk, Run, Strafe left/right, Jump, Hit, Death, Sword slash, Sword combo, Heavy chop, Spin slash, Pistol shoot, …).
- A model whose own animations come out bent or hunched can be refitted from a good model by the game (world-space refit), so it is not a reason to regenerate.

## Armor sets

Use the **armor-set export** (📦 Export for the game), never the props/weapons path.

Pieces and slots:

| Piece | Studio name | Game slot |
|---|---|---|
| Helmet | `Helmet` | Helmet |
| Shoulders | `Shoulders` | Armor |
| Chest | `Chest` | Armor |
| Leg guards / skirt | `Legs` | Armor |
| Right bracer | `Arms_R` | Gloves |
| Left bracer | `Arms_L` | Gloves |
| Boots | `Boots` | Boots |
| Shield | `Shield` (held, `Socket_Hand_L`) | Off hand |

Every worn piece must:

1. Be fitted and rigged to the body named in `set.json` (`bodyFile`), with that body's own skeleton and rest pose: the inverse bind matrices must match the body exactly.
2. Take its bone weights from the body's nearest skin.
3. Stay within **3 cm of the body's skin** (helmets, shoulders and bulky plate may stand off more, but nothing may float free).
4. Have no flat sheets, lids, planks or strips that aren't part of the armor.
5. Bracers: two separate pieces (`Arms_R`, `Arms_L`), each covering one forearm from wrist to just below the elbow, centred on that forearm.
6. Move cleanly in a T-pose and in a running pose, with nothing sticking out past the hands or feet.
7. Be the right size for its slot (H = body height): helmet at most 0.42 H tall; boots no higher than 0.75 H; shoulders at most 0.35 H tall and 0.30 H front-to-back; any other piece at most 0.35 H front-to-back. A piece over these is usually a whole little figure or a stretched model. The Studio's export warns about it (`sizeCheck` in `set.json`), and it must be remade.

Icons: each piece's icon is drawn from the **fitted** piece (the exact mesh in the zip), not the raw 3D model, so it shows only that piece.

## Weapons

- One weapon per file, standing upright, nothing else in the file.
- The game measures the grip and scales by type: sword about 0.95 m, axe 0.75–0.8 m, dagger about 0.4 m, staff about 1.7 m, repeater about 0.6 m.
- Swords: handle at the top. Axes, maces and scepters may have the handle at the bottom (the game flips them).

## Checks the game runs on every delivery

1. **Skeleton**: every piece's bones and rest pose against the body (must be an exact match).
2. **Off-skin**: the share of each piece's triangles more than 6 cm from the body's skin. Fitted chests and bracers come in at 0–5%; helmets, shoulders and bulky plate at 20–45%; a broken piece shows 50–100%.
3. **Renders**: front, back, running and sword combo on the body.
4. **Size**: the slot limits in rule 7.
