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
| **5 modes** | **Classic** 4×4 (endless), **Galaxy** 5×5 (endless, big chains), **Pocket** 3×3 (endless, hard), **Blitz** (90 s, merges add time), **Daily** (seeded board, same for everyone each day). Endless runs auto-save |
| **Daily missions** | 3 new goals every day (e.g. "Forge a Pulsar", "Ignite Fever 3 times", "Score 1,500 in Blitz"), the same for everyone. Each one finished gives a power-up. Progress shows in the menu and under the logo |
| **Themes** | 5 tile colour sets: **Cosmic** (default), **Diwali** (earn 3 badges), **Ocean** (finish 3 missions), **Arcade** (earn 6 badges, square pixel-style tiles), **Aurora** (forge the 2048 Star) |
| **Badges** | 12 achievements (Ignition, Nova, Nebula, Starforged, Unstoppable, Mega merge, Fever pitch, Wild card, Speed demon, Big Bang, Pocket rocket, Mission ace) |
| **Juice** | Particle bursts, shockwave rings, screen shake on big merges, floating score pop-ups, hype banners ("Comet!", "Triple!", "FEVER ×2"), live nebula background |
| **Music & sound** | Built-in generated cosmic synth-pop that picks up when you reach 128 and during Fever. Merge notes rise in pitch with tile size and combo. Separate music and effects buttons. Phones also vibrate. Replace any sound with your own file (shopping list in `audio/README.md`) |

## Install on a phone

Once the game is hosted on a web address (for example GitHub Pages: repo **Settings → Pages → Deploy from branch `main`**), open it in Chrome on Android and choose **Add to Home screen** / **Install app**. It opens full-screen with its own icon and keeps working offline. On iPhone use Safari → Share → **Add to Home Screen**.

## Done so far

- v1: star ladder, combos, Fever, Wild tiles, power-ups, Classic / Blitz / Daily, badges, juice
- v1.1: generated music that speeds up during Fever, separate music and effects buttons, custom audio file slots
- v1.2: Galaxy 5×5 and Pocket 3×3 boards, daily missions, 5 unlockable themes, 3 new badges, installable app (PWA, offline)
- v1.3: real music (menu, game, Fever) and 8 sound effects, trimmed and balanced; fixed the "New best!" tag showing on every game over

## Roadmap (next ideas)

1. **Leaderboard** for the Daily board (needs a small backend)
2. **Android app on Play Store**: wrap the page with Capacitor (or a Trusted Web Activity) and publish under Medhaneeka Games
3. **Stats screen**: total merges, highest tile per mode, Fever count, streak of days played
4. **Daily streak rewards**: play several days in a row for bonus power-ups
5. **More themes**: Holi, monsoon, cricket night

## Tech

- Plain HTML + CSS + JavaScript in one file (`index.html`)
- Tiles are DOM elements animated with CSS transforms. Background and particles are drawn on canvas
- Progress, best scores, badges, missions, theme choice and the endless-run save live in the browser's localStorage
- `manifest.webmanifest`, `sw.js` and the icons make it installable and playable offline
