# Audit: The Signal — Production Game Model

**Date:** 2026-07-31
**Scope:** The game-prediction model live at trueline-tq.vercel.app (repo `jsae173/trueline-pj`)
**Purpose:** Ground-truth assessment before the from-scratch rebuild in this repo. Every number below comes from a real backtest run against the actual 2026 season — nothing is estimated or fabricated.

---

## 1. Verdict up front

The production game model is **honestly built but does not beat the market on main markets** (moneyline, totals). That is not a bug in the code — it matches the published research consensus: MLB moneyline and totals close efficient, and a public-data model cannot reliably out-price them. One signal survived rigorous validation (closing-line value on early totals leans), and it is being proven forward. The real, reachable edge for a retail-scale bettor is in **player props**, where books cap limits low and price with less care. The rebuild in this repo targets that market — specifically pitcher strikeout props — with a hard validation gate before a single pick ships.

---

## 2. What the production model is

**Architecture** (player-driven run engine, ~2,600 lines across `lib/model/` and `lib/backtest/`):

- **Offense:** projected lineup → BaseRuns team-run estimate per game.
- **Run prevention:** starter (per-start IP/ER history) + bullpen blend, negative-binomial run distributions per team.
- **Starter validation:** confirmed / probable / projection-only / conflict states; rating capped by fallback tier (confirmed player-level = 100 cap, team baseline = 60 cap).
- **Corrections applied and verified:** unearned-run scaling (×1.08 earned→total), moneyline probability shrink (0.6) for calibration, live run-environment calibration (slate mean scaled to league runs-per-game, clamp [0.95, 1.12], disclosed in slate notes), game-time hourly weather, wind resolved against each park's center-field bearing.
- **Data sources:** SportsDataIO (lineups, projections, odds, game logs), MLB Stats API (schedule, probables), Baseball Savant/Statcast (team xwOBA), Open-Meteo (weather), The Odds API (props, 31 books incl. Pinnacle).
- **Integrity gate:** one shared `isPlayGrade` definition (released **and** tier ∈ {play, strong}, i.e. score ≥ 65) enforced at every surface that shows a pick.

## 3. Empirical performance — full-season backtest (~1,600 games)

Point-in-time honest reconstruction: rosters rebuilt from trailing-30-day game logs as of each date (no lookahead), graded against real closing lines.

| Metric | Model | Benchmark | Read |
|---|---|---|---|
| Moneyline pick win% | **52.6%** | Market favorite: 56.3% | Model underperforms just betting favorites |
| Totals vs close win% | **49.0%** | Break-even at −110: 52.4% | Losing rate |
| Model-favored underdogs | **+3.4% ROI** (475 bets) | — | Positive but not statistically significant; watchlist only |
| CLV: market moves toward model's early total lean | **60.4%** of 841 games | 50% null | **Robust — every month ≥ 57%** |

**Strategy scanner:** 13 fixed strategies (ML and totals variants), trained on the first 60% of dates, tested on the holdout 40%. **None survived both splits** except the CLV signal. Early "edges" that looked real died with sample size — totals hit 59% at n=161 and decayed to 49% at n=1,537; model+line-movement agreement went 59.5% at n=37 to 46.1% at n=317. This is exactly the small-sample mirage pattern, and it's why the rebuild carries a mandatory holdout gate.

**What the CLV signal means:** when the model leans on a total early, the market subsequently moves toward the model 60.4% of the time. The model sees something real *before the close* — it just isn't enough, on main markets, to beat the closing price. That signal is being proven forward on the live scoreboard (six recorded pick types graded nightly with CLV).

## 4. Integrity incidents found and fixed (root-cause, not surface patches)

1. **MONITOR-tier leak (caused a real losing bet).** A released-but-49/100 pick carried tier `monitor`, but surfaces filtered on `released` only — it appeared as the #1 play on the homepage. Root fix: single `isPlayGrade` predicate enforced at every consumer (unified ranking, props page, parlays, top props, snapshot cron). Lesson enforced: fix at the definition, never surface-by-surface.
2. **Misleading evidence copy.** "Model projects 2.54 vs line 2.5" shown as *support* for an Under (the distribution's under-probability was 58% — mean vs probability on a skewed distribution). Fix: probability-first copy generated deterministically at render ("Distribution puts X% on Under 2.5"), immune to stale caches.
3. **False-IDLE source panel.** Legacy exact-match feature keys silently zeroed the coverage panel after the engine switchover; replaced with substring predicates so label drift can't blank it again.

## 5. Operational state (as of this audit)

- **The Odds API key deployed on Vercel is quota-starved:** `remaining: 5` credits. The 20K-credit upgrade purchased earlier does **not** appear attached to the deployed key — props and the Sharp Radar are effectively dark until the dashboard key is compared against the Vercel `ODDS_API_KEY` env var and reconciled.
- **Historical odds are locked on the current plan:** the history probe returns HTTP 401 (`historicalAccess: false`). The Strikeout Engine backtest requires historical player-prop lines (available on paid the-odds-api.com tiers at 10× credit cost, props archived from May 2023 at 5-minute snapshots).
- Everything else (SportsDataIO, MLB Stats API, Statcast, Open-Meteo) is active and free/paid-for; Baseball Savant is confirmed reachable from production.

## 6. Decision

**Keep production running as the forward-proving scoreboard** (CLV accrual + nightly grading costs nothing and builds the evidence base). **Do not put money on main-market picks** — the season backtest says they don't clear the vig.

**Build the new system here, from scratch, aimed where the edge actually is:**

### The Strikeout Engine (blueprint)

- **Market:** pitcher strikeout props. Books cap prop limits at $100–500 (vs $10k+ mains) and price hundreds of lines nightly — documented 4–10% edges exist for specialists.
- **Inputs (all free via Statcast/Baseball Savant):** pitcher CSW% and whiff rate by pitch type, velocity trend, rolling 3/7-start windows; opponent lineup strikeout rate vs handedness (a matchup can swing expected K by 1.5–2); park K factor; confirmed lineups.
- **Model:** negative-binomial strikeout distribution built per batter faced, priced against the best available line across 30+ books (line shopping is itself worth ~1–2%).
- **Validation gate (hard, non-negotiable):** train on 2023–24 historical prop lines, holdout 2025–26. Ship only if the holdout is profitable over hundreds of starts against *real closing prop lines*. If it isn't, the finding is "no edge" and that gets reported — no pick ships on vibes.
- **Cost to backtest:** historical calls bill ~10× credits (~10 credits per event snapshot, ~7,000 events for the full span) — priced precisely once historical access unlocks.

### The single blocking item

The Odds API account must be reconciled before the backtest can run: confirm which plan is active and under which email, compare the dashboard API key to the Vercel `ODDS_API_KEY`, update + redeploy if they differ, then re-run the history probe. If it still returns 401 on a genuine paid plan, one month of the tier that includes historical data unlocks the backtest (downgrade after).
