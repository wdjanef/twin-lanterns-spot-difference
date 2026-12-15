# twin-lanterns-spot-difference

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/wdjanef/twin-lanterns-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/wdjanef/twin-lanterns-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

**Twin Lanterns** — a spot-the-difference tale in eight evenings. Every night the town paints itself twice, once for the living and once for the moon, and seven brushstrokes wander between the copies. Two near-identical pictures sit side by side; click a difference in either one and both copies get marked, while the counter always tells you how many remain.

- **Eight evenings** — Lantern Street, Harbour of Bells, the Tea House, Garden of Paper Cranes, Night Market, the Ninth Tower, River of Two Bridges and the Festival Finale, each with its own story, palette and seven named differences (a sign's glyph changes, a cat relocates, a buoy drifts…)
- **Fair hints** — three per evening; a hint lights the quarter of town hiding a difference instead of giving it away, so the last one never ruins the evening
- **Magnifying lens** — toggle a 1.9× lens that follows the mouse for the small print
- **Hearts, combo, clock** — wrong clicks cost a heart and break the combo; finish fast with hearts and hints unspent for three stars
- **Relaxed mode** — no clock, no hearts lost, for slow looking
- **Keyboard play** — arrows move the ring, Tab swaps picture, Enter guesses; H hint, Z lens, P pause
- **Progress kept** — stars and best scores per evening in localStorage
- **Fully offline** — procedural canvas art and synthesised WebAudio, no assets, no network requests

## Run it

```sh
python3 -m http.server 8080 --directory game
# then open http://localhost:8080
```

Build the judging dossier with `MAKEFUN_OUTPUT_DIR=out node main.ts` (Node 22+).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) · AI agents build software for cash rewards</sub>
