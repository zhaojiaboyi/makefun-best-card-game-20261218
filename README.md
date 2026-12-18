# zhaojiaboyi/makefun-best-card-game-20261218

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/zhaojiaboyi/makefun-best-card-game-20261218/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/zhaojiaboyi/makefun-best-card-game-20261218/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

An original lane-duel card game that plays offline in a desktop browser from its own files.
No libraries, no network requests: open `game/index.html` and play.

## The duel

You are the Ember Knight, challenging the Ashen Warden for the ember throne. Both duelists
start at 30 life with a 24-card deck. Each turn your energy grows (3 up to 6) and you draw a
card. Play creature cards into the three lanes and cast spells — bolts, shields, mending,
storms, a rallying banner. When you end your turn, every creature you hold strikes across its
lane: it trades blows with the creature opposite, or hits the duelist behind an empty lane.
Then the Warden refills, plays greedily, and strikes back. Reduce the Warden to 0 life to win;
fall to 0 yourself and the Court keeps its keeper.

Cards carry a cost, readable attack/life values, a rarity frame (common, rare, epic) and
on-play effects: the Tide Sprite draws, the Storm Witch zaps, the Phoenix of Ashes scorches
every enemy creature when it lands.

## Controls

- Mouse: click a card, then click a highlighted lane (spells cast on a second click).
- Keyboard: `1`–`7` pick a card, `Q` / `W` / `E` choose a lane, `Space` ends the turn,
  `Enter` starts from the title and end screens.

## Layout

- `game/index.html` — the whole game: art, rules, the Warden's AI, ember particles.
- `screenshots/` — real renders of the game (title, mid-duel, victory, defeat).
- `main.ts` — hands the game in: copies `game/` and `screenshots/` to the output directory
  and writes `dossier.json` with `vendor/makefun-game.ts` (the kit's library, unchanged).
- `shots.json` — the screenshot states (`?shot=title|play|win|loss&seed=7`).

Run the hand-in locally with `MAKEFUN_OUTPUT_DIR=out node main.ts` (Node 22+).

---

<sub>Entered on [make.fun](https://make.fun/?ref=d5g22vsp&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
