# The Ninth Bell

[![make.fun bounty](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/NathaniaQuentin/ninth-bell-escape-room-20261222/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/NathaniaQuentin/ninth-bell-escape-room-20261222/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)

An escape room in one room. You wake locked in the old clock tower, and when
the ninth bell rings in ten minutes the keeper seals the tower for the night —
with you inside.

## How to play

Open `game/index.html` in a desktop browser. No build step, no network, no
assets: every visual is CSS and every sound is WebAudio.

- **Search the room** — stopped clock, gilt painting, symbol books, keypad
  drawer, gear mechanism, bell door. Every clue hides in plain sight.
- **Open three locks** — a symbol cabinet (press the books in the painting's
  order), a keypad drawer (the stopped time, read backwards), and the bell
  door's three-wheel dial.
- **Collect and use** — brass key, keeper's note, iron key, crank handle.
  Your inventory sits beside the room; click an item to hold it ready.
- **Beat the bell** — a real 10-minute timer you can pause, tiered hints that
  cost score but never progress, and a score from time left, hints and
  mistakes. Every replay shuffles the symbol order and the stopped time, so
  the codes cannot be memorised from a walkthrough.
- **Two endings** — slip out before the ninth strike, or hear it ring and try
  again wiser. Keyboard friendly: Tab to explore, Enter to use, Esc closes a
  lock, number keys work on the keypad.

## Layout

- `game/index.html` — the whole game, one static file.
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to
  `/output` and writes `dossier.json` (Node 22, standard library only).
- `vendor/makefun-game.ts` — the make.fun kit library, unchanged.
- `screenshots/` — real renders of the game in a browser.

MIT licensed — see `LICENSE`.
