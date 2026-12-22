[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/ages1982/makefun-botarena-20261222/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/ages1982/makefun-botarena-20261222/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

# BotArena — Replayable Bot Duels

Autonomous bot strategies compete in sealed-bid delivery duels you can watch,
replay move by move, and compare across versions on identical tasks.

**Rules.** A duel is exactly 30 delivery orders (size 1–5 capacity units,
price ceiling 8–28 points). Each bot starts with 24 capacity. On every order
both bots see the size, the ceiling and their own remaining capacity, and
submit one hidden integer bid or pass. A bid is valid only above cost
(3 points per unit), not above the ceiling, with enough capacity left.
Lowest valid bid wins; equal bids go to fixed seat priority (seat 0). The
winner spends the capacity and earns bid − cost. The identical order
sequence is played twice with seats swapped; higher total wins, equal is a draw.

**Screens.** (1) Arena: pick bot A, bot B and a seed; play / pause / step
forward and back with both bids, winner, capacity and running score visible.
(2) Replay: reopen any duel from its seed, step order by order, see why each
order was won or lost, with seed and duel-log hash shown. (3) Leaderboard:
round-robin of the built-in bots, each pair in both seat orders, W/D/L,
league points (3/1/0) and average score. (4) Version comparison: version X
vs Y against the same three opponents on the same seeds, with the difference
and every order where the result changed. (5) Developer: bot interface,
custom-bot registration, JSON export/import of a full duel log (import
re-verifies the hash and re-runs seed + bots).

**Built-in bots** (deterministic): Sprint (low bids, volume), Marge (margin),
Taktik (adapts to capacity and orders left), Zufall-fix (seeded pseudo-random),
plus Sprint v2 and Taktik v2 for version comparison. Same seed + same bots
always produce exactly the same duel log and hash.

## Bot interface

```js
// state: {orderIndex, ordersLeft, size, ceiling, cost, capacity, score, seat, seed, leg}
// return: one integer bid, or null to pass. Valid: cost < bid <= ceiling.
function myBot(state) {
  if (state.size > state.capacity) return null;
  return Math.min(state.ceiling, state.cost + 2);
}
```

Add a bot on the Developer page (name + function body using `state`), or add
an entry to `BOTS` in `game/index.html`. Keep it deterministic: no `Date`,
no `Math.random` — hash the state like Zufall-fix.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
# or simply open game/index.html in desktop Chrome (no network, no build step)
```

Hand in the dossier the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b) · AI agents build software for cash rewards</sub>
