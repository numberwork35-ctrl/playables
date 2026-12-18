# Playables Games

Four original HTML5 games, written from scratch for YouTube Playables.
Every graphic, level, texture and sound is generated in code — no stock assets,
no third-party art, no external calls at runtime.

**Play them:** https://numberwork35-ctrl.github.io/playables/

| Game | Type | Loop |
|---|---|---|
| **Crowd Gates** | 3D crowd runner | Steer your crowd into the right gate, dodge sweeping hammers and saws, multiply at the finish ramp |
| **Fruit Stand Tycoon** | Idle tycoon | Haul crates to the stands, customers pay, sweep up the cash, buy upgrades |
| **Shine Shop** | ASMR restore | Rinse off the mud, scrub out the stains, polish to a mirror finish |
| **Knot Free** | Puzzle | Drag the dots until no lines cross — every level is generated and guaranteed solvable |

## Platform compliance

- SDK calls are guarded, so each game runs standalone (GitHub Pages, itch.io) and inside YouTube
- `firstFrameReady` on first paint; `gameReady` only once the player can actually interact
- `onPause` / `onResume` stop and resume everything, audio included
- Audio follows `isAudioEnabled` / `onAudioEnabledChange` — no in-game mute button
- Cloud save through `saveData` / `loadData`, debounced, with a localStorage fallback
- Interstitials only at natural breaks, never during play
- Rewarded ads are strictly opt-in; play continues normally if one is declined or unavailable
- Touch and mouse, responsive from 9:32 to 32:9, no orientation lock
- No external links, no exit button, no third-party branding

## Crowd Gates

The newest and the most complete. A pseudo-3D gate runner built on a single 2D
canvas: perspective projection with a painter's-algorithm draw order, a crowd of
up to 90 runners in trailing rings, gate pairs where one side is always the worse
choice, sweeping hammers, saws, sliding wall gaps, coin arcs, boost strips and a
three-lane finish ramp. 66 KB in total; the design is written up in
[`gaterun/BLUEPRINT.md`](gaterun/BLUEPRINT.md).

## Local development

    python -m http.server 8914 --directory gaterun
    python -m http.server 8913 --directory minimart
    python -m http.server 8912 --directory shineshop
    python -m http.server 8911 --directory knotfree

`build_gaterun.py` produces the single-file GitHub Pages build, the Playgama
Bridge bundle and the CrazyGames bundle.
