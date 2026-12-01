# Nova Rush audio files

**Status (1 Dec 2026):** in the game: music-menu, music-game, music-fever, merge, big-merge, blast, fever, badge, win, game-over, click. All were trimmed so they start instantly, long tails were cut with a short fade (merge 0.6 s, badge 1.4 s, win 5.9 s), effects were levelled to the same loudness (merge was very quiet), and the music was loudness-matched and re-encoded at 128 kbps (half the size). Still missing (built-in sound plays instead): swipe, bump, power-up, swap, rewind, tick.

Put the files in this folder with **exactly these names**. The game picks up each file it finds. Anything missing falls back to the built-in sound, so you can add them one at a time.

Format: **.mp3**, 44.1 kHz. Trim the silence at the start of each sound effect. Write down the Pixabay page link for every file you use (in the "Source" column) so you have a licence record.

## Music (loops)

| File | What it should sound like | Pixabay search terms | Source |
|---|---|---|---|
| `music-menu.mp3` | Dreamy space ambient, 80–90 BPM, no vocals, loops cleanly | "space ambient", "dreamy cosmic", "chill synth pad" | |
| `music-game.mp3` | Main track. Bright, happy synth-pop / light chiptune, 110–120 BPM, no vocals, loops cleanly. 2–3 min. **Most important file** | "happy synth pop", "upbeat puzzle game", "cosmic arcade", "positive electronic loop" | |
| `music-fever.mp3` *(optional)* | Plays during Fever. Faster, hyped, EDM feel, 125–135 BPM | "energetic edm loop", "hype electronic", "power up music" | |

## Sound effects

| File | When it plays | What to look for | Pixabay search terms |
|---|---|---|---|
| `swipe.mp3` | Every move | Soft, short whoosh (quiet) | "soft whoosh", "swipe" |
| `merge.mp3` | Tiles merge (the game raises its pitch as tiles grow) | Pleasant "pop" or "bloop" **with a clear musical note** | "bubble pop", "bloop", "pop musical" |
| `big-merge.mp3` | Merges of 256 and up | Deeper boom + sparkle | "magic impact", "boom sparkle" |
| `bump.mp3` | Move blocked | Soft dull thud | "soft thud", "bump" |
| `fever.mp3` | Fever starts | Hype riser / power-up surge, 1–2 s | "power up riser", "level up whoosh", "energy rise" |
| `power-up.mp3` | Power-up earned | Item collect chime | "item pickup", "collect chime" |
| `blast.mp3` | Blast power used | Small explosion with sparkle | "small explosion", "magic blast" |
| `swap.mp3` | Swap power used | Double swoosh | "swap whoosh" |
| `rewind.mp3` | Rewind used | Tape rewind / reverse whoosh | "rewind", "reverse whoosh" |
| `badge.mp3` | Badge unlocked | Achievement ding | "achievement", "success ding" |
| `win.mp3` | You forge the 2048 Star | Big victory fanfare, 2–4 s | "victory fanfare", "win celebration" |
| `game-over.mp3` | Run ends | Soft descending tune | "game over" |
| `tick.mp3` | Last 10 s of Blitz | Clock tick | "clock tick" |
| `click.mp3` | Menu buttons | Clean UI click | "button click" |

## If you generate music with Gemini (or another music AI)

- **Menu:** "Dreamy cosmic ambient, 86 BPM, soft pads and twinkling bells, no vocals, seamless loop, peaceful outer-space mood"
- **Game:** "Bright upbeat synth-pop for a casual mobile puzzle game, 115 BPM, bouncy bass, sparkly arpeggios, happy melody, no vocals, seamless loop"
- **Fever:** "High-energy EDM for a game bonus mode, 128 BPM, big build and drop feel, euphoric synths, no vocals, seamless loop"

Note: files only load when the game runs from a web address (GitHub Pages, for example), not when you double-click `index.html` from your computer.
