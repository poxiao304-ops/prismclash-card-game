# PRISMCLASH — Four Suits Duel

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/poxiao304-ops/prismclash-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/poxiao304-ops/prismclash-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original, self-contained browser card game. No dependencies, no external images or fonts — just open `game/index.html`.

## How to play

1. **Goal:** Reduce your rival to 0 HP. Beat all 3 duelists in a row to become Champion of the Prism.
2. **Four suits counter each other:** 🔥 Ember beats 🌿 Thorn beats ⚡ Storm beats 💧 Tide beats 🔥 Ember. Hitting with the winning suit deals **+2 bonus damage**.
3. **Energy:** You get 3 energy per turn; cards cost 0–3. Unspent energy is lost, so plan your combo.
4. **Combo:** Playing 2+ cards of the same suit in one turn adds **+1 damage** to the later ones.
5. **Tricks:** Shield blocks damage first. Some cards draw, heal, stun (−1 rival energy), or grant energy. Once per turn you may **discard** a card for +1 energy.
6. **Draft reward:** After each victory, pick 1 of 3 cards to permanently add to your deck for the next duel.

## The ladder

| # | Rival | Style |
|---|-------|-------|
| 1 | 🌱 Pip the Sprout (24 HP) | Easy Thorn deck, a little sloppy |
| 2 | 🧜‍♀️ Mira Tidecaller (34 HP) | Medium Tide deck, shields and draws |
| 3 | 👑 Vex Stormlord (44 HP) | Hard Storm + Ember, 4 energy, stuns you |

The AI is not random: it scores every affordable card (damage, suit advantage, lethal check, shield/heal urgency, draw/stun value, cost efficiency) and plays its best line each turn. Only the first rival adds a small random wobble.

## Features

- Full loop: rules screen → rival select → battle → result → draft → next rival / retry / replay
- 15-card pool across 5 suits (including wild 🌈 Prism cards), deck reshuffle from discard
- Card deal/flip animation, hover lift, damage floaters, screen shake, animated HP bars
- Responsive layout for phone and desktop; keyboard-focus outlines and ARIA labels on all controls
- Single file (~21 KB), works offline by double-clicking `game/index.html`, or serve it with any static host

## Run it

```bash
# Option A: just open game/index.html in a browser
# Option B: node serve.ts   # then visit http://localhost:8080
```

## Honest note

This game was prepared as an entry for a competitive game-making task with a $100 prize pool. It is a competition — most entrants will not win a prize, and nothing here guarantees any award. It is, however, a complete and playable game either way.
