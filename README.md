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
| **6 modes** | **Classic** 4×4 (endless), **Galaxy** 5×5 (endless, big chains), **Pocket** 3×3 (endless, hard), **Blitz** (90 s, merges add time), **Daily** (seeded board, same for everyone each day), **Weekly** (special rule each week). Endless runs auto-save |
| **Weekly challenge** | A 6th mode with a new rule every Monday, rotating: **Fours only**, **Wild week**, **No Rewind**, **Fever rush**, **Head start**. Its own best score for the week |
| **Share card** | On the end screen, **Share card** makes a picture of your final board, score and highest tile, and opens the phone's share menu (WhatsApp, Instagram…). On a computer it saves the picture |
| **Daily missions** | 3 new goals every day (e.g. "Forge a Pulsar", "Ignite Fever 3 times", "Score 1,500 in Blitz"), the same for everyone. Each one finished gives a power-up. Progress shows in the menu and under the logo |
| **Daily streak** | Play one run a day to build a streak. Each day in a row gives bonus power-ups on a 7-day track (+1, +1, +2, +2, +2, +3, +3), and day 7 also starts you with half a Fever meter. Miss a day and it starts again. Shown at the top of the menu |
| **Stats** | A Stats screen in the menu: runs, days played, current and best streak, total merges and moves, Fevers, power-ups used, Wild fusions, best combo, missions, badges, highest tile, and best score and highest tile for each mode |
| **Themes** | 8 tile colour sets: **Cosmic** (default), **Diwali** (earn 3 badges), **Ocean** (finish 3 missions), **Arcade** (earn 6 badges, square pixel-style tiles), **Holi** (play 3 days in a row, colourful powder background), **Monsoon** (1,000 merges in total, falling rain background), **Cricket Night** (ignite Fever 25 times in total, tiles with a ball seam), **Aurora** (forge the 2048 Star) |
| **Badges** | 13 achievements (Ignition, Nova, Nebula, Starforged, Unstoppable, Mega merge, Fever pitch, Wild card, Speed demon, Big Bang, Pocket rocket, Mission ace, Seven skies) |
| **Juice** | Particle bursts, shockwave rings, screen shake on big merges, floating score pop-ups, hype banners ("Comet!", "Triple!", "FEVER ×2"), live nebula background |
| **Music & sound** | Built-in generated cosmic synth-pop that picks up when you reach 128 and during Fever. Merge notes rise in pitch with tile size and combo. Separate music and effects buttons. Phones also vibrate. Replace any sound with your own file (shopping list in `audio/README.md`) |

## Install on a phone

Once the game is hosted on a web address (for example GitHub Pages: repo **Settings → Pages → Deploy from branch `main`**), open it in Chrome on Android and choose **Add to Home screen** / **Install app**. It opens full-screen with its own icon and keeps working offline. On iPhone use Safari → Share → **Add to Home Screen**.

## Done so far

- v1: star ladder, combos, Fever, Wild tiles, power-ups, Classic / Blitz / Daily, badges, juice
- v1.1: generated music that speeds up during Fever, separate music and effects buttons, custom audio file slots
- v1.2: Galaxy 5×5 and Pocket 3×3 boards, daily missions, 5 unlockable themes, 3 new badges, installable app (PWA, offline)
- v1.3: real music (menu, game, Fever) and 8 sound effects, trimmed and balanced; fixed the "New best!" tag showing on every game over
- v1.4: Stats screen, daily streak rewards, 3 new themes (Holi, Monsoon, Cricket Night), Seven skies badge
- v1.5: Weekly challenge mode, Share card picture

## Roadmap (next ideas)

1. **Leaderboard** for the Daily board (needs a small backend)
2. **Android app on Play Store**: wrap the page with Capacitor (or a Trusted Web Activity) and publish under Medhaneeka Games
3. **Google Play release**: package name `com.medhaneeka.novarush`, see the publishing guide
4. **Last 6 sound files** (swipe, bump, power-up, swap, rewind, tick): see `audio/README.md`

## Tech

- Plain HTML + CSS + JavaScript in one file (`index.html`)
- Tiles are DOM elements animated with CSS transforms. Background and particles are drawn on canvas
- Progress, best scores, stats, streak, badges, missions, theme choice and the endless-run save live in the browser's localStorage
- `manifest.webmanifest`, `sw.js` and the icons make it installable and playable offline
