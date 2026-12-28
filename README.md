Andrew Diaz
===========

**Engineer | Quantitative Researcher | Poker Pro**

I build machine-learning pipelines, quantitative trading and simulation systems, multi-agent engineering tooling, and computer-vision pipelines.

[andrewdiaz.io](https://andrewdiaz.io/) · [Panopticon](https://panopticon-live.vercel.app/) · [Table Tennis Quant System](https://andydiaz122.github.io/cpr-table-tennis-website/)<br>[Event Contract Failure Modes](https://andrewdiaz.io/notes/event-contract-failure-modes) · [internet-city-public](https://github.com/andydiaz122/internet-city-public) · [Extended Portfolio](docs/portfolio.md)

**DataTenn** · Head-to-head tennis pricing, market depth and match simulations (2:11)

https://github.com/user-attachments/assets/02294fbd-231f-4155-bb8a-4a70b95c1b8a

**Panopticon** · Pose tracking with serve, forehand and backhand scores (0:08)

https://github.com/user-attachments/assets/62efcf12-947a-4e5d-8eb7-cdaec8226661

[Panopticon showcase](https://panopticon-live.vercel.app/research/doc/prc-biomechanics-pilot)

Systems Built
-------------

### **Table Tennis Quant System**
[Archive](https://andydiaz122.github.io/cpr-table-tennis-website/) · [Case Study](docs/case-studies/apollo.md)

Statistical CatBoost residual model for Czech Liga Pro table tennis with probability calibration, fractional Kelly sizing, and a Brier-based risk brake.

- Live personal-capital deployment (Feb 26 to Apr 19, 2026): $20,000 deployed, 553 resolved bets, +$4,304.38 cumulative P&L. Paused after accounts were stake-limited on Hard Rock Bet and BetOnline.
- Walk-forward backtest: 4,204 qualifying bets, +2.71% ROI/bet, 1.87 annualized Sharpe (95% CI [-0.29, +4.00]).

### Quantitative Pricing and Execution (Private)

Point-in-time pricing, market-making, and execution stack for tennis event contracts (Kalshi CLOB). Covers multiple model families beyond gradient-boosted trees, Monte Carlo match simulation, adverse-selection controls, and fail-closed exchange state reconciliation.

### Panopticon (Broadcast Computer Vision)
[Live Interface](https://panopticon-live.vercel.app/) · [Overview Report](https://panopticon-live.vercel.app/research/doc/overview-report) · [Case Study](docs/case-studies/panopticon.md)

Broadcast computer-vision pipeline for extracting candidate biomechanical measurements (such as trunk depth-lean and knee flexion) and court-plane kinematics from tennis video. Uses RT-DETR and ViTPose for 2D pose estimation, a learned 3D anatomical prior, court homography, and Kalman/RTS smoothing with per-frame position and velocity uncertainty. Current work focuses on two-camera metric validation and multi-match testing.

### Applied AI and Open Source

- **NanoClaw REPL** ([PR #233](https://github.com/affaan-m/ECC/pull/233) · [Case Study](docs/case-studies/nanoclaw.md)): Upstream contribution to `affaan-m/ECC` (merged Feb 24, 2026; +599/-1 across 6 files) adding a Node.js agent REPL with persistent named sessions, startup skill loading, Markdown-backed state, and automated tests.
- **Agent and simulation tooling**: Multi-agent engineering workflows, deterministic test suites, and local-first simulation harnesses.
- **Client-Server System** ([Repo](https://github.com/andydiaz122/Client-Server-System-)): Earlier Python distributed file system with replication and fault-tolerant failure handling.

The proof is in the pudding. Full scope and metric definitions live in the [evidence ledger](docs/public-evidence.md).

Technical Domains
-----------------

- **Applied AI and Agent Systems:** Multi-agent orchestration, evaluation harnesses, orthogonal code review, deterministic test suites, CLI/REPL tooling, failure telemetry
- **Quantitative Modeling and Simulation:** Gradient-boosted trees and multi-family ML models, probability calibration, Brier scoring, walk-forward and CPCV validation, bootstrap inference, Monte Carlo simulation, Kelly sizing, fail-closed execution reconciliation
- **Computer Vision and Geometry:** Python, OpenCV, RT-DETR, ViTPose, monocular 3D priors, court homography, Kalman/RTS smoothing, uncertainty propagation, video pipelines
- **Data and Product Systems:** DuckDB, SQLite, PostgreSQL, Polars, Pydantic, FastAPI, TypeScript, React, Next.js, Astro, WebGL, Vercel, AWS

Background
----------

B.S. in Electrical Engineering, University of Florida (December 2018). Learning hardware and computer-systems fundamentals gave me the base to design and build end-to-end engineering pipelines.

After college, I played professional 6-max no-limit hold'em cash games for seven years. Poker taught me to handle variance and showed me how few people are actually willing to put in the work to reach the top percentile, even among professionals.

Based in Gainesville, Florida.

Contact
-------

[adiazufgator@gmail.com](mailto:adiazufgator@gmail.com) · [LinkedIn](https://www.linkedin.com/in/andrew-diaz-877360124/) · [X](https://x.com/ADiaz_NoLimit) · [andrewdiaz.io](https://andrewdiaz.io/)
