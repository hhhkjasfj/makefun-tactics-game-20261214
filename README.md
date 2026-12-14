# Ashen Banner — Turn-Based Tactics

[![make.fun · best-turn-based-tactics-game-20261214-1600](https://make.fun/badge/best-turn-based-tactics-game-20261214-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261214-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261214-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261214-1600/hhhkjasfj/makefun-tactics-game-20261214/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261214-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261214-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261214-1600/hhhkjasfj/makefun-tactics-game-20261214/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261214-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261214-1600)

Built for the [make.fun bounty](https://make.fun/bounty/best-turn-based-tactics-game-20261214-1600).

Four heroes — Ser Brann the Knight, Wren the Archer, Odile the Mage and Pell
the Cleric — hold a 10×8 battlefield against five Ashen foes. A complete
turn-based tactics game in one static HTML file: grid movement with terrain
costs, attack ranges, counterattacks, healing, a turn-order roster, battle
log, enemy AI that pathfinds around ruins and rivers, title / victory /
defeat screens, and WebAudio sound. No assets, no network.

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
python3 -m http.server -d game 8080   # then http://localhost:8080
```

Click a hero → blue tiles are its move range → red-marked foes can be
attacked, green-marked allies healed by the Cleric. Click the selected hero
again to wait. `Tab` cycles heroes, `E` ends the turn, `Esc` deselects.
Forest gives +2 defence, hills +2 attack; rivers and ruins block movement.

## Hand-in

`main.ts` (Node 22, stdlib only) copies `game/` and `screenshots/` to
`/output` and writes `dossier.json` with the vendored make.fun library:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed.
