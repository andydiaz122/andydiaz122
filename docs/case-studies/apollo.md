# APOLLO V9.3

[Back to profile](../../README.md) · [Extended portfolio](../portfolio.md) · [Public dashboard](https://andydiaz122.github.io/cpr-table-tennis-website/)

## Problem

Czech Liga Pro table tennis operates at high frequency with thin public research coverage. APOLLO tested whether point-in-time player state and market information could identify small, repeatable bookmaker errors.

APOLLO is a statistical table-tennis system. It does **not** use Panopticon, computer vision, or biomechanical inputs.

**My role:** quantitative researcher, system builder, and live operator.

## System

The public architecture includes:

- a CatBoost ensemble trained on more than 69,000 historical matches;
- a residual formulation predicting bookmaker error rather than raw outcome;
- five-fold probability calibration;
- fractional Kelly sizing;
- a Brier-based dynamic brake;
- walk-forward evaluation and bootstrap analysis.

The private implementation contains proprietary features, thresholds, state-management details, and execution logic that are intentionally excluded here.

## Live deployment

The public dashboard reports the completed deployment:

| Metric | Live result |
|---|---:|
| Capital deployed | $20,000 (personal capital) |
| Resolved bets | 553 |
| Cumulative P&L | +$4,304.38 |
| Win rate | 53.1% |
| Maximum drawdown | $5,127.38 / 18.93% |
| Model Brier | 0.2403 |
| Bookmaker Brier | 0.2423 |

Live betting is paused. The dashboard attributes the pause to sportsbook rate limits; it does not independently establish why those limits were imposed.

## Backtest evidence

| Metric | Out-of-sample result |
|---|---:|
| Test-match universe | 36,908 |
| Qualifying bets | 4,204 |
| ROI per bet | +2.71% |
| Annualized Sharpe | 1.87 |
| Sharpe 95% CI | [-0.29, +4.00] |
| Maximum drawdown | 3.30% |
| Cross-validated Brier | 0.1496 |

The point estimate is positive. The confidence interval crosses zero. Both facts belong in the same sentence.

## Outcome

- point-in-time feature and state design;
- probability calibration and monitoring;
- capital sizing under uncertainty;
- public separation of live and backtest evidence;
- willingness to document and maintain a paused state when operating conditions changed.

## Current limitations

- permanent alpha;
- direct transfer to another sport or venue;
- a biomechanics or computer-vision advantage;
- independently verified causality behind sportsbook restrictions.

Numbers were rechecked against the public dashboard on December 21, 2026.
