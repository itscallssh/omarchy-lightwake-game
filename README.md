# Lightwake

**A neon rider duel for [Omarchy](https://omarchy.org)'s Game Vibes.** You and three rival riders
race across a glowing arena, each leaving a tall wall of light behind you. Box them in. Never touch
a wall yourself. Last rider moving takes the round, first to five takes the match.

<!-- GIF: a 10-second clip of a round in a dark theme goes here (record with `omarchy agent look page` or a screen recorder). -->

One `index.html`, three.js from Game Vibes, no network, no image or sound files: every shape, shader,
spark and note is generated in code. It takes its colours from your Omarchy theme, light or dark.

## Install

```bash
omarchy games vibes install https://github.com/itscallssh/omarchy-lightwake-game
```

or from the Omarchy menu: **Install › Gaming › Game Vibes**, then paste the repository address.
It installs as `lightwake` in `~/Games/vibes/` and opens in Game Vibes (**Super + Space › Game Vibes**).
Update it later with `omarchy games vibes update`; remove it with `omarchy games vibes remove lightwake`.

## How to play

| Key | What it does |
|---|---|
| **← →** or **A D** | Turn left or right (chase camera) |
| **Arrows** or **W A S D** | Ride north, east, south or west (overview camera) |
| **Space** (hold) | Boost, while the meter lasts |
| **C** | Switch between the chase camera and the overview |
| **← →** (title or end screen) | Difficulty: **CHILL**, **STANDARD** or **FIERCE** (saved) |
| **Space** (after you crash) | Fast-forward the rest of the round |
| **Space** (between rounds) | Straight on to the next round |
| **Esc** or **P** | Pause and resume. On the title or end screen: back to Game Vibes |
| **Q** (paused) | Back to Game Vibes |
| **M** | Sound on or off |
| **?** | All controls |

- **The round.** Every rider leaves a wall. Hitting any wall, the arena's edge or another rider ends
  your round. The last rider still moving scores a point. If the last riders crash on the same step
  (a head-on, say), nobody scores.
- **Grind.** Ride in the lane right beside any wall and sparks fly: the boost meter fills. One lane
  further out fills it more slowly; the arena's own edge fills it at half rate. It is the risk that pays.
- **Close calls.** Swerve away from a wall at the last moment, brush past a rival, or watch one crash
  right beside you: time slows for a heartbeat and you get a little boost back.
- **Walls fade.** A crashed rider's wall dissolves after a second, and the space it held is open again.
- **Overdrive.** After 40 seconds every rider slowly speeds up. A round still going at 2:30 is a draw.
- **Streak.** Your score is your run of match wins in a row; the best one is kept.

### Turning, and staying alive

- **Turns are near instant.** A turn pressed in the first part of a cell takes at the centre you just
  passed, so a turn never waits more than about half a cell (under 50 ms at full speed). The model and
  the camera ease through the corner instead of snapping.
- **See before you commit.** Chevrons on the floor show the next cells ahead and, the moment you press
  a turn, the lane it opens. They redden as a wall comes close, and a red bar marks where you would
  meet it; the screen edge warms red too. Arrows at the screen edge (chase camera) point at a rival
  closing on your lane from the side.
- **The chase camera turns with you.** It swings to a new heading fast and starts leaning toward a
  turn the instant you press it, so the road you are turning onto is on screen before you are on it.
- **Last-moment dodge.** Ride nose-first into a wall and you brace against it for a moment (sparks, a
  scrape, "TURN!") instead of crashing. Turn into open space and you are saved, and it counts as a
  close call. A turn into another wall is skipped, so a quick second press the other way still counts.
  Only a nose-to-nose head-on is never dodged. The brace is longest on CHILL, shortest on FIERCE.
- **Rivals have manners.** A rival never cuts into your lane right in front of you (within three cells
  on CHILL, one on the sharpest setting), and before it cuts across your lane further out it glows and
  wears a pulsing halo for a moment first.

### Difficulty

**CHILL** rivals slip more, hunt you less, look less far ahead (and box themselves in), never boost to
cut you off, and you get the longest brace with a beat of slow motion. **STANDARD** is the default.
**FIERCE** starts the rivals near their sharpest. On every level they ramp up a little as you take
rounds, as the match goes on and as your streak grows.

### The rivals

All three ride by the same rules as you: the same speed, the same boost meter, the same grind, and
they see only what is on the arena. They decide at the same cell centres you do. They make mistakes.

| Rival | Temperament |
|---|---|
| **CUTTER** | Aggressive. Dives in front of whoever is nearest and boosts to close the door. |
| **WARDEN** | Cautious. Keeps its distance, holds open space, rarely boosts. Hard to trap, slow to strike. |
| **HUNTER** | Comes for you. Shadows your line and boosts when you are in reach. |

Each one weighs its three moves (ahead, left, right) by how much room it keeps (flood fill), how much of
the arena it would reach before anyone else (a Voronoi split of the free cells), a clear run ahead, and
its own taste. Then, now and then, it takes its second-best safe move, which is what makes it beatable.

### Tips

- Turns happen at cell centres; a turn pressed in the first part of a cell still takes at the centre
  behind you, and up to two turns queue, so a quick double tap is a clean U-turn one lane over.
- Rivals ride for open space in the first five seconds. Use them to claim your side of the arena.
- A grind along a rival's fresh wall is the fastest way to fill boost, and the fastest way to die.
- The overview (C) shows the whole arena; arrows there steer by compass, so up is always north.

## Look and sound

- Tall translucent wake walls with a hot top edge and light thrown on the floor, each a single growing
  strip (three draw calls per rider for a whole round, a few dozen floats uploaded per frame).
- A shader floor whose grid pulses with the kick drum and sends a ring out on every bar; a horizon glow,
  a lit mountain ridge and stars in dark themes.
- Riders are hover skiffs: an arrowhead hull with a notched tail, a canopy, raked fins and a hover ring.
- Crashes shatter into tumbling shards and sparks (instanced meshes, no allocation per frame) with
  camera shake and a chromatic flash; walls dissolve and sink.
- Dark themes get bloom. Light themes get an ink-on-paper look: solid hulls, dark outlines, no glow.
- A synthwave track (bass, arpeggio, pad, drums) synthesized and scheduled ahead on the audio clock, so it
  never drifts with the frame rate; the visuals pulse from the same clock. The engine pitch follows your
  speed; crashes, boosts, grinding and close calls each have their own sound.

## Smooth on modest hardware

- **Adaptive quality.** The game measures its own frame time. Two slow seconds (under ~55 fps) step it
  down a level: pixel ratio, then MSAA samples, then bloom resolution. After a long smooth spell it tries
  one level up again, and never retries a level that proved too slow. The level is saved, and the next
  launch starts one step better. Pixel ratio is capped at 1.5 even on HiDPI screens.
- **Bloom on a reduced copy** of the frame (a quarter of the pixels at the default level), and the
  finish pass (hit flash, colour split, danger edge) switches itself off when idle; the vignette is CSS.
- **Smooth motion at any refresh rate.** The rules run at a fixed 120 Hz; every frame blends riders, wall
  heads and the camera between the last two steps. The camera is a pair of critically damped springs, so
  it never overshoots or jitters, and visual time is clamped after a stall so nothing leaps on resume.
- **Little to upload.** Particles live in packed pools: only the live ones are uploaded and drawn.
  Each skiff is five draw calls, each wake three; the minimap redraws only when a wall changes.

## Files

| File | |
|---|---|
| `index.html` | The whole game. The rules are in a pure block between `// <SIM>` and `// </SIM>` |
| `icon.svg` | The Game Vibes tile |
| `tests/sim.test.mjs` | The rules in Node: turns, the dodge, collisions, boost, grind, rival manners, difficulty, 100 bot-vs-bot rounds |
| `tests/browser-check.py` | Every screen and transition in headless Chromium, dark and light |
| `TESTING.md` | The test checklist and the latest results |

The game loads three.js from `../three.min.js`, which Game Vibes keeps beside the games in
`~/Games/vibes/`. To work on it, clone the repository into `~/Games/vibes/lightwake` (or copy
`three.min.js` from `$OMARCHY_PATH/default/games/vibes/` into the folder above your clone).

```bash
node tests/sim.test.mjs              # the rules, plus 100 bot-vs-bot rounds
python3 tests/browser-check.py       # needs: pip install playwright && playwright install chromium
```

## License

[MIT](LICENSE)
