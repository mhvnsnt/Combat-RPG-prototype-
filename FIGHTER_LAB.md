# FIGHTER LAB — base fighter, rig, mapping, styles

Boss priority (2026-12-14): models/rigs/skeletons/combat animations perfect FIRST.
No entrance music, no crowd, no roster until the fighter core is right. One default
base fighter (WWE 2K create-a-wrestler style) that two fighters can fight with.

## P0 playtest fixes (controls inverted, strikes sideways, can't hit anyone)

Root causes found in our pipeline, fixed at the root in BOTH games:

1. **Left/right inverted** — movement used `atan2(mx,-mz)+camYaw`; correct is
   `camYaw+atan2(-mx,-mz)`. Push up = away from camera, right = screen right.
2. **Sidestep inverted** — right vector was `(cos f,0,-sin f)`; true right is
   `(-cos f,0,sin f)`.
3. **Strikes sideways / whiffing** — strike had no facing assist and fired at
   whatever was nearest in any direction. Now: soft lock-on (face target +
   step into range, 2K/Tekken standard), strike tracking at contact, generous
   range (lab 1.95–2.45 m by style; city step-in to 2.2 m) and ~120° arc.

Proof (headless, numeric): lab movement W dz=-0.74, D dx=+0.37..0.74, A dx=-0.74,
S dz=+0.74 (camera looking -Z); strikes **10/10** connect at varied angles/ranges;
grapple connects; suplex connects (enemy 100→70.9, down). City game: movement
signs correct, strikes **5/5**. Zero console/page errors in both.

## Base fighter (measured, not guessed)

- File: `assets/base_fighter.glb` (132,916 bytes) — boss's ATLAS_VANCE_rigged,
  the only true WWE 2K26 rig in his pack. Meshopt-compressed (decoder vendored).
- **175 skin joints in = 175 out** (174 Bone objects + `vector` root node).
  Categories: core 25, fingers 48, helpers/twist/jiggle 82, face 6, prop/camera 9,
  foot-IK targets 2. Every joint accounted in `assets/fighter_mapping.json`.
- Proportions measured by FK from rest pose: hips 1.087 m, head joint 1.776 m,
  eyes 1.829 m (~1.90 m tall), shoulder→elbow 0.28 m, elbow→wrist 0.27 m,
  hip→knee 0.44 m, knee→foot 0.49 m. Forward = **+Z** (toes/eyes), left = **+X**.
- Pose fidelity measured in-engine: mean wrist/foot/head error vs canonical
  target pose **0.011 m** in stance; joint-limit violations **0** (elbow/knee
  interior angle kept 12–178°).
- Skeleton overlay toggle in-game (RIG CHECK mode) so the rig can be seen.

## Mapping bridge (boss retarget law)

Source bones keep source names (`J_Hips`, `J_Spine1`, …). Canonical roles sit in
the middle (`pelvis, spineLow, spineMid, chest, neck, head, shL/elL/haL, …`).
Clips speak canonical roles; the solver drives source bones. Never rename bones
to match clips. `assets/fighter_mapping.json` maps all 175 joints with category,
drive method, and FiveM MP-ped role equivalents (`SKEL_Pelvis`, `SKEL_L_UpperArm`,
…) so FiveM-style clips can feed the same base through the same bridge.
Helpers/twist/fingers/face are procedural (follow parents, fist curl, secondary),
exactly as commercial games treat non-mocap joints.

## Combat animations

Canonical pose clips in `assets/clips.json` (253 KB), converted from the boss's
own clip library (AKI/GEN joint-position captures): jab, hook, uppercut,
spinning heel kick, tie-up (+receiver), German suplex (+receiver), spear
(+receiver), stunner (+receiver), walk, run, guard, idle, get-up back/front,
kip-up. Axis conversion AKI (x-forward) → canonical (z-forward) done in the
converter; GEN pelvis-relative clips made absolute.
Solver: analytic two-bone IK for arms/legs with pole targets, aim-bone spine/
clavicle/neck chain, hips root placement, fist curl. Contact timing per action,
soft lock-on + step-in, hit reactions by zone (head/body/leg), knockdown,
get-up clip, KO. In-place clips + code movement (industry standard for web).

## Fighting styles — differentiation is numbers + geometry

Same base body. Style = stance geometry + guard + bounce + move set + timing/
power/range + AI tendencies. Measured table (also shown in STYLES mode):

| Style | Stance W×L | Blade | Guard | Bounce | Strike dmg/speed/range | Grapple | Combo |
|---|---|---|---|---|---|---|---|
| Wrestler | .30×.34 m | 10° | 1.38 m | .012 m @3.2 Hz | ×.85 / ×.92 / 1.95 m | ×1.35 | hook-jab-hook, suplex |
| Striker | .24×.42 m | 19° | 1.48 m | .020 m @5.2 Hz | ×1.05 / ×1.18 / 2.20 m | ×.80 | jab-hook-uppercut launcher |
| MMA | .34×.38 m | 15° | 1.44 m | .016 m @4.4 Hz | ×1.00 / ×1.05 / 2.05 m | ×1.20 | jab-hook-jab, spear takedown |
| Karate | .16×.55 m | 36° | 1.34 m | .035 m @6.4 Hz | ×.95 / ×1.30 / 2.45 m | ×.65 | jab-heelkick-jab, snap range |
| Brawler | .40×.30 m | 5° | 1.30 m | .010 m @2.6 Hz | ×1.30 / ×.82 / 2.10 m | ×1.05 | hook-hook-uppercut, stunner |

## Generative layer (implemented today)

Per-fighter seeded style generator: stance width, guard height, hip height,
strike speed/power, bounce — seeded RNG, NEW SEED button in-game. Two fighters
of the same style still differ measurably. Researched options + licenses in
`GENERATIVE_MOCAP.md` (free first, paid separated, AMASS/SMPL traps named).

## Modes

FIGHT (you vs AI) · AI vs AI · STYLES (5 stances side by side) · RIG CHECK
(skeleton overlay + numbers). Phone: joystick + A Strike / B Grapple /
X Heavy / Y Block-Sidestep. Desktop WASD + J/K/L/U, drag camera.

## Known limits (named, not buried)

- Base mesh is low-poly (2,378 verts, 22 materials) — rig is the real 2K26
  skeleton; mesh fidelity is the next upgrade, bones/proportions untouched.
- Walk/run use GEN clips blended with stance; foot-skate not yet measured
  numerically (stance feet are planted by IK targets).
- Weapon swing action exists in the action table; chair-in-hand visual not yet
  attached in Lab (city game has weapon pickups/swings).

## UFC 6 + WWE 2K26 EXPANSION (2026-12-14)

Expansion on top of both games merged — not one finisher per style.

### Source -> system -> proof
- UFC 6 Flow State -> meter builds fighting in your style (per-style kinds),
  drains against it; full = 8s perk + signature power. Proof: wrong-kind
  gain 0, grapple/clinch/takedown filled 100, perk GRAPPLE DOMINANCE active.
- UFC 6 Signature Strikes + 2K26 moveset depth -> ARSENAL table: 16 styles x
  5 signatures/finishers = 80 named moves (damage/stamina/range/timing/zone/
  state data-driven, generative seed re-weights order per fighter, every
  fighter can attempt every move). Proof: 26/26 sampled connects (3 each for
  Wrestler/Striker/MMA/Karate/Brawler, 1 each other 11 styles).
- UFC 6 Defense Styles x2 -> 8 defenses (Balanced/Sturdy/Evasive/Philly +
  Peek-a-Boo/Muay Long Guard/Sprawl Stance/Distance Guard): block factor
  .12-.55, mobility speed 2.65-4.15 m/s measured, slip on active defense,
  counter multipliers. Leg damage 60 = 41% movement slow measured.
- UFC MMA core -> OCTAGON mode: cage collision + fence pin, clinch variants
  (collar/plum/over-under/cagepin/ropes/facelock), clinch knees, double-leg
  takedown + sprawl (6/14 stuffed in test), ground ladder guard>half>side>
  north-south>mount>turtle>back>leg-entanglement, ground & pound, submission
  attempt + mash escape, scramble/stand-up, head/body/leg zones, stamina
  economy (whiffs cost extra), rounds/timer/decision, KO/sub finishes.
- 2K26 depth -> reversals (timed Y, proven triggered), payback (hp<35:
  stamina + Flow surge, once), wrestling states tie-up/waistlock/facelock/
  buckle/apron, ground holds flow from UFC ground game.
- States: 29-state graph; 26/29 exercised in one automated sweep, sprawl +
  KO + get-up proven in bout tests. Styles: 16 (Wrestler, Striker, MMA,
  Karate, Brawler, Boxing, Muay Thai, BJJ, Judo, Taekwondo, Kickboxing,
  Sambo, Capoeira, Lucha Libre, Strong Style, Shoot Wrestling).
- AI vs AI octagon (120 sim-seconds): KO finish, move variety 5 + 2,
  clinch/ground states seen, joint-limit violations 0, zero errors.
- Regression: fight-mode strikes 10/10 after slip fix (head movement is
  active defense input only), controls unchanged, boot watchdog intact.

### Template bodies — as Bannon actually organizes/labels them (2026-12-14)
Boss correction applied: no guessed WWE/Bannon labels. Inventory evidence
(exact paths, read via connector + local manifest
~/workspace/bannon-pack-manifest/assets__creation.json: assets/creation =
2,122 files / 134,410,424 B; western-heart/ 1,922 of them):
- `assets/creation/caw-templates-2k26.json` (153,055 B, mhvnsnt/Bannon):
  200 CAW template slots charIds 3000-3199, 6 body_shapes (M_ATHLETIC 92,
  M_CRUISE 32, M_POWER 27, M_GIANT 17, F_ATHLETIC 16, F_POWER 16), movesets
  verbatim 2K26 CharMoveSetDataTable, body presets body_source
  "bannon-derived" per that file's own _meta.body_provenance.
- `assets/creation/western-heart/templates/body-templates.json` (5,949 B):
  9 starter BODY templates (3 Heavyweight / 3 Cruiserweight / 3 Women's:
  super-heavyweight, powerhouse, showman, technician, highflyer, luchador,
  powerhouse-w, athletic-w, striker-w), body_type labels from the WWF No
  Mercy CAW list per file _comment, proportions (height/weight/muscle),
  skin_tone, head_shape, mb_lab morphs. `templates/meshes/*.glb`
  (2,028,340-2,099,592 B each) are MB-Lab headless bakes, AGPL-3.0 per
  `templates/README.md` — NOT in this package; proportions + skin_tone
  drive the 175-rig morph. Parent can fetch those 9 GLBs from Bannon if
  boss wants the baked meshes skinned instead.
- `assets/creation/casbodyadjustments_rows.json` (211,415 B):
  CASBodyAdjustments.jsfb decoded 2026-11-21 per `docs/2K26-BODY-MORPHS.md`
  — 8,850-row weight-adjustment matrix (30 x 59 x 10 steps, weights
  0.21-1.0), NOT geometry. `assets/creation/wwe2k26-body-morphs.json`
  (7,954 B) regions_2k26 = 12 Body_Morph regions (Arms, Arms_Lower,
  Arms_Upper, Back, Buttocks, Chest, Legs, Legs_Lower, Legs_Upper, Neck,
  Shoulders, Stomach), liveGeometry false; `body_morph_hashes.json`
  (3,081 B) region hashes do not resolve to extracted files yet.
- NOT FOUND, evidence: no decoded BodyTypeMatrixData /
  SuperstarArchetypes / CharacterAppearances values anywhere in boss
  material — those names exist only as inventoried-not-decoded entries in
  caw-templates-2k26.json _meta; zero .jsfb files in local workspace;
  Bannon/Bannon-game code search "jsfb" = 0 hits; XXXSL
  `in-game-assets/sources/wwe2k-cak/README.md` describes .jsfb payloads as
  obfuscated binary catalog, not decoded body values. No 2K26 CAS
  template body mesh in boss material.
- Lab wiring (game4): TEMPLATES = 6 caw-templates-2k26 body_shapes
  (fem/musc/fat/height verbatim) + 9 western-heart body-templates
  (proportions + skin_tone verbatim) = 15 selectable per fighter.
  Geometry is SUBSTITUTE parametric scale on the 175-joint rig with real
  parameter values; provenance per template in
  `assets/cas_template_data.json`. Bone-name count 174 named + vector
  root = 175 skin joints.

### Ground game visual fix (boss defect call 2026-12-14 18:41 CST)
Prior proof picture labeled ground/submission showed both fighters
standing — root cause: proof script mashed escapeAttempt after the
submission broke, and escapeAttempt's 45% scramble instantly stood the
defender up (teleport, no getup), then AI traded strikes before the
screenshot. State-in-code was presented as visual proof. Fixed:
- Distinct top/bottom poses per position (guard, half, side,
  north-south, mount, turtle, back, leg entanglement), bodies at mat
  level (bottom pelvis ~0.47-0.54m world vs standing ~1.14-1.19m),
  per-position top offset/facing around bottom fighter.
- 5 visible submission holds: armbar (mount/side), triangle (guard,
  bottom attacks), RNC (back/turtle), heel hook (leg entanglement),
  guillotine (half/north-south) — attacker/defender interlocked poses,
  escape mash breaks hold and defender STAYS on ground (scramble
  cooldown), tap-out finish.
- Takedown landing blend into guard; scramble/stand-up rises from mat
  (animated getup, no teleport); ground camera closer/lower.
- Proof discipline: every labeled screenshot viewed and verified bodies
  match label; numbers in proof-ground/proof_ground.json.

### Handoff / bans
- BAKER BANNED (boss, 2026-12-14 18:31 CST): Day of the Dead Baker /
  Paloma Duarte never appears in Combat RPG/Fighter Lab in any form.
  Verified: 0 matches in game4 package. Skip her file in any future hunt.
- No KayKit. No entrance/crowd/roster decoration until rigs/animations perfect.

### Real template meshes wired (game5, 2026-12-14)
Boss order: CAW/CAS template bases to start with, not substitute models.
The 9 western-heart template GLBs were fetched from Bannon
(assets/creation/western-heart/templates/meshes/) and are now the default
bodies in the Lab (player technician, enemy powerhouse); the other 7
lazy-load on selection (~1.5MB each). Menu chips label every template
honestly: 9 "REAL MESH", 6 caw-templates-2k26 shapes "SUBSTITUTE"
(parametric on the 175 rig — no mesh exists for those).
- Mesh inspection (all 9): 1 skin, 71 joints (MB-Lab rig: root/pelvis/
  spine01-03/neck/head/clavicle/upperarm/lowerarm/hand + fingers,
  thigh/calf/foot/toes + twists), 10 primitives, 18,681 verts (men) /
  19,005 (women), 5 images, 10 materials, 168 morph targets at weight 0,
  KHR_mesh_quantization + EXT_meshopt_compression, gltfpack 0.24.
  Measured heights: men 1.814-1.833m, women 1.669-1.680m;
  super-heavyweight deepest/widest torso (0.487m depth), luchador
  leanest (0.322m) — labels verified against rendered pictures.
- Bridge: canonical roles in the middle, source bone names kept on each
  body (BONE_MAPS atlas 175 <-> mblab 71 in lab.html). Pose system,
  styles, octagon, ground positions, submissions, signatures all run
  unchanged on either rig. Uniform scale only (proportions untouched).
- Phone compression: 168 zero-weight morph targets stripped from shipped
  copies (2.03-2.10MB -> 1.47-1.53MB); geometry/skinning/bones/textures
  byte-identical decoded data, pose error + bbox measurements identical
  before/after strip. Originals with all morphs remain in Bannon.
  Skin material in the bakes carries no base color; Lab applies the
  template's skin_tone from body-templates.json (lightened for lighting).
- License: MB-Lab bakes AGPL-3.0 per templates/README.md, recorded in
  CREDITS.md.
