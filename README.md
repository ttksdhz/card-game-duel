# Emberfall Duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/ttksdhz/card-game-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/ttksdhz/card-game-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

A tiny, original dueling card game in a single static HTML file. Face **Morvain, the ash-crowned duelist**: you each start with 20 hearts and a hand of five cards. Spend energy on strikes, shields and mending light, and burn his hearts to zero before he burns yours.

![Title screen](screenshots/1-start.jpg)
![Mid-duel table](screenshots/2-play.jpg)
![Victory screen](screenshots/3-end.jpg)

## How to play

- **Play cards** — click a card in your hand, or press its number key (`1`–`7`). The gold gem on each card is its energy cost; cards you can afford glow, cards you can't are greyed out.
- **Energy** — you start each turn refilled. Your maximum energy grows by 1 each round, up to 5. Unspent energy does not carry over.
- **Shield** — the ◆ total next to each duelist absorbs damage before hearts do.
- **Healing** — restores hearts, never above your maximum (20).
- **Drawing** — you draw 2 cards at the start of your turn (hand limit 7); some cards draw extra.
- **End turn** — click **End Turn** or press `Space`. Morvain then plays his own hand: he hunts for lethal, values damage and shield, and mends when hurt.
- **Difficulty** — Easy (Morvain 16 ♥), Normal (20 ♥), Hard (24 ♥ and +1 damage on every strike he plays).
- **Score** — damage you deal scores points; winning adds a bonus for hearts remaining.
- `R` restarts the duel at any time.

The card pool mixes four suits — ♠ fire strikes, ♥ tide, ♣ leaf, ◆ stone guards — from the free **Spark** (1 damage, draw 1) up to **Phoenix Rise** (9 damage, heal 4).

## Run it

No build step, no network, no dependencies. Either open the file directly:

```
open game/index.html
```

or serve the folder with any static server:

```
python3 -m http.server --directory game 8000
# then visit http://localhost:8000
```

Desktop browser, keyboard + mouse. Screenshot states are built in for judging: `?shot=start`, `?shot=play`, `?shot=end` (with `&seed=1`) render deterministic title, mid-game and victory screens.

## Layout

- `game/index.html` — the whole game (inline CSS/JS, zero external references)
- `screenshots/` — title, mid-duel and victory renders at 1280×800
- `main.ts` — copies `game/` and `screenshots/` to the output directory and writes `dossier.json`

## License

MIT — see [LICENSE](LICENSE).
