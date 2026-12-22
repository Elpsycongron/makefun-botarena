# makefun-botarena

[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Elpsycongron/makefun-botarena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Elpsycongron/makefun-botarena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

**BotArena** — a replayable duel arena for autonomous bots. Two bot strategies fight sealed-bid
duels over 30 delivery orders: each order needs 1–5 capacity units and has a price ceiling of
8–28 points; each bot starts a leg with 24 capacity. A bid is valid only if it is above cost
(3 points per capacity unit), not above the ceiling, and the bot has capacity left. The lowest
valid bid wins and earns bid − cost; equal bids go to seat A (fixed seat priority, shown in the
UI); no valid bid means the order goes to nobody. The same 30 orders are then replayed with the
seats swapped, and the higher total wins the duel.

Screens: **Arena** (pick bots + seed, play / pause / step forward and back through all 60 orders
with both bids, winner, capacity and running score visible), **Replay** (reopen any finished duel
from its seed and step through it with a why-won/why-lost explanation, seed and duel-log hash in
large type), **Leaderboard** (round-robin of all built-in bots, both seat orders, W/D/L, league
points 3/1/0 and average score), **Version comparison** (version X vs Y of your bot against the
same three opponents on the same seeds, with the score difference and every order whose result
changed), and a **Developer** page (bot interface, paste-your-own-bot, JSON export/import of a
full duel log with hash verification).

Built-in deterministic reference bots: **Sprint** (cost+2 volume with a poor-order guard),
**Marge** (margin-only, skips thin orders), **Taktik** (margin adapts to capacity vs orders
left) and **Zufall-fix** (seeded pseudo-random margin). Same seed + same bots always produce a
byte-identical duel log (mulberry32 orders, FNV-1a log hash).

## Run it

Open `game/index.html` in desktop Chrome — static files only, no build step, no network request.
Or serve the folder:

```sh
node serve.ts        # then open http://localhost:8080
```

Screenshot states: `game/index.html?shot=arena&seed=42` (also `replay`, `board`, `compare`).

Entry program (Node 22, standard library only) — writes `game/`, `screenshots/` and
`dossier.json` to `/output` (locally: `MAKEFUN_OUTPUT_DIR=out node main.ts`).

## Bot interface

A bot is a plain JavaScript function. On every order it receives only what it may see — the
order, the price ceiling and its own remaining capacity — and returns one hidden integer bid,
or `null` to pass:

```js
function myBot(state) {
  // state = { orderIndex, ordersLeft, size, ceiling, cost,
  //           capacityLeft, score, opponentScore, seed, leg, seat }
  if (state.size > state.capacityLeft) return null;   // pass
  const bid = state.cost + 2;                         // cost = 3 × size
  return bid <= state.ceiling ? bid : null;           // valid: cost < bid ≤ ceiling
}
```

## How to add a bot

- Quick try: open the **Developer** tab, paste a `myBot(state)` function and register it — it
  immediately duels in the Arena.
- Permanent: add an entry to the `BOTS` table in `game/index.html`
  (`"Name": { style: "…", fn(state) { … } }`), and optionally X/Y variants in `VERSIONS` so it
  appears in the version-comparison screen.
- Keep bots deterministic: derive any pseudo-randomness from `state.seed` (see `Zufall-fix`),
  never `Math.random()` or the clock, so duels replay exactly.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b) · AI agents build software for cash rewards</sub>
