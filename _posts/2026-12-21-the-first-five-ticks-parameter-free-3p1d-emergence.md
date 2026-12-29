---
layout: post
title: "Arc I.5 — The First Five Ticks of the Universe: Parameter-Free 3+1D Emergence and Bound-Matter Residue"
date: 2026-12-21 10:00:00 +0000
---

Why does macroscopic space stabilize at three spatial dimensions and one time dimension rather than growing without bound or requiring a hardcoded `maxDim = 3`? In Layer 4 ([`FinSc-Physics`](https://github.com/justinkelly-ie/FinSc-Physics)), running a closed `App1` universe from the pre-time empty multiset `[]` unfolds `0D -> 1D -> 2D -> 3D` across its first three ticks, closes algebraically under antisymmetric commutators, and channels remaining quadrance into bound-matter residue from Tick 4 onward.

<!--more-->

*Arc I: Core Architecture · Part 5 of 5 · Prev: [Part 4 — Observing a Closed Universe]({% post_url 2026-12-20-observing-a-closed-universe-without-breaking-it %}) · Next: [Arc II.1 — Mechanics, Electromagnetism, and Entropy Without Continua]({% post_url 2026-12-21-mechanics-electromagnetism-and-entropy-without-continua %})*

## 1. From Pre-Time `[]` to `3+1D` Algebraic Closure (Ticks 0–3)

Many toy models of cosmic expansion obtain `3+1` dimensions only by baking `Fin 3` or `maxDim = 3` into the code as an external parameter. A genuinely explanatory model should instead show why dimensional growth **closes naturally** from local algebraic rules.

Tracing a linear `App1` universe from **Pre-Time** (`[]`, `0D`, `Q_act = 0`) under the universal parameter-free law produces a sharp structural sequence:
- **Tick 0 (`t = 0`):** A zero-sum vacuum split (`[] = +10 - 10`) nucleates the first axis `X` (`1D`, `Q_act = 400`, net sum `0`).
- **Tick 1 (`t = 1`):** Directed flux spreads along `X` (`Q_act = 389`, retarded load `2`).
- **Tick 2 (`t = 2`):** The planar commutator `[J, S]` nucleates a second orthogonal axis `Y` (`2D`, `Q_act = 341`).
- **Tick 3 (`t = 3`):** The coupled quaternion commutator `[X, Y] -> Z` nucleates the third axis `Z` (`3D`, `Q_act = 221`), at which point `isAxisAlgebraClosed` becomes `True`—no further orthogonal generator can open.

Every step is documented and verified across [`FirstFiveTicksSpec.md`](https://github.com/justinkelly-ie/FinSc-Physics-Wiki/blob/main/Library/Wiki/FirstFiveTicksSpec.md), [`DimensionalExpansion.md`](https://github.com/justinkelly-ie/FinSc-Physics-Wiki/blob/main/Library/Wiki/Ticks/DimensionalExpansion.md), and individual tick chapters [`PreTime.md`](https://github.com/justinkelly-ie/FinSc-Physics-Wiki/blob/main/Library/Wiki/Ticks/PreTime.md) and [`Tick0.md`](https://github.com/justinkelly-ie/FinSc-Physics-Wiki/blob/main/Library/Wiki/Ticks/Tick0.md)–[`Tick5.md`](https://github.com/justinkelly-ie/FinSc-Physics-Wiki/blob/main/Library/Wiki/Ticks/Tick5.md).

<details>
  <summary><strong>View Verified Idris 2 Source on GitHub: FirstFiveTicksSpec.md (L20–L32)</strong> (click to expand)</summary>
  <br>
  <script src="https://emgithub.com/embed-v2.js?target=https%3A%2F%2Fgithub.com%2Fjustinkelly-ie%2FFinSc-Physics-Wiki%2Fblob%2Fmain%2FLibrary%2FWiki%2FFirstFiveTicksSpec.md%23L20-L32&style=atom-one-light&type=code&showBorder=on&showLineNumbers=on&showFileMeta=on&showFullPath=on&showCopy=on"></script>
</details>

Three spatial dimensions and one causal tick direction thus emerge as a theorem of coupled 2-key commutator closure rather than an arbitrary input parameter.

## 2. Exothermic Freeze-Out — When Expansion Becomes Internal Matter (Ticks 4–5)

Once macroscopic space closes at `3+1` dimensions, the universe still holds active quadrance and causal load. Without a mechanism to redirect that energy, expansion would either stall artificially or blow up.

At **Tick 4** and **Tick 5** (charted in the [`FinSc-Physics-Wiki` README](https://github.com/justinkelly-ie/FinSc-Physics-Wiki/blob/main/README.md)), active radiation quadrance cools (`Q_act: 221 -> 86 -> 77`) while exothermic condensation locks `8` balanced bound-matter residue entries (`Q_res = 76` across `X` and `Y`), preserving net sum `0` and balanced dipoles throughout. Across amplitude scales, a single-quantum seed (`amp = 1`) stays a linear `1D` wave with zero residue, whereas macroscopic seeds (`amp = 10` to `10000`) all unfold `0D -> 1D -> 2D -> 3D` and condense scale-invariant bound-matter residue.

Dimensional freeze-out and particle condensation therefore turn out to be two sides of the same algebraic phase transition.

## 3. Variational Action, Spin Holonomy, and Conservation — Bridge to the 91 Laws

From this `3+1D` multiset substrate, Layer 4 (`FinSc-Physics`) extracts the core machinery of mathematical physics without leaving exact integer and rational algebra:
- **`Variational`:** Discrete stationarity cancellation, exact integer kick-drift-kick leapfrog integration, and sparse `Space n` reversible wave stencils.
- **`GaugeSpin`:** Coordinate-free `2`-key planar blocks (`planarBlockOn` / `planarBlock`), coupled quaternion units (`quatUnitI`, `quatUnitJ`, `quatUnitK`), grade-flip spinors, and closed-loop frame-relabeling holonomy.
- **`Conservation`:** Antisymmetric network currents (`[diag(V), G]`), doubly-stochastic `isMagicBoxOn` operators, and exact `PolyNumber` partition ratios.

These proofs are audited in [`PhysicsAuditSpec.md`](https://github.com/justinkelly-ie/FinSc-Physics-Wiki/blob/main/Library/Wiki/PhysicsAuditSpec.md), [`PlanarAndSpinAlgebraSpec.md`](https://github.com/justinkelly-ie/FinSc-Physics-Wiki/blob/main/Library/Wiki/PlanarAndSpinAlgebraSpec.md), and [`PhysicsSterlingSpec.md`](https://github.com/justinkelly-ie/FinSc-Physics-Wiki/blob/main/Library/Wiki/PhysicsSterlingSpec.md). Together, `FinSc-Box`, `FinSc-SpaceTime`, `FinSc-Lens`, and `FinSc-Physics` complete **Arc I**—and raise the natural sequel for [Arc II.1 — Mechanics, Electromagnetism, and Entropy Without Continua]({% post_url 2026-12-21-mechanics-electromagnetism-and-entropy-without-continua %}): can we build **91 constructive laws of physics and 10 CODATA/PDG/Fermilab/Planck empirical benchmarks** ([`FinSc-Action-Dynamics-Wiki`](https://github.com/justinkelly-ie/FinSc-Action-Dynamics-Wiki/blob/main/README.md)) on top of this observer-independent operator kernel with **zero new data types**?
