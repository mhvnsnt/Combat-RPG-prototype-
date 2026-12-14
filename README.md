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

## Play

Open `index.html` from any static host (GitHub Pages). Phone: left thumb stick +
A Strike / B Grapple / X context (Talk, Pick Up, Ring Match, Swing) / Y Block-Sidestep.
Desktop: WASD + J/K/L/U, drag to look.

Loop: customize fighter → talk to promoter → street brawl → loot/XP → ring match →
level up, pick perk → new district. Career saves in the browser.

## Files

- `index.html` — the whole game (Three.js via CDN)
- `assets/mdickie.glb` — boss's MDickie character (tinted variant; part-pivot procedural animation)
- `assets/moves.json`, `ground_moves.json`, `buckle_moves.json`, `weapons.json` — boss's MDickie moves/weapons data, wired into combat names and weapon damage

No KayKit. No blocky toy look — boss's standing order.
