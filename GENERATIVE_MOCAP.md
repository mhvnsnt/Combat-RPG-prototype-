# Generative mocap / AI animation — researched options

For the Fighter Lab pipeline (Three.js phone web, 175-joint 2K26 skeleton fed
through the canonical-role mapping bridge). Free first, paid separated.
Licenses verified from official/vendor pages 2026-12-14.

## Use today (free, commercial-clean)

| Option | What | License | Cost | Feed to rig |
|---|---|---|---|---|
| Own style blending + procedural layer | Per-style parameter sets (guard, bounce, lean, amplitude, timing) over shared base moves; breathing, hit-reaction springs, twist/secondary | Own code | Free | Operates in canonical space; drives all 175 joints. **This is where style differentiation comes from — implemented in lab.html (seeded generator).** |
| CMU Mocap Database | 2,605 optical trials incl. martial arts | Free for all uses incl. commercial products; may not resell data directly | Free | BVH rotations → canonical roles. Cleanest legal corpus; already in-house. |
| Mixamo (Adobe) | Auto-rig + mocap library incl. fighting clips | Royalty-free commercial incl. games; **no raw-file redistribution, no ML training** | Free w/ Adobe ID | Mixamo skeleton → canonical. Ship inside game only, never raw in public repo. |
| MediaPipe Pose / BlazePose | Video/webcam → 33 landmarks, real-time, CPU/browser | Apache-2.0 code + model | Free | Landmarks → bone-direction solver → canonical. Capture own/reference movement cheaply. |
| Rokoko Create (cloud) | Video→motion + text-to-motion, FBX export | Generated motion commercial incl. free tier | Free Starter (30 s video/mo, unlimited text clips, 5 imports/mo); paid $10–50/mo | FBX → canonical. Only truly free commercial-clean text-to-motion today; wrestling vocabulary unproven. |
| Rokoko Blender plugin | Armature→armature retarget | Free/open (LGPL-3.0 reported) | Free | Offline cleanup lane. |
| three.js CCDIKSolver | CCD IK with joint limits | MIT | Free | Foot/hand planting, grapple locks at runtime. (Lab currently uses own analytic two-bone IK.) |

## Later / conditional

- **MMPose/RTMW** (Apache-2.0 code): whole-body keypoints, but PyTorch-heavy
  (2–4 GB+ RAM) — only if BlazePose accuracy/hands become the blocker.
- **MotionBERT** (Apache-2.0 code): 2D→3D smoother; stock checkpoints trained
  on Human3.6M/AMASS = non-commercial taint. Retrain on CMU+own captures to clear.
- **Auto-Rig Pro** (Blender): excellent remap retarget. **Paid $50** (Lite $25
  without retarget) — boss money call, only if own bridge proves insufficient.
- **closed-chain-ik-js** (Apache-2.0): grapple closed-loop solving; phone
  SharedArrayBuffer limits — evaluate after CCD baseline.

## Avoid for shipping (license traps)

- **AMASS / SMPL / SMPL-X**: Max Planck non-commercial research license;
  explicitly prohibits training networks for commercial use. Anything trained
  on it inherits the block regardless of MIT code.
- **WHAM, MDM, MoMask, HumanML3D**: MIT code but AMASS/SMPL-dependent —
  research only. Combat vocabulary weak anyway (walk/sit/wave, no grapples).
- **HY-Motion (Tencent)**: free weights but license excludes EU/UK/South Korea
  entirely and needs 24–26 GB VRAM — clashes with worldwide web game + tight VM.

## Today-stack (what the Lab runs)

1. Canonical-role retarget bridge (own code) — source names kept, roles in middle.
2. Boss's clip library (AKI/GEN captures) → canonical clips; CMU/Mixamo next pulls.
3. Style blending + seeded generative parameters + procedural layer (implemented).
4. Analytic two-bone IK + aim-bone spine (implemented); CCD for grapple locks next.
5. MediaPipe BlazePose for new captures; Rokoko free tier for text-to-motion tests.
