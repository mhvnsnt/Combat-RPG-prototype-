# Credits & licenses

- Three.js — MIT License, https://threejs.org (vendored in assets/vendor/)
- Character model + moves/weapons data — boss's own MDickie material from his repos/downloads
  (mdickie_char tinted GLB; moves/ground/buckle/weapons JSON), used per boss order 2026-12-14
- City, ring, UI, combat and RPG systems — built for this project
- Physics (knockback, gravity, collision, props) — lightweight in-game solver chosen for
  phone speed and reliable loading; Rapier was the planned pull-in and can replace it later
- No KayKit assets (banned by boss order)
- Meshopt decoder — MIT License (meshoptimizer, Arseny Kapoulkine), vendored
- Base fighter model + 175-joint skeleton — boss's ATLAS_VANCE_rigged from his
  repos (WWE 2K26 universal rig), used per boss order 2026-12-14
- Combat clips — boss's own clip library (AKI/GEN captures) converted to
  canonical pose format for this project
- Western-heart template body meshes (9: super-heavyweight, powerhouse,
  showman, technician, highflyer, luchador, powerhouse-w, athletic-w,
  striker-w) — MB-Lab bakes from boss's Bannon repo
  (assets/creation/western-heart/templates/meshes/), AGPL-3.0 per
  templates/README.md. Shipped copies have the 168 zero-weight morph
  targets stripped for phone load; baked shape/bones/textures unchanged,
  originals remain in Bannon.
