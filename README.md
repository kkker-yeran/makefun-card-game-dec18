# Lantern Harbor 🏮⚓

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/kkker-yeran/makefun-card-game-dec18/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/kkker-yeran/makefun-card-game-dec18/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

An original trick-taking card duel against the Harbor Keeper, played on a
lantern-lit harbor table. One self-contained `game/index.html` — fully offline,
no libraries, no network requests, desktop browser, mouse + keyboard.

## Rules

- **Deck:** 32 cards — four harbor suits (✹ Lanterns, ⚓ Anchors, ∿ Waves,
  ◎ Shells), ranks 7–Ace. You and the Keeper each get 8 cards; one suit is
  **trump** each round (shown on the table).
- **Tricks:** the leader plays a card; the other player **must follow suit**
  if they can. Highest card of the led suit wins the trick, unless a trump is
  played — trump beats everything. The trick winner leads next.
- **Scoring:** tricks score the points printed on the cards — Ace 11, Ten 10,
  King 4, Queen 3, Jack 2 (7/8/9 worth 0). 120 points per round; **61+** wins
  the round, 60–60 is a draw.
- **Match:** round loser loses a heart ❤ (3 each). Take all 3 of the Keeper's
  hearts to light the harbor; lose yours and it goes dark.
- **The Keeper AI** wins tricks as cheaply as possible, won't waste a trump on
  a worthless trick, sheds its cheapest card when beaten, and leads strong
  non-trump cards to hunt points.

## Controls

- **Mouse:** click a glowing (legal) card. Illegal cards are dimmed.
- **Keyboard:** ←/→ to move the highlight, 1–8 to jump to a card,
  Enter/Space to play it.

Screens: title with rules → card table (both hands, trick slots, trump, score,
tricks, hearts) → round result → win / loss screens with the match log and
play-again.

## Run it

Play: open `game/index.html` in any desktop browser (`file://` works, offline).

Hand in / build the dossier (Node 22, standard library only):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory (`/output` by
default) and writes `dossier.json` via the vendored `vendor/makefun-game.ts`.
