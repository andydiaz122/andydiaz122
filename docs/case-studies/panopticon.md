# Panopticon Live

[Back to profile](../../README.md) · [Extended portfolio](../portfolio.md) · [Live demo](https://panopticon-live.vercel.app/) · [Overview report](https://panopticon-live.vercel.app/research/doc/overview-report)

## Question

Can one ordinary tennis broadcast camera produce biomechanical measurements that are accurate enough—and informative enough—to matter for downstream decisions?

That is two questions, not one:

1. Can the system measure the physical quantity?
2. Does the quantity carry information about fatigue, performance, or outcomes?

Panopticon keeps those claims separate.

**My role:** research lead, computer-vision engineer, and full-stack builder.

## System

Historical broadcast video enters an offline computer-vision pipeline. Player detection, pose estimation, court geometry, temporal smoothing, and uncertainty propagation produce candidate posture and movement measurements. A public research interface exposes both the measurements and their evidence status.

The architecture includes:

- single-camera broadcast ingestion;
- 2D pose and player-state recovery (RT-DETR and ViTPose);
- court-plane geometry and homography;
- monocular 3D priors for posture in the camera's hidden depth axis;
- stride-based displacement estimation;
- Kalman/RTS state smoothing and uncertainty;
- a separate predictive-validity experiment.

## Current result

The July 13, 2026 overview report presents feasibility-grade, N=1 evidence:

- candidate trunk posture was observed in the camera's depth axis at N=1; its magnitude is not independently certified;
- displacement is supported by a synthetic round trip using measured broadcast noise, with physical ground truth pending;
- position and velocity can carry model-reported uncertainty whose value depends on calibration.

These results make the measurement program testable. They do not retire its central risks.

## Current limitations

Panopticon currently has **zero evidence** that biomechanical degradation predicts fatigue or performance.

- The monocular depth result establishes existence, not independently certified magnitude.
- The displacement result is proven in a synthetic round trip using measured broadcast noise, pending physical ground truth.
- Current quantitative results are primarily one-match feasibility evidence.
- A two-camera rig tests sensor accuracy on a sample.
- An N=40 clustered-panel experiment tests generalization and predictive value.
- A technically successful sensor can still fail commercially.

## Outcome

- ambitious computer-vision work can be communicated without inflating the evidence;
- uncertainty should travel with the signal instead of being hidden after smoothing;
- measurement validity and commercial value require different experiments;
- a null result can be designed as a useful outcome rather than treated as project failure.

## Public/private boundary

The demo and overview report are public. Source code, calibration recipes, thresholds, exact signal mathematics, private footage, player identities, and operational deployment details remain private.
