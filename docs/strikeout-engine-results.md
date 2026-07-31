# Strikeout Engine — Backtest Log

Every model version gets one blind test against the 2025 holdout and its result
is recorded here permanently, win or lose. Data: 917 games / 23,018 real book
lines snapshotted ~35 min pre-game across 92 sampled 2024–2025 dates; ground
truth from 2,475 actual starts; features strictly point-in-time from full-season
daily logs. Flat 1-unit stakes, best price across books, pushes refund.

## v1 — pure model (2026-07-31)

Trailing K-per-out (shrunk to league) × expected outs × opponent lineup
K-tendency, Poisson distribution. Grid tuned on 2024 only, frozen on 2025.

| Split | Bets | Units | ROI |
|---|---|---|---|
| 2024 train | 608 | +14.65 | +2.41% |
| **2025 holdout** | **648** | **−24.03** | **−3.71%** |

**FAIL.** Losses concentrated in giant-disagreement bets (model 54% on an
Under priced +330). When the model and the market disagree hugely, the market
is right — those are model errors, not book errors.

## v2 — market-anchored (2026-07-31)

Same skill model, but betting probability = 0.35 × model + 0.65 × no-vig
market probability, and any offer with EV > 25% is refused as presumed model
error. Same frozen-config discipline.

| Split | Bets | Units | ROI |
|---|---|---|---|
| 2024 train | 202 | +14.67 | +7.26% |
| **2025 holdout** | **214** | **−7.96** | **−3.72%** |

**FAIL.** Same signature: surviving bets still skew toward Unders on elite
strikeout pitchers (Skenes, Crochet, Strider, Burns). Diagnosis: shrinking a
10-start box-score K rate toward league average systematically underrates true
bat-missing talent — information the books price via pitch-level skill that box
scores can't see.

## v3 — top-down consensus-outlier (2026-07-31)

No prediction at all: for each half-K line quoted by 3+ books, the no-vig
consensus across books is truth; bet any single book pricing a side ≥2%
better than that consensus (i.e., an off-market/stale quote).

| Split | Bets | Units | ROI |
|---|---|---|---|
| 2024 train | 5 | −0.59 | −11.8% |
| 2025 holdout | 5 | +2.05 | +41% |

**INCONCLUSIVE — and that's the finding.** At 35 minutes before first pitch,
qualifying off-market quotes essentially don't exist (5 per season across ~900
games): US books copy each other into the close. The exploitable moment for
stale-line sniping is intraday — when a lineup scratch or weather news moves
one book before the others — which a single pre-game snapshot cannot capture,
and which multi-snapshot historical data would cost ~3× the credit budget to
reconstruct.

## v4 — Statcast skill anchor + fitted NB (2026-07-31)

Shrinkage target switched from league mean to each pitcher's OWN prior-season
Statcast K% (Baseball Savant leaderboard, 657/663 pitchers per season
ingested); trailing window widened to 15 starts; NB dispersion fitted on
2024 outcomes by log-likelihood; grid re-tuned on 2024 only; one blind 2025
shot.

| Split | Bets | Units | ROI |
|---|---|---|---|
| 2024 train | 132 | −6.33 | −4.8% |
| **2025 holdout** | **152** | **+0.14** | **+0.09%** |

**BREAK-EVEN — NOT AN EDGE.** The Statcast fix worked as diagnosed: holdout
went from −3.7% (v2) to ~0.0% (v4), confirming elite-arm underrating was the
main modeling error. But break-even against near-closing lines means the
model now agrees with the market rather than beating it — and the train
split was itself negative (no config with ≥100 train bets was profitable).
**Do not bet this model.** The trajectory (−3.7% → 0.0%) says model quality
improved; it does not say money exists here.

## Standing conclusions

1. **Do not bet this model.** Neither version survives out-of-sample against
   near-closing lines. The books' strikeout pricing 35 minutes before first
   pitch is sharper than a box-score-only model.
2. The infrastructure is permanent and free to re-run: datasets are owned,
   a full train/holdout backtest executes in ~2 seconds at zero credit cost.
3. **Two live tracks remain, both funded by data we already own:**
   - **Track A — Statcast v4:** pitch-level skill inputs (whiff rate, CSW%)
     are the mechanistic fix for the v1/v2 failure signature (underrating
     elite arms). Free data, substantial build, ONE holdout shot.
   - **Track B — live intraday outlier watchdog:** the props feed already
     refreshes every 30 minutes across 30+ books. Log every moment one book
     lags the live consensus, paper-grade those alerts nightly on the
     scoreboard, and let weeks of forward evidence decide — zero credits,
     zero betting risk, tests exactly what the historical snapshots can't.
4. **Honesty guard:** the 2025 holdout has been consulted three times (v1,
   v2, v3). Each look erodes its blindness. Track A gets designed on 2024
   evidence alone and receives one holdout shot; Track B is forward-tested on
   new data only. If both fail, the finding is "no retail edge in this market
   with our data" — and that gets published here, not buried.
