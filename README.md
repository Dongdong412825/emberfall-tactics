# Emberfall Tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/Dongdong412825/emberfall-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/Dongdong412825/emberfall-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

An original turn-based tactics game that plays offline in a desktop browser.

Command five heroes — knight, archer, mage, cleric and scout — on an 11×8
terrain grid (forest cover, hills, rivers, roads, forts) across three
chapters. Blue tiles show move range, red tiles attack range; the turn-order
bar tracks every unit by speed. Check the attack forecast (damage, hit
chance, counterattack) before you commit, flank for bonus damage, spend
abilities on cooldown, earn XP and level up, and rout each enemy force —
boss included — before your squad falls.

## Play

Open `game/index.html` in a desktop browser. No network, no build step, no
dependencies. Mouse: click a hero, click a blue tile to move, click a red
enemy to see the forecast. Keyboard: arrows move the cursor, Enter selects,
Tab cycles heroes, Esc cancels, E ends the turn.

## Contents

- `game/index.html` — the complete game (HTML/CSS/JS, WebAudio bleeps)
- `main.ts` — Node 22 entry point: verifies the bundle, copies `game/` and
  `screenshots/` to the output and writes `dossier.json` with
  `vendor/makefun-game.ts` (kit copy, unchanged)
- `screenshots/` — real renders of the game (battle start, ranges, forecast,
  campaign victory)
- Demo states for screenshots: `game/index.html?shot=1|2|3|4`;
  logic check: `game/index.html?autotest=1`

## Run the checker

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
