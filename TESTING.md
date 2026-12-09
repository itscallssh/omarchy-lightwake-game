# Testing Lightwake

Two automated suites cover the rules and every screen; a short manual pass covers what a headless
browser can't judge (feel, sound, a real GPU). **[auto]** marks a check a suite runs; **[manual]** one
a person does.

```bash
node tests/sim.test.mjs [rounds]        # the rules block, in Node (default 100 bot-vs-bot rounds)
python3 tests/browser-check.py [dark|light]
```

`browser-check.py` needs Python Playwright with Chromium (`pip install playwright && playwright install
chromium`) and `three.min.js` in the folder above the game, as in `~/Games/vibes/`. It opens
`index.html#test`, which exposes a read-only `window.lightwake` view; some checks reach into the rules
to place riders (to force a round win, a draw or a match end on cue). It saves screenshots to
`tests/shots/` (git-ignored). It runs on SwiftShader (software WebGL), whose frame rate says nothing
about a real GPU, so its waits are in rendered frames and game state, not wall-clock time.

## Rules (`tests/sim.test.mjs`)

Turns and the queue
- [auto] An absolute turn straight back is dropped: no 180° into your own wall.
- [auto] A turn into the heading already held is dropped and doesn't block the next one.
- [auto] Two turns pressed in one tick become a U-turn over two cell centres, one lane over, alive.
- [auto] A third quick turn is refused (the queue holds two), so a key mash can't spiral into its own wall.
- [auto] A queued turn older than 0.3 s is dropped, never replayed late.
- [auto] A turn pressed in the first 0.42 of a cell takes at the centre just passed (grace), and only one turn per centre.
- [auto] Relative turns follow the current heading.
- [auto] A turn pressed later in a cell waits for the next centre.

The last-moment dodge (player only)
- [auto] With a wall right ahead, a late turn takes at the centre just passed: alive and turned.
- [auto] With no input the rider braces (a `brace` event), holds for `dodgeTime`, then crashes, never inside the wall.
- [auto] A turn pressed while bracing saves the rider and counts as a close call.
- [auto] A turn into another wall is skipped; a second press the other way still saves.
- [auto] Just turned into a blocked lane: a second turn at that same centre still counts.
- [auto] Rivals get no dodge; a nose-to-nose head-on is never dodged; dodge 0 is an instant crash.

Collisions
- [auto] Riding into the arena edge crashes (cause `wall`).
- [auto] Riding into another wake crashes and credits the wake's owner with a cut.
- [auto] Head-on into the same cell: both crash, nobody survives.
- [auto] Head-on in adjacent cells (they would swap places): both crash.
- [auto] All four crashing on the same step leaves zero alive (a draw).
- [auto] A huge time step never skips a cell (at most 0.95 cells per step).
- [auto] A crashed wake frees its cells after the 1 s fade, not before.

Boost and grind
- [auto] No boost with the meter below the minimum; boosting stops at empty and on release; refills resume it.
- [auto] Boost speed is exactly the boost multiplier × base speed.
- [auto] Grinding beside a wake fills the meter at the documented rate; the arena edge at half; capped at 1.
- [auto] A dead rider can't boost.

Long rounds and rivals
- [auto] Overdrive ramps after 40 s and caps; the fastest possible rider (boost + overdrive + fast-forward)
  still moves under one cell per step.
- [auto] A rival heading for the edge with free moves never rides into it.
- [auto] At low skill a rival never steps into the player's lane right ahead (the gap) when it can turn away.
- [auto] In bot rounds, rivals cross the player's lane inside the gap at most once (skill 0), and at
  least 80% of cuts further out were telegraphed for the full warning time first (skill 0 and 1).
- [auto] The difficulty curve: the stand-in player wins more rounds against skill-0 rivals than skill-1.
- [auto] A round is deterministic for a seed.
- [auto] 100 bot-vs-bot rounds all end before the time limit; none hangs.

## Screens and states (`tests/browser-check.py`, run in a dark and a light theme)

Title and help
- [auto] The title screen shows with an attract round playing behind it; the canvas is not blank.
- [auto] The pause screen's "Q to go back to Game Vibes" line shows when opened from another page.
- [auto] `?` opens help; any key closes it back to the title.
- [auto] `C` on the title switches the camera and does not start a round.
- [auto] `Esc` on the title goes back to Game Vibes (history.back).

Countdown and race
- [auto] `←` `→` on the title step through CHILL / STANDARD / FIERCE, shown and saved, without starting.
- [auto] `Space` starts a match: playing, countdown, round 1, attract off.
- [auto] Rider name labels show during the countdown.
- [auto] `Esc` pauses during the countdown and resumes it.
- [auto] The countdown ends in the race; the race canvas is not blank.
- [auto] `←` turns the rider left in the chase camera.
- [auto] Auto-repeated keydowns are ignored: one turn per press.
- [auto] The path guide is drawn in the race and turns to danger with a wall close ahead.
- [auto] Nose to a wall the player braces, and a turn pressed then saves it (in-page, frame-exact).
- [auto] Every quality level (pixel ratio, MSAA samples, bloom size) renders when switched live.
- [auto] Holding `Space` boosts (meter spent) and boosting stops on release.

Pause, focus, sound, camera, window
- [auto] `Esc` pauses (rules frozen, pause screen shown) and `Esc` resumes.
- [auto] `P` pauses and resumes.
- [auto] Window blur pauses the round; a hidden tab (visibilitychange) pauses it.
- [auto] `M` toggles sound and saves the setting.
- [auto] `C` switches to the overview (saved); arrows steer by compass there; straight back is refused.
- [auto] The canvas follows a window resize.
- [auto] `Q` on the pause screen goes back to Game Vibes mid-round.

Rounds and matches
- [auto] When the three rivals crash, the player takes the round ("ROUND WON", score +1).
- [auto] The next round counts down as round 2.
- [auto] Four simultaneous crashes: "DRAW", nobody scores.
- [auto] A head-on between the last two riders: both `headon`, a draw, nobody scores.
- [auto] A round still going at the 150 s limit ends as "TIME — DRAW".
- [auto] After the player crashes with rivals alive: a banner, `Space` fast-forwards, the round still ends.
- [auto] Reaching five wins the match: "MATCH WON", stats on the end screen, streak and best saved.
- [auto] `Space` on the end screen starts a fresh match (round 1, scores 0, streak kept).
- [auto] A rival reaching five ends the match as a loss ("CUTTER WINS") and resets the streak to 0.

Robustness
- [auto] 20 s of random keys (turns, boosts, camera switches) mid-match: still running.
- [auto] No console errors or page errors through all of the above.

## Manual pass

- [manual] Open it from Game Vibes in a dark theme (Tokyo Night) and a light one (Catppuccin Latte):
  the play area fills the window, the player is the most vivid thing on screen, walls glow in dark and
  read as ink in light.
- [manual] Frame rate on real hardware: smooth at 60 fps or better on integrated graphics, at full
  window size, late in a long round with four full wakes. The adaptive quality should settle within a
  few seconds; `#test` exposes `lightwake.quality` (0 sharpest … 5 lightest), `#quality=N` pins a level.
- [manual] Turning: the lane you turn onto is on screen the instant you press; a rival crossing ahead
  is announced by its halo and an edge arrow; a wall straight ahead reddens the chevrons in time.
- [manual] Sound: music starts with the first key press, the floor pulse lands on the kick drum, the
  engine pitch rises with boost, every crash, boost, grind and close call has its sound, `M` silences all.
- [manual] Feel: a turn pressed a hair late still takes; a double tap is a clean U-turn; the chase camera
  swings and banks into turns without nausea; slow motion on a close call is brief.
- [manual] Fairness: the first five seconds of a round are calm; a loss is always visible coming.
- [manual] The way back from the Game Vibes list: `omarchy agent look page "$(omarchy-games-vibes-launch
  --url lightwake)" --keys "Space Escape KeyQ" --after 1500` shows the Game Vibes list.

## Latest results

Run on 2026-12-09 against this commit, headless Chromium with SwiftShader, Node 22:

- `node tests/sim.test.mjs 100`: **35 passed, 0 failed.** 100 bot-vs-bot rounds at full rival skill:
  wins AUTO 20, CUTTER 30, WARDEN 19, HUNTER 31, draws 0; average round 54.8 s, longest 113.0 s (limit
  150 s); ~73 µs per rules step for all four riders. Stand-in player round wins by rival skill (20 rounds
  each, noisy): 0 → 40%, 0.3 → 25%, 0.75 → 30%, 1 → 15%. Rival lane crossings inside the gap: 0.
- `python3 tests/browser-check.py dark`: **36 passed, 0 failed** (Tokyo Night palette).
- `python3 tests/browser-check.py light`: **36 passed, 0 failed** (Catppuccin Latte palette).
- SwiftShader is software rendering, so the adaptive quality drops to level 3–5 there; that exercises
  the live level switches but says nothing about a real GPU.
