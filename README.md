# Starforge Duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/chaoge788-arch/starforge-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/chaoge788-arch/starforge-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-card-game-20261218-0000)'s "Make the best card game" bounty.

An original, offline, single-file card battler. Duel the Void Knight:
both heroes start at **24 life**, energy grows every round, and the Knight
hits harder every 3 rounds — so stalling loses.

## Run it

Open `game/index.html` in a desktop browser. No build step, no network
requests, everything (art, rules, sound) is in that one file.

Or run the entrypoint, which copies the game and screenshots to `out/`
(or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json`:

```sh
node main.ts
```

Requires Node.js 22.18 or later for `main.ts`; the game itself only needs
a browser.

## How to play

1. Click **Start Duel**.
2. Click a card in your hand to play it (or press `1`–`8`). The blue orb
   in the corner is its energy cost; greyed cards cost more than you have.
3. Press **End Turn** (or `Enter`) and the Void Knight plays its turn.
4. Shield absorbs damage and fades at the start of your next turn.
5. Reduce the Knight to 0 life to win. If your life hits 0, you lose.

## Cards

| Card | Cost | Effect |
| --- | --- | --- |
| Star Strike ♠ | 1 | Deal 4 damage |
| Comet Slash ♣ | 2 | Deal 7 damage |
| Starfall ♦ | 3 | Deal 10 damage |
| Aegis Guard ♣ | 1 | Gain 5 shield |
| Forge Wall ♠ | 2 | Gain 9 shield |
| Moon Mend ♥ | 2 | Restore 6 life |
| Void Drain ♥ | 1 | Deal 2 damage, restore 2 life |
| Fate Draw ♦ | 1 | Draw 2 cards |

Each hero has a 26-card deck; discards reshuffle when the deck runs out,
and hands cap at 8 cards.

## Screenshots

`screenshots/` holds real renders of the game: title screen, mid-battle
table, victory screen and defeat screen.

Tip: save a shield card for the Knight's every-third-round power turn,
and spend energy on Fate Draw early to find your big damage cards.

## License

MIT — see `LICENSE`.
