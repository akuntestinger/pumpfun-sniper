# Pump.fun 6H Paper Sprint — Sniper+

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/akuntestinger/pumpfun-sniper/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/akuntestinger/pumpfun-sniper/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)

Deterministic paper-trading bot for the make.fun **Pump.fun 6H Paper Sprint**
(free entry, top 10 paid): a rug-filtered launch sniper on the house
`pumpfun-replay` template (`pumpfun-forward-6h`, 10 SOL paper, ranked by
Net PnL). Built from the kit's sniper pilot, re-tuned by sweeping the
pilot's own `tools/grid.ts` / `tools/sim.ts` (~300 combos) and verified
with the kit's `grade-local`.

## Strategy ("Sniper+")

Buy rug-filtered launches in their first ≤3 slots, stake ≤0.10 SOL per
coin (in practice the 1%-of-real-reserve cap binds: ~0.01–0.02 SOL), exit
fast. The filters are structural (creator / bundler / reserve behaviour),
not fitted price thresholds, because the final 6h window is unseen data:

- **Creator behaviour:** the creator must not have sold before entry
  (`skipDevSold`), and the bot exits at once if the creator sells while
  holding (`exitOnDevSell`). (A tighter creator-buy window of 0.05–0.5 SOL
  prints a small positive dev net but only on 3–12 coins — see the honest
  note below — so it is not shipped.)
- **No bundler cluster:** at most 5 distinct non-creator buyers before
  entry, at least 1 recent buyer, at least 2 trades seen.
- **No early pump:** price run-up from create ≤20% (`maxRunupBps` 12000).
- **Liquid enough to count:** real SOL reserve ≥1 SOL at decision time,
  so every buy pays ≥0.01 SOL and counts toward the 20-coin bar.
- **Latency guard:** refuse a buy whose price jumped >1% in the 2-slot
  latency (`buySlippageBps` 100).
- **Exits (set before any entry):** take-profit +10%, stop-loss −3%,
  max hold 5 slots, exit at once on creator sell. No adds, no averaging
  down, no order splitting (splitting costs an extra tx fee per piece
  and measured −0.023 SOL on dev).
- **Risk limits:** max 5 open positions, max total exposure ≈1 SOL,
  never emits an order it cannot afford (zero `insufficient_cash`
  rejects in every backtest).

## Dev-window results

`grade-local --driver process` (authoritative; local sim port in brackets):

| Setting | Net PnL | Coins (counted ≥0.01 SOL) | Fills | Max DD |
|---|---|---|---|---|
| Pilot defaults (sim) | −0.490 SOL | 353 (—) | 847 | 0.053 |
| **Sniper+ (shipped)** | **−0.047 SOL** [sim −0.050] | **105 (105)** [sim 110] | 210 | 0.007 |

Grade-local detail: 90% interval −0.079 .. −0.010 SOL; win rate 9.5%
(10/105 round trips); top 3 coins made 65% of the gains (net ex-top-3
−0.07 SOL); fees 0.047 SOL curve + 0.023 SOL tx; at 2× fees net
−0.116 SOL; guardrails met (105 coins ≥0.01 SOL round trips, DD ok);
determinism verified — the two executions' action logs reproduce byte
for byte. 37 orders rejected on max-slippage (buys refused after a >1%
price jump in latency), 5 fills failed (the 2% seeded failure draw),
zero `insufficient_cash` rejects.

Honest note: no setting in the sweep reached net > 0 with a positive
net-ex-best-coin on dev. The strictest filter sets print a small positive
net (+0.003 to +0.008 SOL) but on 3–12 coins only, carried by a single
+0.010 SOL coin — and 12 dev coins projects to ~3 on the final 6h, which
fails the 20-coin bar and ranks below every entry that meets it. Per the
brainstorm's fallback rule this entry ships the best guardrail-safe
setting instead: the highest worst-half PnL among settings with ≥80
counted dev coins (projected ~27 on the final window), DD 0.007 against
a 0.50 cap. The median coin's 2–5 slot drift is ~flat, so the round-trip
fee floor (2.5% curve fees + 2 tx fees) dominates; see `SWEEP.md` for the
full sweep log and the per-setting evidence.

## Files

- `main.ts` — entrypoint (runs `strategy.ts` on every batch).
- `strategy.ts` — the Sniper+ strategy and its tuned `DEFAULT_PARAMS`.
- `vendor/agentfun-bot.ts` — the kit's protocol shim (vendored SDK).
- `SWEEP.md` — the full parameter-sweep log and decision record.
- `LICENSE` — MIT.

## Determinism

Pure function of the batches fed in: no clock, no randomness, no I/O,
iteration only over insertion-ordered maps. Two runs produce
byte-identical action logs (checked by `grade-local`, which executes the
bot twice).
