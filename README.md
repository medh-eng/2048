# NOVA RUSH

A star-forging merge game built on the 2048 idea. Slide the board, fuse matching tiles, and climb the star ladder from a tiny Spark to the 2048 Star and past it.

Play it: open `index.html` in any browser. It's one file with no install, and it works on phones (swipe) and desktop (arrow keys / WASD).

## What's new compared to classic 2048

| Feature | What it does |
|---|---|
| **Star ladder** | Every number has a name and its own colour: Spark 2 → Ember 4 → Flare 8 → Blaze 16 → Comet 32 → Nova 64 → Pulsar 128 → Quasar 256 → Nebula 512 → Supernova 1024 → **Star 2048** → Galaxy → Cosmos → Infinity |
| **Combo multiplier** | Merge on back-to-back moves. Every 4 in a row adds ×0.5 to points (up to ×3) |
| **Fever mode** | Merges charge a meter. When it's full you get 12 moves of double points, a rainbow board, faster stars, more Wild tiles and a free power-up |
| **Wild star tiles** | A rare rainbow tile that fuses with *any* tile and doubles it |
| **Power-ups** | **Blast** removes a tile, **Swap** trades two tiles, **Rewind** undoes a move. You earn them by reaching new tiers (128+), triggering Fever, or pulling off a Mega merge (4 fusions in one move) |
| **Second chance** | When the board locks, the run doesn't end straight away: you can still use a power-up to get out |
| **3 modes** | **Classic** (endless, auto-saved), **Blitz** (90 s, merges add time), **Daily** (seeded board, same for everyone each day) |
| **Badges** | 9 achievements (Ignition, Nova, Nebula, Starforged, Unstoppable, Mega merge, Fever pitch, Wild card, Speed demon) |
| **Juice** | Particle bursts, shockwave rings, screen shake on big merges, floating score pop-ups, hype banners ("Comet!", "Triple!", "FEVER ×2"), live nebula background |
| **Music & sound** | Built-in generated cosmic synth-pop that picks up when you reach 128 and during Fever. Merge notes rise in pitch with tile size and combo. Separate music and effects buttons. Phones also vibrate. Replace any sound with your own file (shopping list in `audio/README.md`) |

## Roadmap (next ideas)

1. **5×5 "Galaxy" board** and a 3×3 "Pocket" hard mode
2. **Themes / skins**: unlock new tile sets (Indian festival colours, ocean, retro arcade) with badges
3. **Missions**: daily goals such as "Make 3 Comets" or "Trigger Fever twice"
4. **Leaderboard** for the Daily board (needs a small backend)
5. **Android app**: wrap the page with Capacitor and publish under Medhaneeka Games
6. **Music track** that speeds up during Fever

## Tech

- Plain HTML + CSS + JavaScript in one file (`index.html`)
- Tiles are DOM elements animated with CSS transforms. Background and particles are drawn on canvas
- Progress, best scores, badges and the Classic save live in the browser's localStorage
