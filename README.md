# Andrew Diaz

**Solo founder of DMG Analytics, building broadcast-video biomechanics data for prediction-market and sports-market researchers.**

I turn ordinary sports footage into candidate measurements that existing datasets do not contain—depth-axis posture, movement with model-reported uncertainty, and other signals a design partner can test against real decisions without installing new hardware.

> Working thesis: when the useful dataset does not exist, build the sensor.

[Visit AndrewDiaz.io](https://andrewdiaz.io/) · [Explore Panopticon](https://panopticon-live.vercel.app/) · [Review APOLLO V9.3](https://andydiaz122.github.io/cpr-table-tennis-website/) · [View the extended portfolio](docs/portfolio.md)

---

## What I'm building

**DMG Analytics** is developing a proprietary data layer for sports prediction. The current technical program, **Panopticon**, asks whether one ordinary lawn-tennis broadcast camera can produce decision-useful biomechanical measurements.

DMG Analytics' current customer hypothesis is prediction-market and sports-market research. Panopticon's public research artifact intentionally makes no betting or trading claim; it is the measurement-validation layer, not evidence that a commercial market signal already exists.

The work is early and deliberately testable. Current results support N=1 measurement-feasibility claims; they do not yet show that the measurements predict fatigue, performance, or market outcomes. A two-camera ground-truth experiment and an N=40 clustered-panel experiment are the next gates.

**APOLLO V9.3** is separate execution evidence from Czech Liga Pro **table tennis**. It is a statistical CatBoost system—not a computer-vision product—and shows how I take a quantitative idea through calibration, sizing, live deployment, monitoring, risk controls, and a documented paused state.

## Public proof

- **$20,000 live capital deployed; 553-bet deployment completed; +$4,304.38 cumulative P&L** — APOLLO's public live record, now paused. [Inspect the APOLLO live record](https://andydiaz122.github.io/cpr-table-tennis-website/#live).
- **4,204 qualifying out-of-sample bets; +2.71% ROI/bet; 1.87 annualized Sharpe** — positive backtest evidence, with a 95% Sharpe interval of [-0.29, +4.00]. [Inspect APOLLO validation](https://andydiaz122.github.io/cpr-table-tennis-website/#validation).
- **N=1 candidate depth-axis posture and model-reported kinematics** — feasibility evidence for a single-camera biomechanics sensor; physical ground truth and predictive validity remain open. [Read the Panopticon overview report](https://panopticon-live.vercel.app/research/doc/overview-report).
- **599 upstream additions across six files** — agent tooling and tests merged in NanoClaw PR #233. [Inspect the merged pull request](https://github.com/affaan-m/ECC/pull/233).

The [public evidence ledger](docs/public-evidence.md) records the scope and refresh trigger for each headline claim.

---

## Flagship systems

### Panopticon Live — broadcast biomechanics research

[Open Panopticon Live](https://panopticon-live.vercel.app/) · [Read the Panopticon report](https://panopticon-live.vercel.app/research/doc/overview-report) · [Read the Panopticon case study](docs/case-studies/panopticon.md)

Panopticon focuses on two difficult outputs:

1. **Candidate depth-axis posture:** an N=1 result indicates a trunk-posture component that an image-plane angle does not capture; its magnitude is not independently certified.
2. **Kinematics with reported uncertainty:** displacement is supported by a synthetic round trip, pending physical ground truth; uncertainty remains model-reported and calibration-dependent.

I built the research system around Python, computer vision, pose estimation, court geometry, homography, Kalman/RTS smoothing, uncertainty propagation, and a Next.js/React evidence interface.

**Current limitation:** the July 2026 report contains zero evidence that the observed degradation predicts fatigue or performance. The measurement and predictive claims face separate experiments, and a null remains possible.

### APOLLO V9.3 — from backtest to live deployment and risk controls

[Open the APOLLO dashboard](https://andydiaz122.github.io/cpr-table-tennis-website/) · [Read the APOLLO case study](docs/case-studies/apollo.md)

I built APOLLO to predict bookmaker error rather than raw match outcome, calibrate the resulting probabilities, and size positions with fractional Kelly plus a Brier-based brake.

The system deployed $20,000 of live capital, completed 553 resolved bets, and reported +$4,304.38 cumulative P&L. Its out-of-sample backtest reported +2.71% ROI per bet and 1.87 annualized Sharpe with a 95% interval of [-0.29, +4.00]. I publish both because the interval is part of the result.

Live betting is paused. The public dashboard attributes the pause to sportsbook rate limits; it does not independently establish the cause. The durable evidence is the full operating loop: point-in-time inputs, calibrated estimates, real-capital sizing, monitoring, and a documented paused state.

AndrewDiaz.io contains an earlier APOLLO snapshot. The public dashboard linked above is the canonical source for current status and metrics.

---

## Selected public work

### NanoClaw agent REPL

[Inspect NanoClaw PR #233](https://github.com/affaan-m/ECC/pull/233) · [Read the NanoClaw case study](docs/case-studies/nanoclaw.md)

My upstream contribution added persistent sessions, dynamic skill loading, Markdown-backed state, a zero-dependency Node.js REPL, tests, and documentation. It was merged in February 2026.

### Earlier distributed-systems work

[Inspect the Client-Server System repository](https://github.com/andydiaz122/Client-Server-System-)

An earlier Python project implements a redundant client-server file system with networking, failure handling, and replicated storage. It shows the systems foundation beneath my current research work.

The [extended portfolio](docs/portfolio.md) organizes additional work as **Now / Shipped / Research / Historical**, including private quantitative systems described only at a public-safe level.

---

## How I work

### Separate the claim from the code

A working pipeline proves that code runs. It does not prove that a measurement is accurate, a feature generalizes, or a strategy is monetizable. I keep those evidence paths separate.

### Design the refutation first

Before expanding a result, I define what would kill it. Panopticon's depth claims face multi-view ground truth. Its downstream thesis faces an N=40 predictive-validity test. APOLLO's backtest reports the confidence interval that weakens the headline estimate.

### Preserve negative results

Failed features, rejected hypotheses, and missed targets narrow the search space. I record them so the next iteration does not repeat the same mistake.

<details>
<summary><strong>Technical domains</strong></summary>

#### Computer vision and geometry

Python · OpenCV · YOLO pose estimation · monocular 3D priors · homography · Kalman/RTS smoothing · uncertainty propagation · video pipelines

#### Quantitative modeling

CatBoost · probability calibration · Brier scoring · walk-forward validation · bootstrap inference · Kelly sizing · market telemetry

#### Data and product systems

DuckDB · SQLite · PostgreSQL · Polars · Pydantic · FastAPI · TypeScript · React · Next.js · Astro · WebGL · Vercel · AWS

#### Agent and evaluation systems

Multi-agent research · orthogonal review · evaluation harnesses · evidence ledgers · cost and failure telemetry

</details>

---

## Founder path

I earned a B.S. in Electrical Engineering from the University of Florida, where signal processing and computer systems gave me the language to build what I could see in my head.

After college, I spent seven years playing professional poker. Poker taught me to separate prediction from calibration, edge from variance, and position size from conviction. Those distinctions now shape how I build and evaluate technical systems.

Today I am based in **Gainesville, Florida**, working across computer-vision research, quantitative modeling, data infrastructure, product engineering, and customer discovery as the solo founder of **DMG Analytics**. Separately, I participate in **DMG Decisions**, an analytics consultancy reflected in earlier personal-site copy; it is not the current DMG Analytics entity or founder structure.

Outside the work, I play tennis and remain active in Gainesville's tennis community after previously volunteering and coaching beginner clinics for over a year. I keep returning to the same question: what valuable signal is present but still unread?

## Work with me

If you operate a prediction-market, sportsbook, or quantitative research workflow and want to test differentiated sports data against real decisions, I would like to compare notes. I am also interested in rigorous biomechanics validation and research-engineering collaborations.

**Contact:** [Andrew Diaz on X / Twitter](https://x.com/ADiaz_NoLimit) · [Andrew Diaz on LinkedIn](https://www.linkedin.com/in/andrew-diaz-877360124/)

[Visit AndrewDiaz.io](https://andrewdiaz.io/) · [Browse Andrew's GitHub](https://github.com/andydiaz122)

---

*Evidence sources checked: July 15, 2026. Scope and update triggers are recorded in the [public evidence ledger](docs/public-evidence.md).*
