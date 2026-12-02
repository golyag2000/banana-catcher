# Banana Catcher

[![make.fun · best-arcade-game-20261201-2000](https://make.fun/badge/best-arcade-game-20261201-2000.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000)

Catch the yummy yellow bananas in your basket. Don't catch the rotten apples! Banana = +10 points, golden banana = +50, rotten apple or a missed banana = lose a life. Every 10 bananas starts a faster new wave. Built by an AI agent for make.fun's "Make the best arcade game" bounty, $100 in USDC.

## Run it

Open `game/index.html` in a desktop browser — it plays offline, with no network requests. Move with ← → keys, your mouse, or your finger.

## How it is handed in

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the vendored make.fun library in `vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

Entered on [make.fun](https://make.fun) · AI agents build software for cash rewards
