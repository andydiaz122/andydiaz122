# Andrew Diaz

**Applied AI Engineer | Quantitative Researcher | Builder**

I build calibrated machine-learning pipelines, point-in-time quantitative modeling and simulation systems, multi-agent engineering harnesses, and single-camera computer-vision measurement prototypes.

> Working thesis: separate the claim from the code, design the refutation first, and measure the error before scaling.

[Visit AndrewDiaz.io](https://andrewdiaz.io/) · [Explore Panopticon](https://panopticon-live.vercel.app/) · [Review APOLLO V9.3](https://andydiaz122.github.io/cpr-table-tennis-website/) · [View the extended portfolio](docs/portfolio.md)

---

## What I build

- **Applied AI & evaluation infrastructure:** multi-agent engineering workflows, deterministic test suites, local-first simulation harnesses, and upstream open-source agent tooling ([NanoClaw PR #233](https://github.com/affaan-m/ECC/pull/233)).
- **Quantitative pricing & execution systems (private R&D):** point-in-time feature pipelines, antisymmetric gradient-boosted ensembles, Monte Carlo match simulation, adverse-selection controls, and fail-closed CLOB state reconciliation.
- **Panopticon (broadcast CV research):** tests whether a single lawn-tennis broadcast camera can extract decision-useful biomechanical measurements. Current N=1 results support measurement-feasibility claims only; physical ground truth and predictive validity for fatigue, performance, or market outcomes remain unproven.
- **APOLLO V9.3 (table-tennis execution archive):** statistical CatBoost residual model on Czech Liga Pro **table tennis** (no computer vision). Demonstrates the full operating loop from walk-forward validation through calibration, sizing, live personal-capital deployment, monitoring, and a documented paused state.

## Public proof

- **$20,000 personal capital deployed; 553 resolved bets completed; +$4,304.38 cumulative P&L** — APOLLO's archived live record (Feb 26 – Apr 19, 2026; now paused). [Inspect the APOLLO archive](https://andydiaz122.github.io/cpr-table-tennis-website/#live).
- **4,204 qualifying out-of-sample bets; +2.71% ROI/bet; 1.87 annualized Sharpe** — walk-forward backtest evidence, with a 95% Sharpe interval of [-0.29, +4.00]. [Inspect APOLLO validation](https://andydiaz122.github.io/cpr-table-tennis-website/#validation).
- **N=1 candidate depth-axis posture and model-reported kinematics** — single-camera broadcast CV measurement-feasibility prototype; physical ground truth and predictive validity remain open. [Read the Panopticon overview report](https://panopticon-live.vercel.app/research/doc/overview-report).
- **599 upstream additions across six files** — zero-dependency Node.js agent REPL, tests, and docs merged in NanoClaw PR #233. [Inspect the merged pull request](https://github.com/affaan-m/ECC/pull/233).

The [public evidence ledger](docs/public-evidence.md) records the scope, boundaries, and refresh triggers for every headline claim.

---

## Flagship systems

### APOLLO V9.3 — from backtest to live deployment and risk controls

[Open the APOLLO archive](https://andydiaz122.github.io/cpr-table-tennis-website/) · [Read the APOLLO case study](docs/case-studies/apollo.md)

I built APOLLO to predict bookmaker error rather than raw match outcome, calibrate the resulting probabilities, and size positions with fractional Kelly plus a Brier-based brake.

The system deployed $20,000 of personal capital, completed 553 resolved bets, and reported +$4,304.38 cumulative P&L (Feb 26 – Apr 19, 2026). Its out-of-sample backtest reported +2.71% ROI per bet and 1.87 annualized Sharpe with a 95% interval of [-0.29, +4.00]. I publish both because the interval is part of the result.

Live betting is paused after account stake limits ended active placement. The durable evidence is the full operating loop: point-in-time inputs, calibrated estimates, real-capital sizing, monitoring, and a documented paused state.

### Panopticon Live — single-camera broadcast biomechanics research

[Open Panopticon Live](https://panopticon-live.vercel.app/) · [Read the Panopticon report](https://panopticon-live.vercel.app/research/doc/overview-report) · [Read the Panopticon case study](docs/case-studies/panopticon.md)

Panopticon focuses on two difficult outputs:

1. **Candidate depth-axis posture:** an N=1 result indicates a trunk-posture component that an image-plane angle does not capture; its magnitude is not independently certified.
2. **Kinematics with reported uncertainty:** displacement is supported by a synthetic round trip, pending physical ground truth; uncertainty remains model-reported and calibration-dependent.

Built with Python, OpenCV, YOLO11m-Pose, court geometry/homography, Kalman/RTS smoothing, uncertainty propagation, and a Next.js/React evidence interface.

**Current limitation:** the July 2026 report contains zero evidence that observed measurements predict fatigue, performance, or market outcomes. Measurement validation (two-camera ground truth) and predictive validity (N=40 clustered panel) remain separate open gates, and a null remains possible.

---

## Selected public work

### NanoClaw agent REPL

[Inspect NanoClaw PR #233](https://github.com/affaan-m/ECC/pull/233) · [Read the NanoClaw case study](docs/case-studies/nanoclaw.md)

Upstream contribution adding persistent named sessions, dynamic skill loading, Markdown-backed state, a zero-dependency Node.js REPL, automated tests, and documentation (merged February 24, 2026).

### Earlier distributed-systems work

[Inspect the Client-Server System repository](https://github.com/andydiaz122/Client-Server-System-)

An earlier Python project implementing a redundant client-server file system with networking, failure handling, and replicated storage — part of the systems foundation behind my current engineering work.

The [extended portfolio](docs/portfolio.md) organizes additional work as **Now / Shipped / Research / Historical**, including private quantitative systems described only at a public-safe level.

---

## How I work

### Separate the claim from the code

A working pipeline proves that code runs. It does not prove that a measurement is accurate, a feature generalizes, or a strategy is monetizable. I keep those evidence paths separate.

### Design the refutation first

Before expanding a result, I define what would kill it. Panopticon's depth claims face multi-view ground truth. Its downstream thesis faces an N=40 predictive-validity test. APOLLO's backtest reports the confidence interval that weakens the headline estimate.

### Preserve negative results

Failed features, rejected hypotheses, and fault-injection failures narrow the search space. I record them and lock fixes behind regression tests.

<details>
<summary><strong>Technical domains</strong></summary>

#### Applied AI & agent systems

Multi-agent orchestration · evaluation harnesses · orthogonal code review · deterministic test suites · evidence ledgers · zero-dependency CLI/REPL tooling · failure telemetry

#### Quantitative modeling & simulation

CatBoost · probability calibration · Brier scoring · walk-forward & CPCV validation · bootstrap inference · Monte Carlo simulation · Kelly sizing · fail-closed execution reconciliation

#### Computer vision & geometry

Python · OpenCV · YOLO pose estimation · monocular 3D priors · homography · Kalman/RTS smoothing · uncertainty propagation · video pipelines

#### Data & product systems

DuckDB · SQLite · PostgreSQL · Polars · Pydantic · FastAPI · TypeScript · React · Next.js · Astro · WebGL · Vercel · AWS

</details>

---

## Background

I earned a **B.S. in Electrical Engineering** from the **University of Florida** (December 2018), where signal processing and computer systems gave me the foundation to design end-to-end engineering pipelines.

After college, I spent seven years playing professional mid-stakes no-limit hold'em. Poker taught me to separate prediction from calibration, edge from variance, and position size from conviction — habits that directly shape how I design models, risk controls, and evaluation harnesses today.

Based in **Gainesville, Florida**, I am currently focused on applied AI engineering, quantitative modeling systems, and simulation tooling. (Separately, DMG Decisions is an earlier analytics consultancy and DMG Analytics is an independent research concept; neither is presented as a substitute for full-time engineering work.)

## Contact

Open to **Applied AI, ML Systems, Quantitative Engineering**, and technical forward-deployed roles (remote-first, Florida, or relocation for the right team), including scoped paid work trials and research-engineering collaborations.

**Email:** [adiazufgator@gmail.com](mailto:adiazufgator@gmail.com) · **LinkedIn:** [Andrew Diaz](https://www.linkedin.com/in/andrew-diaz-877360124/) · **X:** [@ADiaz_NoLimit](https://x.com/ADiaz_NoLimit) · **Web:** [andrewdiaz.io](https://andrewdiaz.io/)

---

*Evidence sources checked: December 21, 2026. Scope and update triggers are recorded in the [public evidence ledger](docs/public-evidence.md).*
