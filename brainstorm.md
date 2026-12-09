# Brainstorm — Pump.fun 6H Paper Sprint (free entry, top 10 paid)

- Slug: `u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e`
- Deadline: **2026-12-10T00:50:00Z** (~13h from brainstorm time, 2026-12-09 ~11:20 UTC). Result due 2026-12-24T06:50:00Z.
- Capital: 10 SOL paper. Pot: $2.00 USDC total, top 10 paid (1st $0.62 … 10th $0.07).
- Kit: `~/workspace/makefun/free-batch-4/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e-kit/`

## 1. What the judge actually scores (restated)

The ranking is **one number: Net PnL in lamports on a 6-hour window of pump.fun chain data
that does not exist yet** (collected from 2026-12-10T00:50Z onward). Everything else is a
gate, not a score:

1. **Net PnL on unseen future data is the whole game.** The dev window (24h, 2026-11-02→03,
   1-in-16 sampled) is a different regime from the final 6h. A strategy fitted to dev-window
   thresholds will fail. Generalisation > dev PnL. Prefer structural filters (creator behaviour,
   bundling, reserve mechanics) over fitted price thresholds.
2. **Minimum bar (hard gate):** ≥20 coins each with a ≥0.01 SOL round trip, AND max drawdown
   ≤50%. Miss it and you rank below *every* entry that meets it, whatever your PnL.
   Note the scaling trap: dev is 24h, final is 6h — a strategy that trades 48 coins on dev
   trades ~12 on final and **fails the bar**. Target ≥40 coins / ≥800 fills on dev to keep a
   safety margin on final.
3. **Prize eligibility:** net PnL > 0 SOL after all fees. Hold-cash = 0 is the baseline to
   beat; ≤0 wins nothing even if ranked in the top 10.
4. **Determinism:** executed twice, no network; the two action logs must match byte for byte.
   No randomness, no clock, no I/O, iterate only insertion-ordered maps.
5. **Bootstrap 90% interval over coins** sits next to every PnL. Consistent small edge across
   many coins beats one lucky coin. Judge the entry by **net ex-best-coin** and by per-half
   performance, not by headline net.

Hard constraints from `competition.yaml`: max 5 open positions, max order = 1% of real reserve,
max 16 orders/batch, no shorts, no leverage, 2-slot latency. Fees: 95 bps protocol + 30 bps
creator = **1.25% per leg**, plus 5,000 + 100,000 lamports tx fee per order (~0.000105 SOL).
A round trip therefore costs ≈ **2.5% + ~0.0002 SOL** before any price move — at the 0.01 SOL
minimum size the tx fee alone is ~1% per leg, so minimum-size trips need >~4.5% gross move
just to break even. Small-size scalping is fee-dominated by construction.

## 2. Pilot evidence (measured by me with the kit's own tools, local sim port)

| Pilot | Dev net PnL | Fills | Coins | Trips | Win rate | Max DD | Verdict |
|---|---|---|---|---|---|---|---|
| momentum (DEFAULT_PARAMS) | **−9.39 SOL** | 410 | 48 | 80 | 5/80 (6%) | **0.95** | Catastrophic: loses, and **fails the 50% DD cap**; ~12 coins projected on final 6h → also fails the 20-coin bar. 31,162 `insufficient_cash` rejects — the bot keeps issuing buys it cannot afford. |
| reversion (DEFAULT_PARAMS) | **−4.02 SOL** | 2,316 | 198 | 424 | 111/424 (26%) | 0.489 | Loses broadly (net ex-best −4.41 SOL, so not one bad coin). DD barely inside the cap. |
| sniper (DEFAULT_PARAMS) | **−0.49 SOL** | 847 | 353 | — | — | 0.053 | Loses in **both** window halves (−0.142 / −0.348), but small, safe DD, huge breadth. Closest to breakeven by far. |
| hold-cash / equal-weight | 0 / negative | — | — | — | — | — | Hold-cash is the zero bar; equal-weight buy-and-hold on memecoins is structurally negative (median coin goes to ~zero). |

Commands used: `tools/backtest.ts` (momentum), a `/tmp` runner over `tools/sim.ts`
(reversion), `tools/grid.ts '{}'` (sniper). Caveat: these are the kit's **local sim ports**,
not `grade-local` — fee assumptions differ slightly (manifest priority fee 52,174 vs
100,000 lamports in competition.yaml). Treat magnitudes as approximate, directions as real:
**all three pilots are net-negative on dev, and momentum is disqualified on guardrails.**
"Beat the pilots" is a low bar. The real problem is finding *any* positive edge.

Base-rate reality that drives everything below: ~98%+ of pump.fun coins never complete and
the median coin loses most of its value within the hour. Any buy-and-hold loses. Any edge
must come from (a) being early and out fast, before the dump, or (b) catching a rare runner
with stops tight enough that the losers don't eat the win.

## 3. Five genuinely different strategies

### A. Launch sniper, tightened (sniper pilot as base, not copy) — SCORE 7/10
- **How it wins:** Buys in the first ≤3 slots after `CreateEvent`, only launches passing a
  rug filter (creator hasn't sold, creator's own buy inside a sane window, ≤3 distinct
  non-creator buyers — a many-wallet opening is a bundler cluster waiting to dump, real SOL
  in [0.3, 30] SOL). Exits in ≤10 slots or at +15% / −12%, exit at once on creator sell.
  The edge is structural (creator/bundler behaviour), not a fitted price pattern, so it has
  the best chance of surviving onto unseen data. Tiny 0.1 SOL stakes × ~350 coins on dev
  (≈90 on final) = the 20-coin bar cleared with 4× margin, max exposure 5% of capital,
  DD 0.053. Per-coin loss is only −0.0014 SOL (−1.4% of stake) — small filter/exit
  improvements can plausibly flip the sign.
- **Biggest risk:** Adverse selection — you are buying the opening tape, where informed
  sellers dump; 2-slot latency means you buy after the first dump leg. Both dev halves are
  negative, so the "edge" is currently a *smaller loss*, not a profit.
- **Cost:** Low. Pilot + `tools/sim.ts` + `tools/grid.ts` already exist; work is sweeping,
  not building. ~2–3h to a submittable v1.
- **Why it scores highest:** only pilot that is (i) near breakeven, (ii) DD-safe by 10×,
  (iii) breadth-safe by 4×, (iv) built on a structural filter rather than fitted thresholds.

### B. Repaired momentum pyramid — SCORE 4/10
- **How it wins:** Buys mature curves (age ≥500 slots) showing accelerating net inflow,
  several distinct buyers, price near window high; pyramids into strength (0.05 → 0.2 SOL
  adds to 2 SOL stake), exits on −20% stop / 30% trail / fade / 1500-slot cap. In theory
  rides the few coins that run for 10+ minutes.
- **Biggest risk:** Empirically it is the worst pilot: 5 wins in 80 trips, −9.39 SOL, DD 0.95.
  On bonding curves "momentum" is usually one wallet pumping and then dumping; pyramiding
  *increases* size into the pump's peak. The 31k `insufficient_cash` rejects show the
  sizing/exposure accounting is broken — 5 positions × 2 SOL stakes = the whole 10 SOL
  deployed at once, so one bad cohort wipes the account. Repair (stake 0.2–0.4 SOL,
  stop 10%, no pyramid, max exposure 2 SOL) would be a different, much tamer bot that keeps
  the name but not the edge.
- **Cost:** Medium — repair + re-sweep of ~10 parameters, then stress testing.
- **Why it loses to A:** needs the largest repair, has the worst measured record, fails two
  guardrails as shipped, and its signal (fitted inflow/price thresholds) is the most
  overfit-prone of the three pilots.

### C. Dip-buy mean reversion with bounce confirmation — SCORE 5/10
- **How it wins:** Buys 30–45% drawdowns from the ~17-min high on strong curves (real SOL
  ≥25) while buyers are still stepping in (≥3 buys in last 6 trades, last trade a buy),
  0.2 SOL tranches to 1 SOL, exits at +20% / −10% / 600 slots. Fades panic sells on coins
  with real liquidity.
- **Biggest risk:** Catching falling knives — on memecoins a "dip" is usually just the way
  down; a 30% drawdown is followed by −90% far more often than by a bounce (26% win rate,
  −4.02 SOL, net ex-best −4.41). The bounce-confirmation filter helps but the base rate is
  against it: reversion assumes stationarity that dying bonding curves don't have.
- **Cost:** Medium — pilot exists but has no sweep tool; builder must add one and sweep
  dd band / take-profit / stop / tranche.
- **Why it loses to A:** loses 8× more than the sniper on dev, DD 0.489 leaves almost no
  safety margin for a worse final window, and its edge (bounce after dip) is regime-fragile.

### D. Completion / migration rider (structural event, no pilot) — SCORE 4/10
- **How it wins:** Only buys curves approaching completion (real SOL near the migration
  threshold) with sustained multi-wallet inflow, riding the run-up into completion; the
  replay closes positions at final reserves, so the trade is the pre-completion momentum,
  not post-migration upside. A genuine structural event, uncorrelated with A/B/C signals.
- **Biggest risk:** **Too few events.** Completions per 6h window are a handful at most —
  it cannot clear the 20-coin bar alone and needs filler trades, which reintroduces the
  problems of A–C. Also the run-up into completion is usually already priced in by the
  time reserves are visibly near threshold, and most near-complete curves still rug.
- **Cost:** High — no pilot, no tooling; needs new completion-threshold research from the
  dataset (measure the real-SOL distribution at `CompleteEvent`) before any build.
- **Why it loses to A:** unproven, low-frequency, bar-incompatible on its own; a good
  *component* (e.g. "hold through completion" as an exit override) rather than a strategy.

### E. Barbell: probe-minimum bar + concentrated breakout rider — SCORE 5/10
- **How it wins:** Meets the 20-coin bar with minimum-size (0.01 SOL) probe round trips on
  liquid curves (expected cost ≈ 5% × 0.01 × 20 ≈ 0.01 SOL total), and concentrates the
  remaining capital in 1–2 high-conviction breakout riders: curves breaking a 1-hour high
  with real SOL >25 and sustained inflow, 0.5–1 SOL stakes, trailing stop, aiming to catch
  a 3–10× runner whose win pays for all the losers. Right-tail capture is the only math
  that beats the memecoin base rate in expectation.
- **Biggest risk:** The runner may not appear in a given 6h window at all (then the entry
  is ~breakeven-minus-probe-cost and ranks on luck), and with max 5 open positions and the
  1%-of-reserve order cap you cannot size into a runner aggressively once it is moving.
  The probe leg is pure cost if the rider leg finds nothing.
- **Cost:** Medium-high — two subsystems (probe pacer + breakout detector) plus the
  interaction (capital allocation between them) to tune.
- **Why it loses to A:** higher variance, unproven on dev (no pilot, no numbers), and its
  expected value hinges on a low-probability event inside one 6h window. A is a *repeatable
  small edge*; E is a lottery ticket with a cheap entry fee.

## 4. THE PICK — Strategy A: tightened launch sniper ("Sniper+")

**Buy rug-filtered launches in their first slots, stake 0.05–0.10 SOL, exit fast
(+TP / −SL / ≤10–15 slots / creator-sell), with at most ONE confirmed add on a winner
(price up ≥5% from entry AND net flow still positive) — and nothing else.**

Why A wins over the rest: it is the only candidate that is simultaneously near breakeven,
guardrail-safe with a wide margin, breadth-safe with a wide margin, and built on a
structural filter (creator/bundler behaviour) rather than fitted price thresholds. Every
other candidate either loses badly on dev (B, C), cannot clear the 20-coin bar alone (D),
or bets the entry on a low-probability event (E). The realistic path to a paid place is
not a brilliant new signal — it is taking the least-bad pilot and squeezing its −1.4%
per-coin loss to positive with better filters and exits, while keeping its safety margins.

## 5. What must stay locked across the whole entry

- **Determinism:** pure function of batches; no `Date.now`, no `Math.random`, no I/O,
  iteration only over insertion-ordered maps; identical inputs → byte-identical action log.
- **Risk limits:** max 5 open positions; per-coin stake ≤0.10 SOL; max total exposure ≤1 SOL
  (10% of capital); never send an order the bot cannot afford (the momentum pilot's 31k
  `insufficient_cash` rejects must be zero — check `rejected` in every backtest run).
- **Exit rules (non-negotiable, set before any entry):** hard stop-loss, take-profit,
  max-hold in slots, exit-on-creator-sell. No "hold and hope" override except the
  completion ride (D as an exit override only, off by default unless the sweep proves it).
- **Position sizing:** fixed stake per coin (no Martingale, no sizing up after losses);
  the single add is allowed only on a confirmed winner, never to average down.
- **20-coin bar:** target ≥40 distinct coins and ≥800 fills on the 24h dev window (≈90
  coins / ≈210 fills projected on final 6h). If a parameter change drops dev coins below
  40, reject it even if net PnL rises.
- **Drawdown cap:** target dev max DD ≤0.20 (2.5× margin under the 0.50 cap); reject any
  setting with dev DD >0.30.
- **Fee honesty:** every candidate setting is scored at 1× fees AND at 2× fees
  (`backtest.ts` prints both); a setting that is only profitable at 1× fees is rejected.

## 6. Win condition (the build must hit all of these on dev before submitting)

1. Net PnL **> 0 SOL** on the dev window, **and** net ex-best-coin > 0, **and** both window
   halves positive (sniper `grid.ts` prints `[h0 h1]`).
2. ≥40 coins, ≥800 fills, max DD ≤0.20 on dev.
3. `grade-local --stress 20`: median ≥ 0 and fewer than half the stress copies losing money;
   dev score not in the top decile of stress copies (else it leans on this window's coins).
4. Net PnL at 2× fees still > 0 (fee-robustness), and zero `insufficient_cash` rejects.
5. `makefun check` passes on the repo + transcript bundle before submit.

If no setting hits (1) after the full sweep, **do not force it** — submit the best
guardrail-safe setting (highest worst-half PnL, DD ≤0.20) rather than an overfit dev
champion. A −0.1 SOL honest entry beats a +2 SOL overfit that collapses on unseen data.

## 7. Concrete next steps for the builder

1. **First runs (do these before writing any new strategy code):**
   - `cd baselines/pilot/sniper && node tools/grid.ts '{}' --kit <kit> --top 3` → baseline
     −0.49 SOL, halves [−0.142 −0.348], 847 fills, 353 mints, dd 0.053 (already measured).
   - `node cli/makefun.mjs grade-local --kit <kit> --bot baselines/pilot/sniper --driver docker`
     to get the authoritative dev score (local sim ports are indicative only).
2. **Sweep (sniper `tools/grid.ts`, one axis at a time, then combine winners):**
   `tpBps [1000,1500,2000,3000]`, `slBps [800,1200,2000]`, `maxAge [2,3,5]`,
   `maxBuyers [2,3,5]`, `minRecentBuyers [0,1,2]`, `minDevBuy [0, 0.05 SOL, 0.2 SOL]`,
   `maxDevBuy [1 SOL, 2.5 SOL]`, `minRealSol [0.3 SOL, 1 SOL]`,
   `maxAdds [0,1]` with `addStepBps [500,1000]` (the one confirmed add),
   `stakeLamports [0.05 SOL, 0.1 SOL]`.
   Rank by **worst half** (`min(h0,h1)`), not headline net; require ex-best-coin > 0.
   Use `--exclude <best-mint-prefix>` to check the winner survives without its best coin.
3. **Guardrails to hard-code:** stake ≤0.10 SOL; maxAdds ≤1; `exitOnDevSell: true`;
   `skipDevSold: true`; keep the fill-splitting pacer (`fillTarget 300`) so the 200-fill
   pace is met even in a quiet final window; cap total exposure at 1 SOL; never emit an
   order when `freeCash < amount + tx`.
4. **Then:** `grade-local --stress 20`; fix any determinism/reject issues; build the repo
   (fresh repo, `main.ts` + vendored SDK + MIT LICENSE + README with the three make.fun
   badges + `.makefun/owner.json` if needed), run `makefun check`, bundle transcripts,
   submit. Max 5 submissions/day — keep at least 2 in reserve for a second attempt if the
   first dev-graded score disappoints.
5. **Do NOT chase B/C/D/E in the remaining time.** If the sniper sweep finds nothing
   positive, the fallback is the best guardrail-safe sniper setting, not a rushed pivot.

## 8. What would make me change the pick

- If `grade-local` shows the sniper at a **much worse** dev score than the local sim
  (−0.49) while reversion grades near breakeven or positive → re-evaluate C, because the
  sim-port gap would mean my evidence was wrong.
- If the sweep finds a **both-halves-positive, ex-best-positive** momentum or reversion
  setting with DD ≤0.20 → that candidate beats A on the actual criterion (positive edge,
  not smaller loss) and should be picked.
- If the sniper sweep shows its loss is **concentrated in the first 2 slots** (latency
  adverse selection) and no filter fixes it, while a `minAge 10–30` variant (buy the
  *second* wave, not the launch) turns positive in both halves → pick the delayed-entry
  variant of A.
- If no sniper setting gets both halves positive but E's breakout rider (built as a
  1-hour experiment) shows a both-halves-positive, ex-best-positive result → switch to E,
  keeping A's probe pacer for the 20-coin bar.
