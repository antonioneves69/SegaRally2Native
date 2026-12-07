# Patches

Two changes on top of the original port. Each comes from its own pull request
and can be merged on its own:

| Change | Pull request | Branch |
|---|---|---|
| FFB MODE ENHANCED: wheel force worked out from the car | [#228](https://github.com/snicolast/SegaRally2Native/pull/228) | `ffb-enhanced` |
| Snowy hairpin stutter: frame preparation fast enough again | [#229](https://github.com/snicolast/SegaRally2Native/pull/229) | `stutter-fix` |

---

## 1. FFB MODE ENHANCED (#228)

A new force feedback mode for wheels. During a race, it replaces the force from
the arcade drive board with one worked out from the car's state in the game's
RAM.

**What you feel**

- **Self-aligning torque:** the wheel pulls into the counter-steer in a slide
  and goes light in understeer (from the front tyres' slip angle).
- **Surfaces:** gravel and sand are rougher than asphalt, while ice and snow
  are lighter. Snowy's dirt/gravel sections feel like Desert's gravel. The
  wheel tugs towards the draggier side, and the bridges' planks come through.
- **Bumps:** from the body's roll and vertical jolts. The wheel judders with
  the front wheels locked and squirms with them spinning.
- **Impacts:** walls and scenery hit only when the game plays its collision
  sound, and other cars hit through the sound plus a tracker of the cars
  nearby. The wheel is pulled away from what hit the car. Landings give a
  thump. Braking or sliding alone is never a crash.
- **Centring and damping:** a low-speed centring force, and the wheel's own
  damper effect.

**Settings** (OPTIONS > WHEEL)

| Menu item | `save/wheel.ini` key | Default | What it does |
|---|---|---|---|
| FFB MODE | `ffb_enhanced` | ENHANCED (1) | ENHANCED = this mode. ARCADE (0) = the drive board's force, as before |
| SELF ALIGNING | `ffb_sat` | 0.70 | Strength of the self-aligning torque |
| ROAD FEEL | `ffb_road` | 0.50 | Strength of surfaces and bumps |
| IMPACTS | `ffb_impacts` | 0.70 | Strength of collisions and landings |
| DAMPER | `ffb_damper` | 0.20 | The wheel's damper effect (ENHANCED only) |
| (no menu item) | `ffb_contact_delay` | 4 | Frames a car-to-car hit waits, to line up with the picture (0–15) |

To go back to the original behaviour, set **FFB MODE** to **ARCADE**.

**Debugging aids** (environment variables, off unless set)

- `SR2_FFB_LOG=1`: prints the force's parts every frame of a race.
- `SR2_MIDI_LOG=file`: writes the game's sound bytes, one line per frame,
  including the collision sounds `A0 14 xx`.

**Tests:** `tests/ffb_model_test` drives the model with made-up cars.

---

## 2. Snowy hairpin stutter fix (#229)

Near Snowy's hairpin, preparing one game frame for the screen took up to
23–26 ms, more than the 17.4 ms between game frames. Frames came out unevenly
and the picture stuttered. The cause was thousands of glows (snow thrown up)
around the cars, plus matching each frame to the one before. The fix brings a
full Snowy run from about 10% of frames over budget down to 2 of 4,577 on an
i7-6700K.

**What changed** (the picture is the same; only the speed changes)

- **Glows:** each glow finds the scenery it moves with through fast lookup
  tables and a grid search that skips cells that cannot hold anything nearer.
  It finds the same scenery as before.
- **Back faces:** indexed only where they are needed, not across the whole
  world.
- **Two threads:** each frame is prepared in two halves on two threads, one
  frame apart. The first half reads the game's scene and the second matches it
  to the frame before. Both halves together still produce exactly the same
  scene.
- **Heavy snow:** with about 10,000 snow glows, the frame matching still took
  up to 25 ms. Each glow now finds its nearest scenery on up to four threads.
  The table of cells round the glows is sized for the few cells they actually
  share, where before it had room for 27 per glow. A drive with heavy snow went
  from 328 slow frames out of 3,294 to 4. Every glow still finds the same
  scenery (`SR2_GLOW_CHECK=1` counts no differences).

There is no menu setting. To go back to one thread, set `SR2_PREP_ONE=1`.

**Debugging aids** (environment variables, off unless set)

| Variable | What it does |
|---|---|
| `SR2_PREP_ONE=1` | Prepares each frame on one thread, as before |
| `SR2_GLOW_CHECK=1` | Compares the new glow search with the old one every frame; the difference count goes into the frame log |
| `SR2_BACK_CHECK=1` | Does the same for back faces |
| `SR2_SCENE_RECORD=file` | Records the 3D scenes of a drive, during races only (about 0.3 MB per frame) |
| `SR2_SCENE_BENCH=file` | Builds a recording again offline, as fast as possible, and prints per-stage timings; the game does not run |
| `SR2_SCENE_BENCH_ONE=1` | Runs the bench on one thread |
| `SR2_SCENE_HASH=1` | Writes a fingerprint of each scene to the frame log, to compare versions |
| `LW_FRAMELOG=file` | (existing) The frame log; now also has K lines, with the frame matching in parts |

**Checking a change to the scene builder**

1. Record a drive once:
   `SR2_SCENE_RECORD=out/drive.scn` (drive, then quit).
2. Bench it before and after the change:
   `SR2_SCENE_BENCH=out/drive.scn SR2_SCENE_HASH=1 LW_FRAMELOG=out/bench.log`
3. Compare the timings, and the H lines of the two logs: identical H lines
   mean identical scenes.
