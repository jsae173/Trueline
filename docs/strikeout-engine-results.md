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

## Standing conclusions

1. **Do not bet this model.** Neither version survives out-of-sample against
   near-closing lines. The books' strikeout pricing 35 minutes before first
   pitch is sharper than a box-score-only model.
2. The infrastructure is permanent and free to re-run: datasets are owned,
   a full train/holdout backtest executes in ~2 seconds at zero credit cost.
3. **Next lever (v3): Statcast pitch-level skill** — whiff rate, called-strike+
   whiff (CSW%), per-pitch quality — which measures exactly the thing v1/v2
   couldn't see. This was always the blueprint's core input; v1/v2 established
   the baseline and the failure signature it must fix.
4. **Honesty guard:** the 2025 holdout has now been consulted twice. Each
   additional look erodes its blindness, so v3 gets designed on 2024 evidence
   alone and receives one holdout shot. If it fails too, the finding is "no
   retail edge in this market with our data" — and that gets published here,
   not buried.
