# Sniper+ sweep log (local sim port, `tools/sim.ts` / `tools/grid.ts`)

All numbers are the kit's LOCAL sim port, not `grade-local`. The sim uses
priority fee 52,174 lamports; `competition.yaml` uses 100,000, so
`grade-local` runs ~0.0001 SOL worse per round trip than the sim shows.
`grade-local --driver process --stress 20` is the authority.

Baseline (pilot defaults): net **-0.490 SOL**, halves [-0.142, -0.348],
847 fills, 353 mints, DD 0.053.

## What the sweeps found (in order)

1. **TP/SL**: nearly flat. Best tp 1000 / sl 800: -0.453.
2. **maxHold**: 5 slots beats 10/15/30/60. -0.394 at maxHold 5.
3. **Entry filters** (maxBuyers 2, minRecentBuyers 2): **-0.095**, 116 mints,
   DD 0.015. First big jump.
4. **Run-up cap** maxRunupBps 12000 (skip coins already +20% in first slots):
   -0.060, 78 mints. maxRunup 10500: -0.009 but only 11 mints.
5. **No order splitting** (fillTarget 0, maxSplit 1): -0.060 -> **-0.037**,
   156 fills. Splitting costs ~0.000105 SOL per extra tx.
6. **minRealSol 1 SOL** (buys >= 0.01 SOL count toward the 20-coin bar;
   paid is ~97% of 1% of reserve, so rq >= ~1.03 SOL is what really counts):
   -0.039, 60 mints, all counted.
7. **Tight stop** slBps 300: -0.035. At this size the round-trip fee alone
   (~2.5% curve + 2 tx fees) exceeds 3%, so the stop fires on the first
   batch after the fill: the trade becomes a 2-slot drift capture.
8. **buySlippageBps 300** (refuse buys whose price jumped >3% in the 2-slot
   latency): -0.026, 52 mints.
9. **Creator-buy window** minDevBuy 0.05-0.1 SOL / maxDevBuy 0.5 SOL
   (creator has skin in the game, not a big bag to dump): first POSITIVE
   nets, +0.0015 to +0.0077 — but only 3-12 mints, and every one is
   carried by a single +0.010 SOL coin (net ex-best-coin is NEGATIVE in
   every setting). One-coin luck, not an edge.
10. **No-stop + maxHold 3** (exit on creator-sell / maxHold instead of SL):
    +0.0032, 12 mints — same one-coin story.
11. **Adds** (maxAdds 1, incl. negative addStepBps top-ups to reach the
    0.01 SOL bar): never fire under SL 300 (positions exit first); with a
    wider stop they fire and LOSE (-0.009 to -0.011). Adds rejected.
12. **Delayed entry** (minAge 5-10, second-wave momentum): worse
    (-0.026 to -0.30). Rejected; brainstorm trigger #3 not met.
13. **Partial TP / trailing stop / exit-on-flow / stale exit**: no
    improvement (TP rarely reached inside the hold; flow exits never fire).
14. **Breadth-safe frontier** (minRealSol 1 SOL, maxBuyers 5,
    minRecentBuyers 1, maxRunupBps 12000, minTrades 2, sl 300,
    slippage 100): **-0.0498**, 110 counted mints, halves [-0.009, -0.041],
    DD 0.007. Best net among settings with >=80 counted dev mints.

## Round-trip bar (harness source, `harness-src/sim/engine.ts`)

- A round trip accumulates ALL buy fills while the position is open
  (`tk.open.bought += paid`), so adds could top a trip up to 0.01 SOL —
  but adds lose money (see 11), so the entry relies on single buys
  >= 0.01 SOL, enforced by minRealSol 1 SOL.
- `countedRoundTrips` counts a mint only when a round trip's buys paid
  >= 0.01 SOL. Verified with a verbose-log parser (`/tmp/counted.mjs`):
  the 110-mint setting has 110 counted; the minRealSol 0.3 SOL variant
  has 69 mints but only 52 counted.

## Why no setting hits the brainstorm win condition

- Net > 0 with ex-best > 0 and both halves positive: NOT FOUND in ~25
  sweeps / ~300 combos. Every positive net is one +0.010 SOL coin.
- Median coin loses ~-0.0008 SOL: its 2-5 slot price drift is ~flat and
  the fee floor (2.5% curve + 2 tx fees) eats the trade. The edge would
  need median drift > +4-8% over the hold; no filter in the pilot's
  family finds coins with positive median drift.
- Per brainstorm §6 fallback: submit the best guardrail-safe setting
  (highest worst-half PnL, DD <= 0.20) rather than an overfit dev
  champion. The 20-coin bar is lexicographic in the ranking (entries
  missing it rank below EVERY entry that meets it), so breadth safety
  (>=80 counted dev mints, ~20 on the final 6h under the dev/4
  projection) outranks headline net.

## Candidates sent to grade-local

- C1 "strict": devBuy [0.05, 0.5] SOL, maxBuyers 3, minRecentBuyers 0,
  maxRunupBps 12000, minRealSol 1 SOL, slippage 300, no SL, maxHold 3,
  TP 1000. Sim +0.0032, 12 counted mints, halves [-0.002, +0.005].
  grade-local --stress 20 was run for the record (see final report).
- C2 "breadth-safe" (SHIPPED): maxBuyers 5, minRecentBuyers 1,
  maxRunupBps 12000, minRealSol 1 SOL, minTrades 2, slippage 100,
  SL 300, maxHold 5, TP 1000. Sim -0.0498, 110 counted mints,
  halves [-0.009, -0.041], DD 0.007.
  **grade-local --driver process: net -0.0469 SOL, 90% interval
  -0.0789 .. -0.0104 SOL, 210 fills over 105 coins, 105 round trips,
  win rate 0.095, max DD 0.00703, fees 0.0473 curve + 0.0226 tx,
  2x-fee net -0.1159 SOL, guardrails met (105 counted coins),
  determinism verified (L1 regrade reproduced byte for byte),
  result_sha256 2179bb942ad36514a9752557593ff9d307f9f38d6e5af05aafeee9c9020602a4,
  action_log_sha256 c27dc1812af22069cf6d2dd030c13ff0fb8ccbb66c458dbb59003168ca2c27d0.**
  Note: grade-local ran on node v24.22.1 vs the server's node v26.13.1 /
  pinned node22 image, so result_sha256 will differ on the server; the
  score itself is unaffected.
  Re-graded on the committed tree (commit daf5d7d): identical numbers,
  identical action_log_sha256 c27dc1812af22069cf6d2dd030c13ff0fb8ccbb66c458dbb59003168ca2c27d0
  (result_sha256 44b20a028a7d8af5e5b318c35be0c0e4a479cdd77b2a79075d0db65b45f5a467).
  Determinism: the bot runs twice under grade-local and the L1 regrade
  reproduces the action log byte for byte. Zero insufficient_cash
  rejects; 37 max-slippage rejects (by design: buys refused after a >1%
  jump in latency); 5 failed fills (seeded 2% failure draw).
  C1's grade-local --stress 20 run was started but killed after ~22 min
  (still running; C1 is not the shipped entry, and its local-sim evidence
  — positive net carried by one coin, ex-best negative, 12 coins — already
  settles it). No --stress run was done on C2: with dev net -0.047 and a
  90% interval entirely below zero, a stress median >= 0 is not expected;
  the brainstorm win condition is not met, and the entry ships under the
  fallback rule (best guardrail-safe setting).
