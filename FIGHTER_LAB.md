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

### CAW/CAS template bases — SUBSTITUTE, named plain
Boss material hunted: local workspace/downloads + Bannon/Bannon-game/XXXSL
via connector reads. Found: mhvnsnt/Bannon `assets/creation/caw-templates-2k26.json`
— 200 CAW template slots (charIds 3000-3199), 6 body shapes
(M_ATHLETIC 92, M_CRUISE 32, M_POWER 27, M_GIANT 17, F_ATHLETIC 16,
F_POWER 16), moveset presets verbatim 2K26, BUT body presets are
"bannon-derived" in that file and the real 2K26 body-template tables
(CAS/BodyTypeMatrixData.jsfb, CAS/Defaults/Male|FemaleSuperstarArchetypes.jsfb,
Male|FemaleCharacterAppearances.jsfb) are inventoried, not decoded. No CAW/CAS
template body mesh exists in boss material. Therefore Lab templates are a
SUBSTITUTE parametric morph system using those exact 6 shapes/values
(fem/musc/fat/height) on the 175-joint rig, selectable per fighter in menu.
Measured heights 1.71-2.24m, widths 1.07-1.32, joint-limit violations 0,
pose error .019-.062m by template. Swap is drop-in when real template
bodies are decoded/fetched: parent fetch list = Bannon assets/creation/
caw-templates-2k26.json (already read), wwe2k26-body-morphs.json,
casbodyadjustments_rows.json; real body tables above need decode lane.
Bone-name count reads 174 named bones + vector root = 175 skin joints.

### Handoff / bans
- BAKER BANNED (boss, 2026-12-14 18:31 CST): Day of the Dead Baker /
  Paloma Duarte never appears in Combat RPG/Fighter Lab in any form.
  Verified: 0 matches in game3 package. Skip her file in any future hunt.
- No KayKit. No entrance/crowd/roster decoration until rigs/animations perfect.
