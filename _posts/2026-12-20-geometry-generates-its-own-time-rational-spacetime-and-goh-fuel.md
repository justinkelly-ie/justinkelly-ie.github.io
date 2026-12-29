---
layout: post
title: "Arc I.3 — Geometry Generates Its Own Time: Rational Trigonometry, Goh Spreads, and Blind Dynamics"
date: 2026-12-20 10:00:00 +0000
---

Standard physics presupposes a fixed spatial grid, transcendental trigonometric functions, and an external clock parameter $t$. Layer 2 ([`FinSc-SpaceTime`](https://github.com/justinkelly-ie/FinSc-SpaceTime)) constructs geometry from division-free projective `Proportion`s, derives causal step budgets internally from Goh spread polynumbers, and evolves a closed `1`-linear universe with zero observer coordinates.

<!--more-->

*Arc I: Core Architecture · Part 3 of 5 · Prev: [Part 2 — Everything Is a Box]({% post_url 2026-12-19-everything-is-a-box-hereditary-multisets-and-polynumbers %}) · Next: [Part 4 — Observing a Closed Universe]({% post_url 2026-12-20-observing-a-closed-universe-without-breaking-it %})*

## 1. Quadrance, Spread, and Three Colors of Metric

Classical geometry relies on Euclidean distance $\sqrt{x^2 + y^2}$ and circular angles ($\sin\theta, \cos\theta$), immediately dragging square roots and transcendental series into even the simplest triangle. Once those irrational functions enter, exact compile-time verification becomes impossible.

`FinSc-SpaceTime` replaces distance and angle with **quadrance** and **spread**—polynomial ratios over nested `Box` bilinear metrics (`blueMetric` for Euclidean space, `redMetric` for Minkowski Special Relativity, and `greenMetric` for null coordinates). Using division-free projective ratios `Proportion` (`[num : den]` excluding `[0 : 0]`), [`SpaceGeometrySpec.md`](https://github.com/justinkelly-ie/FinSc-SpaceTime-Wiki/blob/main/Library/Wiki/SpaceGeometrySpec.md) proves the Spread Law, Cross Law, and Triple Spread Law at `QTT 0` simultaneously across both Euclidean rotations and relativistic Lorentz boosts (`rotorMatrixOn`, `rotatePlanarVector`, `classifyPlaneOn`).

<details>
  <summary><strong>View Verified Idris 2 Source on GitHub: Projective.idr (L12–L38)</strong> (click to expand)</summary>
  <br>
  <script src="https://emgithub.com/embed-v2.js?target=https%3A%2F%2Fgithub.com%2Fjustinkelly-ie%2FFinSc-SpaceTime%2Fblob%2Fmain%2Fsrc%2FFinScSpaceTime%2FGeometry%2FProjective.idr%23L12-L38&style=atom-one-light&type=code&showBorder=on&showLineNumbers=on&showFileMeta=on&showFullPath=on&showCopy=on"></script>
</details>

Geometry thereby becomes pure integer polynomial algebra, preserving exact relativistic invariants across arbitrary compositions with zero rounding drift.

## 2. Goh Spread Polynumbers and Self-Bounded Time Horizons

In most simulations, "time" is an arbitrary loop counter `n : Nat` supplied from outside the physics. Yet in a self-contained universe, the causal budget of an epoch should reflect the structural richness of the state itself rather than an external gas limit.

Layer 2 introduces explicit temporal horizons (`StaticTime`, `BoundedTime`, `WindowedTime`, `OpenFuture`) built directly over Layer 1's Cigler–Herbig Goh spread `PolyNumber` factorization (`spreadZ`, `gohPsiFactor`). From the active support of a multiset state, a spread polynumber factors across its divisor lattice to determine `GohBound` step budgets, driving `paceStreamStep` and fueled `freezeStreamWith -> SolidifiedStream` reductions audited in [`SpaceSterlingSpec.md`](https://github.com/justinkelly-ie/FinSc-SpaceTime-Wiki/blob/main/Library/Wiki/SpaceSterlingSpec.md).

Because global reductions are forbidden on `OpenFuture` streams until frozen to a bounded horizon, the geometry of the state literally generates its own finite proper time.

## 3. Frame-Blind Local Evolution Inside a Linear `Universe`

A common flaw in physical simulations is leaking observer infrastructure—fixed grid walls, camera coordinates, or logging hooks—into the state transition function itself. When the dynamics know how they are being watched, frame invariance is compromised by construction.

Inside `FinSc-SpaceTime`, blind local evolution runs inside a single `QTT 1`-linear `Universe` (`ClosedBox Configuration`) handle using one universal parameter-free quadratic exchange law: retarded `1 / (2D + 1)` causal load, mutual interior pacing, and commutator-driven axis nucleation (`nextEmergentAxis` / `isAxisAlgebraClosed`), packed cleanly via a zero-tag 5-component `Configuration` codec verified in [`SpaceDynamicsSpec.md`](https://github.com/justinkelly-ie/FinSc-SpaceTime-Wiki/blob/main/Library/Wiki/SpaceDynamicsSpec.md).

This strict separation creates a productive dilemma for [Part 4 — Observing a Closed Universe]({% post_url 2026-12-20-observing-a-closed-universe-without-breaking-it %}): if `Universe` is linear and completely blind to frames and observers, how can we ever inspect it without consuming or perturbing it?
