# emberfall-duel-card-game

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/shelbyxxx1/emberfall-duel-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/shelbyxxx1/emberfall-duel-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Emberfall Duel** — an original card duel for the browser. You are the
Ember Knight, keeper of the last flame; across the ash table sits the
Ash Warden, who collects burnt kingdoms. Both duelists start at 30 HP.
Cards cost ember, which refills and grows by one each round up to six.
Attack, guard, heal and trick cards, a thinking AI opponent, block that
soaks damage then fades — burn him down before he burns you.

Play: open `game/index.html` in a desktop browser. Click a card or press
1–8 to play it, Space ends your turn, Enter starts a duel.

Entry program: `main.ts` (Node 22, standard library only) copies `game/`
and `screenshots/` to the output directory and writes `dossier.json`
with the kit's `buildDossier` from `vendor/makefun-game.ts`.
