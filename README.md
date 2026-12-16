# spot-the-difference-game-20261216

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/xiaoyunxiao/spot-the-difference-game-20261216/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/xiaoyunxiao/spot-the-difference-game-20261216/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

**Twin Lanterns** — an original spot-the-difference game. Two pictures, almost
twins, across six hand-drawn-by-code scenes: Harbor Dawn, Market Street,
Forest Camp, Desert Observatory, Snowy Village and Coral Reef. 55 differences
hide between the twins. Click them on either picture before the lanterns go
out; fast finds grow your combo, wrong clicks cost 5 seconds, and a glowing
hint or a blink-compare can save a stuck hunt — for a price.

## Run it

```sh
node serve.ts
# open http://localhost:8080
```

Pure static files: `game/index.html` is the whole game (canvas art, WebAudio
sounds, no network requests, no external assets). Play with mouse or keyboard:
arrows move the lantern ring, Enter guesses, Tab switches picture, H hints,
hold C to blink-compare, P pauses, 1–6 pick a scene.

`main.ts` hands the entry in: it copies `game/` and `screenshots/` to the
output directory and writes `dossier.json` with the vendored make.fun library:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots were taken from the real game with `?shot=cover|play|village|reef`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
