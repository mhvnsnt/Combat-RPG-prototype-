# COMBAT RPG — Wrestling Empire City

3D fast web version, playable on a phone in the browser. Built 2026-12-14 by boss order.

**Identity:** a Wrestling Empire-style mod at heart — MDickie character, city roaming,
career progression, ring matches — with systems wired in from the boss's named sources:

| Source | Live system in this build |
|---|---|
| MDickie Wrestling Empire (first) | MDickie fighter model + moves/ground/buckle/weapons data, grapple-first combat, momentum/stamina, weapons, ring + city roaming, career |
| WWE 2K (boss's own repo material style) | Entrance banner presentation, arena ring with logo mat, ropes/posts/pads |
| Urban Reign | Multi-enemy street brawls, weapon pickups, combo strings, district progression |
| Tekken | Strike strings with 3rd-hit launcher + juggle, sidestep, block, health/stamina bars |
| Skyrim | Skills improve by use (Striking/Grappling/Athletics), quest journal, dialogue choices, loot, inventory, level perks |

## Fighter Lab (new — boss priority: rigs/styles first)

`lab.html` — one default base fighter on the real WWE 2K26 175-joint skeleton
(ATLAS_VANCE), mapping bridge (`assets/fighter_mapping.json`, 175/175 joints
accounted, FiveM role equivalents included), canonical combat clips
(`assets/clips.json`), 5 differentiated fighting styles (Wrestler / Striker /
MMA / Karate / Brawler), seeded generative style layer, skeleton overlay,
FIGHT / AI vs AI / STYLES / RIG CHECK modes. Details: `FIGHTER_LAB.md`,
research: `GENERATIVE_MOCAP.md`.

P0 playtest fixes in both games: left/right movement was inverted, sidestep
was inverted, strikes had no facing assist — all fixed at the root with
soft lock-on + step-in + strike tracking. Proven numerically headless:
lab strikes 10/10, city strikes 5/5, movement signs correct, 0 errors.

## Play

Open `index.html` from any static host (GitHub Pages). Phone: left thumb stick +
A Strike / B Grapple / X context (Talk, Pick Up, Ring Match, Swing) / Y Block-Sidestep.
Desktop: WASD + J/K/L/U, drag to look.

Loop: customize fighter → talk to promoter → street brawl → loot/XP → ring match →
level up, pick perk → new district. Career saves in the browser.

## Files

- `index.html` — city/ring game (Three.js vendored)
- `lab.html` — Fighter Lab (base fighter, rig, styles)
- `assets/base_fighter.glb` — 175-joint 2K26 base (132,916 B, meshopt)
- `assets/clips.json` — canonical combat clips · `assets/fighter_mapping.json` — mapping bridge
- `assets/mdickie.glb` — boss's MDickie character (tinted variant; part-pivot procedural animation)
- `assets/moves.json`, `ground_moves.json`, `buckle_moves.json`, `weapons.json` — boss's MDickie moves/weapons data, wired into combat names and weapon damage

No KayKit. No blocky toy look — boss's standing order.
