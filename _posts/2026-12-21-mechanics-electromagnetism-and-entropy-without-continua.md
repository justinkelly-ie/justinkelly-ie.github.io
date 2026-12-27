---
layout: post
title: "Arc II.1 — Mechanics, Electromagnetism, and Entropy Without Continua (Laws 1–22)"
date: 2026-12-21 10:30:00 +0000
---

Classical mechanics, Maxwell electrodynamics, and statistical thermodynamics are traditionally taught through differential equations over $\mathbb{R}^n$ and transcendental Boltzmann factors $\exp(-E/kT)$. In Layer 5 ([`FinSc-Action-Dynamics`](https://github.com/justinkelly-ie/FinSc-Action-Dynamics)), Laws 1–22 express variational mechanics, astrodynamics, relativistic fields, and entropic irreversibility using zero new data types—composing `Box`, `PolyNumber`, and `Proportion` directly.

<!--more-->

*Arc II: The 91 Laws of Physics · Part 1 of 3 (Series 6 of 8) · Prev: [Arc I.5 — The First Five Ticks of the Universe]({% post_url 2026-12-21-the-first-five-ticks-parameter-free-3p1d-emergence %}) · Next: [Arc II.2 — From No-Cloning to Pentaquarks]({% post_url 2026-12-21-from-no-cloning-to-pentaquarks-quantum-lattice-and-nuclear-laws %})*

## 1. Action, Chromogeometry, and Galactic Orbits Without Differential Calculus (Laws 1–8c)

Numerical ODE integrators routinely drift off conserved energy surfaces because discrete time-stepping breaks the exact cancellation of continuous variations. Without a constructive principle of stationary action, orbital mechanics and ray optics degenerate into floating-point approximations.

`FinSc-Action-Dynamics` replaces continuum calculus with exact multiset differences and projective ratios. Stationary action cancellation (`varyStepAction`) reduces `+delta - delta` to `0`, integer kick-drift-kick leapfrog stepping preserves phase volume against contact dissipation, and chromogeometric Pythagorean triads ($Q_R^2 + Q_G^2 = Q_B^2$) unify with rational Kepler ($T^2 - a^3 = 0$) and Snell ($n_1^2 s_1 = n_2^2 s_2$) laws. Extending to astrodynamics, 3-torus minimum-image wrapping conserves two-body momentum, galactic core+halo crossovers flatten rotation curves, and projective multi-lens deflection composes without angles—all verified in [`VariationalAndSymplectic.md`](https://github.com/justinkelly-ie/FinSc-Action-Dynamics-Wiki/blob/main/Library/Wiki/Mechanics/VariationalAndSymplectic.md), [`ChromogeometryAndOptics.md`](https://github.com/justinkelly-ie/FinSc-Action-Dynamics-Wiki/blob/main/Library/Wiki/Mechanics/ChromogeometryAndOptics.md), and [`ToroidalAndGalacticDynamics.md`](https://github.com/justinkelly-ie/FinSc-Action-Dynamics-Wiki/blob/main/Library/Wiki/Mechanics/ToroidalAndGalacticDynamics.md).

Orbital and optical laws thereby stand as universal symbolic polynomial identities (`polyVar` in $\mathbb{Z}[x_0, \dots, x_{n-1}]$) verified at `QTT 0`—distinct from fixed-constant or multi-step trace witnesses—with zero numerical tolerances.

## 2. Gauge Loops, Electromagnetic Duality, and Wave Cavities (Laws 9–14)

Vector calculus on $\mathbb{R}^3$ makes electromagnetic gauge invariance, relativistic boost covariance, and cavity dispersion look inseparable from partial derivatives and curl operators. Yet on any finite lattice, gauge redundancy and flux conservation are fundamentally combinatorial.

Across Laws 9–14, discrete Poynting cells enforce energy continuity and toroidal closure, while shifting link potentials leaves plaquette circulation invariant and cancels solenoidal flux over closed surfaces. Quarter-turn electric-magnetic duality (`emDualTurn`) preserves field quadrance, `(2+1)D` traceless EM matrices remain invariant under symbolic unimodular boosts, dielectric optical transfer stacks multiply determinants cleanly, and transverse-traceless gravitational waves carry exact negative quadrupole power loss ($-\dddot{Q}^2 \le 0$). Multipole `PolyNumber` derivatives (`derivePoly`), regularized $(3+1)$D inverse-quartic Casimir parallel-plate pressure (`casimirPlatePressureProp`, $-C_{\text{Cas}} / d^4$), Alfvén MHD waves, and CMB plasma decoupling are audited in [`PotentialsGaugeAndDuality.md`](https://github.com/justinkelly-ie/FinSc-Action-Dynamics-Wiki/blob/main/Library/Wiki/Electromagnetism/PotentialsGaugeAndDuality.md), [`RelativisticFieldsAndOptics.md`](https://github.com/justinkelly-ie/FinSc-Action-Dynamics-Wiki/blob/main/Library/Wiki/Electromagnetism/RelativisticFieldsAndOptics.md), and [`DispersionCavitiesAndPlasma.md`](https://github.com/justinkelly-ie/FinSc-Action-Dynamics-Wiki/blob/main/Library/Wiki/Electromagnetism/DispersionCavitiesAndPlasma.md).

Discrete flux balance and unimodular determinants thus capture the exact algebraic core of Maxwell and wave-cavity physics without continuum vector analysis.

## 3. Entropy, Fluctuations, and Renormalization Without Exponentials (Laws 15–22b)

Statistical mechanics seems impossible without $\exp(-E/kT)$ and $\ln Z$: how can a finite-arithmetic framework recover Legendre entropy derivatives, subsystem partition factorization, or renormalization group flow?

By encoding thermodynamic spectra as `PolyNumber`s (`RecBox BoxInt`) and evaluating homogenized fugacity ratios in `Proportion`, `FinSc-Action-Dynamics` avoids transcendental functions completely. In `freeEnergyTempPoly`, Helmholtz free energy $F(T) = U - S T$ is a `PolyNumber` whose algebraic derivative `derivePoly` recovers $-S = dF/dT$ directly, while monotone entropic cascades telescope cleanly. Subsystem partition polynomials multiply (`zA * zB`) to yield exact mean-energy additivity (`meanEnergyProp`), alongside Jarzynski work bounds, Crooks path reversal, Onsager reciprocity, Landauer erasure conservation, and `2x2` plaquette renormalization fixed points verified in [`FreeEnergyAndEntropicArrow.md`](https://github.com/justinkelly-ie/FinSc-Action-Dynamics-Wiki/blob/main/Library/Wiki/Thermodynamics/FreeEnergyAndEntropicArrow.md), [`FluctuationsAndPartitions.md`](https://github.com/justinkelly-ie/FinSc-Action-Dynamics-Wiki/blob/main/Library/Wiki/Thermodynamics/FluctuationsAndPartitions.md), and [`InformationAndRenormalization.md`](https://github.com/justinkelly-ie/FinSc-Action-Dynamics-Wiki/blob/main/Library/Wiki/Thermodynamics/InformationAndRenormalization.md).

<details>
  <summary><strong>View Verified Idris 2 Source on GitHub: ThermodynamicsAndInfo.idr (L42–L67)</strong> (click to expand)</summary>
  <br>
  <script src="https://emgithub.com/embed-v2.js?target=https%3A%2F%2Fgithub.com%2Fjustinkelly-ie%2FFinSc-Action-Dynamics%2Fblob%2Fmain%2Fsrc%2FFinScActionDynamics%2FThermodynamicsAndInfo.idr%23L42-L67&style=atom-one-light&type=code&showBorder=on&showLineNumbers=on&showFileMeta=on&showFullPath=on&showCopy=on"></script>
</details>

Having recast mechanics, electromagnetism, and thermodynamics into pure `Box` and `PolyNumber` identities, [Arc II.2 — From No-Cloning to Pentaquarks]({% post_url 2026-12-21-from-no-cloning-to-pentaquarks-quantum-lattice-and-nuclear-laws %}) takes the exact same primitives into quantum gates, topological lattice defects, and exotic multiquark confinement.
