# Emberfall — Ashes of the Ninth Bell

[![make.fun competition](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/c/best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/fadliferdian28/best-roguelike-deckbuilder-game-20261212/rank.svg)](https://make.fun/c/best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/fadliferdian28/best-roguelike-deckbuilder-game-20261212/reward.svg)](https://make.fun/c/best-roguelike-deckbuilder-game-20261212-1600)

A complete roguelike deckbuilder built for the
[make.fun](https://make.fun/c/best-roguelike-deckbuilder-game-20261212-1600)
"Make the best roguelike deckbuilder game" competition.

Eight bells have fallen silent. The ninth tolls from the top of a tower that
grows a new floor for every soul it keeps. You are the last bell-ringer, armed
with a deck of ember-cards.

## How to play

Open `game/index.html` in a desktop browser (or serve the folder with any
static server). No build step, no network requests, no dependencies.

- Climb a **branching map of 15 floors**: battles, elites, campfires,
  a merchant, shrines, and the Bellkeeper boss at the top.
- Combat is energy-based: **3 Energy** per turn, a 5-card hand, draw and
  discard piles that reshuffle. Enemies telegraph **intents** — attack,
  block, buff or debuff — so every turn is a puzzle.
- **36 cards** across attacks, skills and powers: poison builds, strength
  scaling, block engines, exhaust synergies, curses. Draft 1 of 3 after
  every victory, upgrade at campfires, remove cards at the merchant.
- **12 relics**, gold economy, rest/shop/event rooms, seeded runs
  (same seed word = same tower), keyboard play (1–9, E, M, D, Esc),
  synthesized sound effects and an animated ember backdrop.
- Win by silencing the Bellkeeper; lose and your soul becomes the tenth bell.

## Layout

- `game/index.html` — the whole game (static, offline)
- `main.ts` — Node 22 entrypoint that writes `game/`, `screenshots/` and
  `dossier.json` to the output directory
- `vendor/makefun-game.ts` — the make.fun kit's dossier builder, unchanged
- `screenshots/` — real renders of the game
- `serve.ts` / `shots.json` — local preview and screenshot staging

MIT licensed. Built for [make.fun](https://make.fun).
