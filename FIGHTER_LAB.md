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

### Skin / ground camera / AI variety fixes (game6, 2026-12-14)
- GREY SKIN root cause (evidence): the 9 template GLBs' skin/generic/pupil/iris
  materials carry NO pbrMetallicRoughness block, so glTF defaults
  metallicFactor=1 — skin rendered as dark metal-grey whatever color was set.
  Skin primitive (11,290-11,380 verts) also has no TEXCOORD_0, so the albedo
  image inside the file cannot map to it. Fix in lab.html: metalness=0 on every
  template material, real skin_tone from body-templates.json at full strength
  (old code washed it 50% toward white), generic/pupil/iris given real colors,
  warm hemisphere/sun + ACES filmic tonemapping so tones keep their color.
  Proof: proof-skin-camera-ai/skin-*.png (5 templates incl. women's, viewed).
- GROUND CAMERA: smoothed broadcast camera — standing 8.2m, clinch 5.6m,
  ground 3.7m / submission 3.35m, lower target (0.58m), steeper oblique pitch
  (0.58), side angle to the bottom fighter (nearest side, smallest swing),
  camera kept inside the fence, eases in and back out on stand-up.
  camYaw (drag + movement mapping) untouched. Proof from the DEFAULT camera
  path (no camera writes in proof): cam-0..3-*.png, viewed.
- AI VARIETY: weighted full-arsenal selection (combo strikes, heavy, tieup/
  suplex/spear/stunner, clinch, takedown, all 5 signatures per state, ground
  strikes/advances/submissions/escapes) with anti-repeat novelty weighting;
  base weights from each style's ai tendencies so grapplers grapple more and
  strikers strike more. Every move logged+counted (moveCounts). Fixes found
  en route: top defender had no escape vs triangle; cooldowns decrementing
  below zero permanently disabled submissions/stand-ups (!cd gates);
  ground/clinch action timers never ticked; submission mash loop could stall
  forever (dominance-scaled progress/escape + submission cooldown);
  positional escapes (mount->half->guard) and defended advances.
  Measured AI-vs-AI octagon, 4 style pairs: distinct moves/fighter
  BEFORE 1-5 (avg 2.8, bouts 6-9s or 124s ground loop) ->
  AFTER mostly 6-12 (avg ~9.8 over 3 runs x 4 pairs), bouts finish 12-43s,
  signatures 0-3 distinct per fighter per bout. Numbers:
  proof-skin-camera-ai/ai_before.json, ai_after5_r*.json.
  Note: before-logging only counted startAction moves; after-logging counts
  clinch/ground/submission moves too, so part of the distinct-count rise is
  honest counting of moves that previously went unlogged.
- Regression: strikes 10/10, zero console/page errors, boot watchdog intact,
  REAL MESH/SUBSTITUTE labels unchanged, Baker 0 refs, no KayKit,
  joystick+A/B/X/Y and movement mapping unchanged.

### Rigs/skeletons/poses from 2K26 + UFC 6, collision complete (game6, 2026-12-14)
Boss order: "Rigs and skeletons and poses and all need to come from WWE 2k26
and UFC 6 and self collision and collision and all etc everything."
INVENTORY (exact boss material, no invented labels):
- 2K26 rig: `assets/models/ATLAS_VANCE_rigged.glb` (Bannon pack; only true
  2K26 rig, 175 joints parsed; in Lab as `assets/base_fighter.glb`) +
  `atlas_175_skeleton.json` (175 joints) + `SKELETON_FOR_DUET.md`.
- 2K26 clips: `assets/moves/2k26/clips-animit/clips-manifest.json`
  (31,521 decoded AnimIT clips indexed, WWE 2K26 v1.06, AnimIT ClipDecoder;
  clip payloads live in Bannon repo, not local pack),
  `animit-move-map.json` (8,321 named moves), `role-map.json`,
  `k26-contact-timing.json`, `clip-joint-hashes.json`.
- Lab `assets/clips.json` provenance: canonical pose clips converted from
  boss's AKI/GEN joint-position library — NOT 2K26 AnimIT data. Named plain;
  wiring AnimIT payloads needs parent fetch from Bannon repo.
- UFC 6 material in boss repos/local: NONE found (searched bannon-pack docs,
  moves tree, manifests, workspace filenames; only Lab's own proof-ufc6).
  MMA poses/systems are procedural/substitute built to UFC 6 system design,
  never claimed extracted.
RIG TRANSFER: 9 template meshes now run on the WWE 2K26 175-joint skeleton
(runtime skin-weight transfer MB-Lab 71 -> Atlas 175 via canonical roles,
source names in MBLAB_TO_ATLAS map; atlas bones placed at template bind
positions/orientations; bind pose = template body exact, screenshot
proof-collision/c-bind-super.png). boneCount reads 174 Bone objects +
'vector' joint = 175 skin joints. Pose error on transferred rig
0.089-0.128m (vs 0.060-0.082 on MB-Lab rig, 0.011 atlas body) — PARTIAL,
named. Clavicle/neck aim skipped on transferred rig (collapsed volume).
COLLISION (capsule system, window.__coll stats):
- Self: elbow/forearm/hand vs torso capsule, torso radius per template
  depth (super-heavyweight deepest). Stance penetration before->after:
  super-heavyweight .097->.074m, powerhouse .042->.032, powerhouse-w
  .078->.057 (residual = arm resting against torso volume, push-out
  limited by reach); forced tight-guard test .229->.000.
- Fighter vs fighter: body capsules (stand .58m / clinch .44 / ground
  contact offsets), separation push, penetration measured.
- Environment: cage fence radius, ring ropes bounds, mat floor.
- Strike contact: fist/foot vs head/body/leg hurt capsules, contact point
  marker + zone recorded; strikes regression 10/10.
Preserved from parallel pass: grey-skin fix (real skin tones in proof
pictures), ground camera push-in, AI move variety. Baker 0 refs, no KayKit.
Proof: proof-collision/ (skeleton175, stance x3, selfcoll before/after,
cage clinch, ground; numbers in proof run log).

### Real WWE 2K26 AnimIT clips wired (game7, 2026-12-14)
Payloads located exactly: `mhvnsnt/Bannon assets/moves/2k26/clips-animit/<HASH>.json`
(31,521 decoded clips indexed in clips-manifest.json, WWE 2K26 v1.06, AnimIT
ClipDecoder; format {ok,clip_hash,frames,fps,bones:[{hash,t,q}]}, 60fps,
+X left/-Y up/-Z forward, centimetres, q absolute local [w,x,y,z], t offsets
from rest local translation; bone hash -> joint via clip-joint-hashes.json,
FNV-1a-64 of joint name). Bannon's own loader is the BANNON_K26_COMBAT /
CLIPS2K26 brick (animitToCanonical, axis map diag(1,-1,-1)). Payloads fetched
via GitHub connector reads (18 files); files >~1MB exceed connector display
limit (German Suplex 7 pair 1.54MB each — parent browser fetch if wanted;
Exploder Suplex 3 pair used instead).
Converter: FK on atlas 175 rest skeleton with K26 axis map, canonical roles,
window-sliced at measured hand/foot/pelvis speed peaks, facing normalized to
+Z (travel direction checked), gait made in-place. Provenance per clip in
assets/clips.json `provenance` (clip hash, move name, repo path, window).
Wired replacing AKI/GEN: hook (Fury Punch 50530), uppercut + receiver
(European Uppercut 3, 50692), heelkick + receiver (Roundhouse Kick 1, 50618),
suplex + receiver (Exploder Suplex 3, 50790), stunner + receiver (Stone Cold
Stunner 1, 50598), spear + receiver (Spear 4, 42596), tieup (role-map
tie_up motion 102), walk/run (role-map locomotion), idle (groggy_idle),
getupBack (role-map getup 177), knockdown (role-map knocked_down 181).
Still AKI/GEN substitute: jab, tieupRecv, guard, getupFront, kipup.
UFC 6 poses remain procedural substitute (no UFC material in boss repos).
Proof (proof-animit/): clip pose error uppercut .052m, roundhouse .033,
tieup .047, suplex .085/recv .094, stunner .057/recv .033 (vs .089-.128
transferred-rig stance range before); stance poseErr .084-.110 (head aim now
rotation-limited on rig175 instead of skipped); joint violations 0;
strikes 10/10; clinch->takedown->guard regression; zero errors.
SELF-COLLISION residual reduced: per-template arm carriage (seed.spread from
bodyDepth) + 3-iteration push-out. Stance penetration after: super-heavyweight
.074->.017m, powerhouse .032->.004, powerhouse-w .057->.010, technician .005.
Residual on super-heavyweight = arm resting against torso volume.

## Paired moves shared-frame fix (2026-12-14, boss defect: suplex unreadable)
Root causes: converter normalized each clip to its OWN pelvis origin + independent
facing flip (pair alignment destroyed); receiver placed .55m in front same-facing;
stance-blend polluted paired poses; resolveHit knocked receiver out of the clip at
contact; fighter collision pushed roots apart mid-grapple; camera too far (8.2m).
Fix: pairs rebuilt in ONE shared frame (attacker anchor origin, one yaw so attacker
faces +Z, receiver dock offset solved at lock frame so attacker hands meet grip
target; dock offsets + provenance in assets/clips.json). Playback: both roots at
anchor, same face, phases locked, full clip pose, receiver stays in clip until pair
end, roots relocated to clip-final pelvis spots, grapple camera 4.7m side angle.
Pairs: Exploder Suplex 3, German Suplex 7 (05F95E44A08C8A1B + 50681A2CD7EAFF28,
wired as `german`, wrestler grapple + EMPIRE SUPLEX signature), Stunner, Spear,
Uppercut, Roundhouse receiver reactions. Grip distance at lock: german .104m,
stunner .127m, spear .238m, suplex .358m. Proof: proof-pairs/ (4 phases suplex +
german, viewed). Partial: thin rod artifact visible on template bodies (prop/helper
mesh, pre-existing), receiver pose error up to .196m on strike reactions.

## Quality lane 2026-12-14 (game9)
- ROD ARTIFACT FIXED: MB-Lab thumb joints are thumb01..03; transfer map sent
  thumb03 -> nonexistent J_ThumbF4, fallback J_Hips stretched thumb vertices
  to hips (thin rod through body). Map corrected thumb01..03 -> J_ThumbF1..F3.
  Proof viewed: stance/suplex/german/ground, artifact gone.
- RECEIVER POSE ERROR: root cause pelvis orientation pitch-only/skipped on
  rig175 + clavicles un-aimed; receiver shoulders/hips .3-.42m off pose
  targets. Fix: full pelvis basis alignment (right=hipL-hipR, up=chest-pelvis
  vs bind basis), rotation-limited clavicle aim, ground-reach pelvis clamp.
  Receiver ePoseErr before->after: suplex apex .115->.019, german landing
  .130->.083, uppercut .196->.008, spear .186->.084, heelkick .130->.007,
  stunner .067->.002. Stance poseErr .084-.110 -> .030-.034.
- CLIPS: getupFront = real AnimIT 140EF02EEB666075 (role-map getup motion 81,
  prone start verified), tieupRecv = real AnimIT 19A4E0BD7B645EFB (role-map
  tie_up motion 170). Still AKI/GEN substitute: jab, guard, kipup (no named
  equivalents in animit-move-map; jab candidates >1MB connector limit:
  Wind-Up Punch 2B7D03190E3C4899 1,052,946B, Gut Punch 2 36A7F80DB3AF0E69
  1,161,754B in mhvnsnt/Bannon assets/moves/2k26/clips-animit/ — parent fetch).
  UFC poses remain procedural substitute.
- Regression: strikes 10/10, pair 4-phase suplex+german, ground guard reached,
  zero console/page errors. Proof: proof-quality/.

## Real jab equivalent wired (game10, 2026-12-14)
Fetched payloads measured: Wind-Up Punch 2B7D03190E3C4899 is the RECEIVER
track (move-clip-linkage pair index 1; pelvis falls to mat f70-90) — not
usable as attacker jab. Gut Punch 2 36A7F80DB3AF0E69 is attacker (pair
index 0); its lead-left segment is a head-grab reach (render-verified), so
best straight equivalent wired as `jab` = rear-hand straight f64-93:
straightness 0.778, peak hand speed 10.39 m/s, 1.17m forward travel to gut
height, contact frame 80 = phase 0.55 matching action contact. Honest
label: real 2K26 straight punch, rear-hand/body — not a true lead jab.
Provenance in assets/clips.json.
Guard/kipup hunt evidence: animit-move-map 8,321 rows = 0 'guard' hits;
role-map = 0 guard/block/kip hits. Kip Up exists as motion 9150 (Instant
Recovery - Supine) + Elbow & Kip Up 55130, status file-known, clip_hashes
empty/unlinked — no decoded payload hash to fetch. Guard + kipup remain
AKI/GEN substitute, labeled in clips.json provenance.
Proof (proof-jab/): jab action connects (enemy HP 100->91.9), poseErr .026,
limit violations 0, strikes 10/10, suplex+german pair regression receiver
down, zero console/page errors. Ground takedown stuffed in final run
(clinch held; flaky, previously guard reached). Screenshot viewed: straight
punch extended toward opponent; template hand reads open, fist contact is
resolveHit-based.


## Contact truth + depth expansion (2026-12-14 boss playtest)
- **Contact truth P0:** grapple/paired animations play ONLY after grab connect
  (range+facing+state check, reach phase, then pair clip). Far grapple =
  reach/whiff attempt only, receiver untouched, no damage. Clinch 1.55m,
  takedown shot 2.2m, same attempt rule. Strike damage/reaction only on
  contact-range resolve; blocked = block reaction; whiff costs stamina/Flow.
  No teleport step-in (strike step max 0.32m when already near).
  Proof: grapple@3m attempt, enemy HP 100/idle; grapple@0.95m grab+pair,
  HP 100→70.9; strike@3.2m HP 100; strike@1.35m HP→91.9; blocked hook
  HP→93.7; clinch/takedown far = attempt only; strikes 10/10; zero errors.
  Proof: proof-contact/proof_contact.json + proof_menu_rev.json.
- **Menu rebuilt:** main menu = picture cards only (WWE 2K26 RING / CREATE
  FIGHTER / AI vs AI / STYLES / RIG CHECK / UFC 6 OCTAGON / WRESTLING EMPIRE /
  MOVESET). Style/branch/template/defense selectors live inside CREATE
  FIGHTER screen with back buttons. Screenshots menu-1-main/menu-2-create.
- **Moveset:** 37 moves/style x 16 = 592 entries (128 real-clip entries =
  8/style on fetched AnimIT clips; 464 substitute/procedural incl. 12 created
  attacks: elbow/knee/legkick/bodyhook/chop/headbutt/forearm/superkick/
  enzuigiri/dropkick/clothesline/spinningbackfist, distinct timing/range/dmg/zone).
  Names mined from animit-move-map.json (8,321 named) + MDickie
  moves/ground/buckle JSON (75/15/14). MOVESET card + in-fight MOVESET button.
- **Stances:** 6 modes (neutral/pressure/counter/tired/rocked/flow), manual
  cycle STANCE button/T key, auto tired/rocked/flow. Geometry/guard/bounce data.
- **Branches:** 48 (3/style, e.g. Wrestler POWERHOUSE/TECHNICAL/LUCHA,
  MMA WRESTLER-/STRIKER-/BJJ-HEAVY), selected in CREATE, change dmg/speed/
  grapple/strike multipliers.
- **Reversals:** windows per class (strike .16 base, grapple .20, signature
  .10, scaled by defender style; player Y window), reversal animation +
  REVERSAL MOMENT banner + chain counter + counter window; takedown sprawl
  and submission escape are the ground classes. Proof: strike reversal
  (attacker HP→91.95, chain 1), grapple reversal (no pair, enemy HP 100),
  sprawl triggered.
- **States:** graph 41 states; exercised tracking via exercisedStates.
- **Mod framing:** WWE 2K26 ring / UFC 6 octagon / Wrestling Empire city
  share one moveset core.
- **Parent fetch list (28 AnimIT payloads, Bannon clips-animit):**
  - Heart Punch (motion 50040, strike_stand): mhvnsnt/Bannon assets/moves/2k26/clips-animit/4CA8944EEC277640.json.json
  - Last Shot 1 (motion 33001, strike_stand): mhvnsnt/Bannon assets/moves/2k26/clips-animit/1AE2C16D2F27D984.json.json
  - W.M.D (motion 50379, strike_stand): mhvnsnt/Bannon assets/moves/2k26/clips-animit/F166E304A3D8F908.json.json
  - Slapjack (motion 50788, strike_stand): mhvnsnt/Bannon assets/moves/2k26/clips-animit/DBAB25B0200E34C4.json.json
  - 1916 (motion 50749, grapple_front): mhvnsnt/Bannon assets/moves/2k26/clips-animit/A2CB6B7EE3A1BDBF.json.json
  - F-5 1 (motion 50794, grapple_front): mhvnsnt/Bannon assets/moves/2k26/clips-animit/277F8C2B64728629.json.json
  - KO 1 (motion 50601, grapple_front): mhvnsnt/Bannon assets/moves/2k26/clips-animit/5DEA08B7CF01BB07.json.json
  - KTFO (motion 50983, grapple_front): mhvnsnt/Bannon assets/moves/2k26/clips-animit/97408759413911FF.json.json
  - 401k (motion 50525, grapple_front): mhvnsnt/Bannon assets/moves/2k26/clips-animit/6F7CE1500FFF862F.json.json
  - ATL (motion 50193, grapple_front): mhvnsnt/Bannon assets/moves/2k26/clips-animit/3E8261E91B030D96.json.json
  - Prawn Hold (motion 50801, ground): mhvnsnt/Bannon assets/moves/2k26/clips-animit/163DB61FE0D29DE0.json.json
  - Rolling Pin (motion 50522, ground): mhvnsnt/Bannon assets/moves/2k26/clips-animit/97D8E0AB263F271E.json.json
  - Steam Roller (motion 18165, ground): mhvnsnt/Bannon assets/moves/2k26/clips-animit/A9A7C40D26CEACD2.json.json
  - 619 (motion 33044, corner): mhvnsnt/Bannon assets/moves/2k26/clips-animit/6E521C9D35E1A773.json.json
  - Snap DDT (motion 50169, corner): mhvnsnt/Bannon assets/moves/2k26/clips-animit/C6D001E7E029723B.json.json
  - Book End (motion 50354, corner): mhvnsnt/Bannon assets/moves/2k26/clips-animit/6A6B30C10837C212.json.json
  - Repeating Low Kick (motion 50449, rope): mhvnsnt/Bannon assets/moves/2k26/clips-animit/9BAA413880789C42.json.json
  - Pop-Up Penalty Kick (motion 50090, rope): mhvnsnt/Bannon assets/moves/2k26/clips-animit/8AD5050C4CEFB223.json.json
  - Spanish Fly (motion 50346, dive): mhvnsnt/Bannon assets/moves/2k26/clips-animit/0AC9361785DC3F32.json.json
  - Corkscrew Enzuigiri (motion 42684, dive): mhvnsnt/Bannon assets/moves/2k26/clips-animit/1145EF05ED012022.json.json
  - 2K26 Spear 11 (motion 42552, strike_run): mhvnsnt/Bannon assets/moves/2k26/clips-animit/6C5DB425E1B121D4.json.json
  - Brogue Kick 2 (motion 42616, strike_run): mhvnsnt/Bannon assets/moves/2k26/clips-animit/1B787CCD8031015F.json.json
  - Clothesline 14 (motion 42556, strike_run): mhvnsnt/Bannon assets/moves/2k26/clips-animit/1A77237F614677D2.json.json
  - Calf Kick 2 (motion 42626, strike_run): mhvnsnt/Bannon assets/moves/2k26/clips-animit/43ABB52B13C17E78.json.json
  - 2K26 Suplex 9 (motion 15421, carry): mhvnsnt/Bannon assets/moves/2k26/clips-animit/25CF23FE3C614786.json.json
  - Roode Bomb (motion 50952, carry): mhvnsnt/Bannon assets/moves/2k26/clips-animit/31BD33A3474F2B92.json.json
  - Fighting Spirit Comeback (motion 42560, taunt): mhvnsnt/Bannon assets/moves/2k26/clips-animit/5FCFE5708653EE4B.json.json
  - Never Wake Up (motion 50185, taunt): mhvnsnt/Bannon assets/moves/2k26/clips-animit/571FC8F5C8880446.json.json

## Catalog payloads wired (2026-12-14, game12)
- All 28 fetched AnimIT payloads converted (animit/build_catalog.py, peak-limb
  -speed window slicing, provenance per clip in assets/clips.json) and wired
  as mv_* ACTIONS. Moveset catalog slots (strike-mid, strike-running,
  grapple-front, corner, rope, taunt, ground-move, grapple-carry, dive) now
  play the real catalog clip; 3 created-strike slots/style replaced by
  ground/carry/dive catalog slots (perStyle stays 37).
- **Counts: 128 real / 464 substitute -> 282 real / 310 substitute of 592**
  (movesetStats, proof-catalog/proof_catalog.json). Signature overrides:
  wrestler F-5, lucha 619 + Spanish Fly, strongstyle Brogue Kick, striker
  W.M.D, brawler KTFO, karate Corkscrew Enzuigiri, mma Spear 11, judo 1916,
  kickboxing Repeating Low Kick.
- **PARTIAL, named:** trajectory measurement shows 16 of 28 payloads are
  RECEIVER tracks (Heart Punch, Last Shot, Slapjack, F-5, KO, 401k, Prawn
  Hold, Rolling Pin, Snap DDT, Book End, Pop-Up Penalty Kick, Brogue Kick,
  Clothesline 14, Calf Kick, Suplex 9, Roode Bomb): receiver animation is the real move, attacker side reuses the
  closest real grapple/strike clip. 12 payloads are attacker tracks and play
  directly. F-5 fetched segment is the pin/cover phase; main lift segment
  pair (279A9C2B64896911 + DC5808345762CC42, 488f, ~1.7MB each) exceeds
  connector display limit — parent browser fetch list for true F-5 pair.
- Contact truth preserved: catalog grapples are grapple:true (grab connect
  first, far = reach/whiff only). Proof: F-5/619/Spanish Fly/Brogue connect
  (enemy HP 100->54.8/76.9/65.7/63.8), grapple whiff@3m attempt only HP 100,
  suplex connect pair, strike whiff HP 100 / connect HP 89.6, strikes 10/10,
  zero console/page errors. Screenshots proof-catalog/cat-*.png viewed.

## Contextual move system + true F-5 pair (2026-12-14, game13)
Boss correction: "619 never happens anywhere but towards the perimeters of
the ring by springboarding by grabbing the ropes... no one does a 619 in the
middle of the ring while the opponent is laying flat on the ground."
- **Every action has a required context, enforced in startAction (player+AI):**
  center / ropes-draped / corner / top-rope / apron / ground-down /
  ground-top / clinch / cage / running / back-turned / groggy / self-groggy.
  Wrong context = move does not happen, no stamina spent, toast names the
  setup needed. Audit: 153 actions, 0 unassigned (center 31, groggy 75,
  clinch 12, ground-top 9, running 7, ground-down 6, corner 3,
  ropes-draped 3, top-rope 2, apron 2, back-turned 1, cage 1, self-groggy 1).
- **Catalog audit fixes:** 619 ropes-draped only (was corner/anywhere);
  Spanish Fly top-rope/cornered only; Snap DDT + Book End center standing
  (were mislabeled corner); Repeating Low Kick + Corkscrew Enzuigiri center
  standing (were rope/dive); Pop-Up Penalty Kick + Never Wake Up ground-down;
  Prawn Hold/Rolling Pin/Steam Roller ground-down; Spear 11/Brogue/
  Clothesline 14/Calf Kick running; Last Shot/KO 1/F-5 groggy-or-Flow;
  Fighting Spirit self-groggy comeback (no opponent damage).
- **Setup states:** hold toward ropes/corner + B grapple = IRISH WHIP ->
  opponent DRAPED on middle rope (chest on rope, head/arms outside, 7s) or
  CORNERED in buckles (6s); groggy = rocked or HP<38 (sway pose, finishers
  unlocked). Draped/cornered fighters cannot act; timer fights free.
- **619 sequence:** run to ropes beside draped opponent, grab ropes, body
  swings horizontal, legs through the ropes into him, he falls back into
  ring. Corner variant = tiger feint. Center-ring vs downed: IMPOSSIBLE
  (proof: started=false, HP 100; button does ground move instead).
- **Spanish Fly sequence:** opponent seated on top buckle, attacker climbs,
  both flip to mat. Top-rope dive vs downed near corner; corner splash vs
  cornered; rope choke vs draped (non-lucha); running clothesline/spear;
  German only from behind; finishers need groggy opponent or Flow State
  (signature button falls back to contextual/heavy move, never wrong move).
- **Contextual prompt pill** in HUD names the move for the current context
  ("B/X: 619 — opponent draped on ropes!", "X: FINISHER — he is groggy!").
  AI obeys context truth and whips/punishes setups.
- **True F-5 pair wired:** main lift segment 279A9C2B64896911 (attacker) +
  DC5808345762CC42 (receiver, pelvis 1.83m on shoulders, spun down, land
  frame 224) converted shared-frame (window 60-260, lock 105, dock offset
  [.267,0,-1.299]), replacing pin-phase substitute 277F8C2B64728629 +
  suplex attacker clip. Contact phase .82 = landing. Context groggy-or-Flow,
  grab-connect gated (far = attempt whiff only).
- **Moveset counts:** perStyle 37, total 592; real 282 -> 236, substitute
  310 -> 356. Drop is honest: corner/ropes/dive slots were counting
  mis-contexted catalog clips as real for every style; now corner splash /
  rope choke / top dive are created substitutes except lucha 619/Spanish Fly
  real. Catalog clips themselves unchanged except F-5 pair (53 clips).
- **PARTIAL, named:** apron/outside is perimeter context only (no separate
  outside-floor play zone yet); Spanish Fly receiver flip pose is lying-pose
  blend (no receiver AnimIT track wired); 619 swing pose is created
  (clip mv_m619 still the catalog payload, sequence staging is ours);
  ground-pin moves use pair clips vs downed opponent, no pin-count system.
