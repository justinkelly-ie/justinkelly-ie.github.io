---
layout: post
title: "Arc I.1 — The Power of Limits: Sterling Definitions, Quantitative Type Theory, and Finite Science"
date: 2026-12-19 10:00:00 +0000
---

Continuum real numbers and IEEE floating-point arithmetic ([Double](https://idris2docs.sinyax.net/data/base/docs/Data.Double.html)) introduce silent approximation drift that can obscure the exact algebraic structure of a physical model. Restricting mathematics to **Sterling Definitions** (Wildberger) inside Idris 2's **Quantitative Type Theory (QTT)** ([McBride](https://personal.cis.strath.ac.uk/conor.mcbride/PlentyO-CR.pdf), [Atkey](https://bentnib.org/quantitative-type-theory.html), [Brady](https://arxiv.org/abs/2104.00480)) turns physical laws into exact, compile-time-verified invariants across a four-layer core stack (`FinSc-Box`, `FinSc-SpaceTime`, `FinSc-Lens`, `FinSc-Physics`) and its 91-law physics catalog.

<!--more-->

*Arc I: Core Architecture · Part 1 of 5 · Next: [Part 2 — Everything Is a Box]({% post_url 2026-12-19-everything-is-a-box-hereditary-multisets-and-polynumbers %})*

## 1. When Infinite Precision Hides Finite Law

Standard computational science begins with a paradox: it models discrete, finite experiments using infinite-precision real numbers, only to truncate them back into lossy 64-bit floats at runtime. Over thousands of iterations, rounding errors accumulate until numerical noise masks whether a conservation law genuinely holds or merely looks close enough.

Finite Science resolves this by avoiding the use of floating-point doubles, instead adopting **Sterling Definitions**, a foundational principle from Wildberger's finitist mathematics: a mathematical type is only well-defined when it comes with both a decidable **equality** (`Eq`) and a terminating **recognition procedure** (`Dec`). In Idris 2, boundaries are guarded by `recognizeBy` and `toSubsetBy`, ensuring untrusted payloads or malformed states are rejected constructively before entering the core algebra. Every layer in the stack publishes its own Sterling audit on GitHub:
- [`ScienceSterlingSpec.md` (`Finite-Science-Wiki`)](https://github.com/justinkelly-ie/Finite-Science-Wiki/blob/main/Library/Wiki/ScienceSterlingSpec.md)
- [`BoxSterlingSpec.md` (`FinSc-Box-Wiki`)](https://github.com/justinkelly-ie/FinSc-Box-Wiki/blob/main/Library/Wiki/BoxSterlingSpec.md)
- [`SpaceSterlingSpec.md` (`FinSc-SpaceTime-Wiki`)](https://github.com/justinkelly-ie/FinSc-SpaceTime-Wiki/blob/main/Library/Wiki/SpaceSterlingSpec.md)
- [`LensSterlingSpec.md` (`FinSc-Lens-Wiki`)](https://github.com/justinkelly-ie/FinSc-Lens-Wiki/blob/main/Library/Wiki/LensSterlingSpec.md)
- [`PhysicsSterlingSpec.md` (`FinSc-Physics-Wiki`)](https://github.com/justinkelly-ie/FinSc-Physics-Wiki/blob/main/Library/Wiki/PhysicsSterlingSpec.md)

Rather than impoverishing physics, these constructive limits strip away numerical artifacts so that exact conservation, symmetry, and causal structure stand out cleanly.

## 2. Zero at Compile Time, One at Runtime — Quantitative Type Theory as Physics

Even when arithmetic is exact, conventional programming languages allow state to be silently copied, dropped, or mutated during observation—making it easy for a simulation's measurement code to interfere with the system it studies. If a computational model is to mirror physical law, the type system itself should enforce both logical certainty and resource conservation.

Idris 2's **Quantitative Type Theory (QTT)** provides two complementary multiplicities that map directly onto physics. Proofs of algebraic and physical identities are tagged with multiplicity `0`: the compiler checks them via `Refl` during compilation and erases them completely from the runtime binary. Conversely, closed universe handles carry multiplicity `1` (`App1`, `LPair`), guaranteeing at the type level that a live universe state can neither be cloned nor silently discarded.

<details>
  <summary><strong>View Verified Idris 2 Source on GitHub: ScienceSterlingSpec.md (L25–L34)</strong> (click to expand)</summary>
  <br>
  <script src="https://emgithub.com/embed-v2.js?target=https%3A%2F%2Fgithub.com%2Fjustinkelly-ie%2FFinite-Science-Wiki%2Fblob%2Fmain%2FLibrary%2FWiki%2FScienceSterlingSpec.md%23L25-L34&style=atom-one-light&type=code&showBorder=on&showLineNumbers=on&showFileMeta=on&showFullPath=on&showCopy=on"></script>
</details>

By uniting `0`-erased proofs with `1`-linear state handles, QTT turns resource conservation and observational non-interference from informal conventions into compiler-enforced laws.

QTT `0`-erased proofs also support a *residual* view of physical law:

> "Memory is the residue of thought."
> — Daniel Willingham, *Why Don't Students Like School?* (2009, Chapter 3, p. 79)

> "A residue is what is left over of a system after it is exposed to some form of stress."
> — Barry O’Reilly, *Residues: Time, Change, and Uncertainty in Software Architecture* (2024, Chapter 1, p. 7)

In the same sense, an observable physical model is the runtime residue left over after `0`-erased compile-time proofs constrain an underlying mathematical algebra.


## 3. Map of the Diamond DAG (Observer Independence by Construction)

A monolithic physics codebase quickly tangles pure algebra, spacetime coordinates, observer frames, and physical laws into one coupled dependency graph. Worse, if intrinsic physical laws depend on observer packages, measurement infrastructure leaks into the laws themselves.

Finite Science enforces a diamond directed acyclic graph topped by [`Finite-Science`](https://github.com/justinkelly-ie/Finite-Science) and [`ScienceAuditSpec.md`](https://github.com/justinkelly-ie/Finite-Science-Wiki/blob/main/Library/Wiki/ScienceAuditSpec.md), separating intrinsic physics from external observation right above `FinSc-SpaceTime`:
1. **`FinSc-Box` (Layer 1):** Pure signed hereditary multisets, `PolyNumber` arithmetic, and Cigler–Herbig Goh spread divisor factorization, with zero physics terminology.
2. **`FinSc-SpaceTime` (Layer 2):** Rational trigonometry, intrinsic `GohBound` horizons, and frame-blind 4-channel `1`-linear local dynamics.
3. **`FinSc-Lens` (External Observer Branch):** Non-perturbing `ExternalLens` observers (`homogPolyLens`), bounded horizons, and multi-observer linear `Universe` (`ClosedBox Configuration`) experiments branching independently off `FinSc-SpaceTime`.
4. **`FinSc-Physics` -> `FinSc-Action-Dynamics` (Intrinsic Physics Branch):** The observer-independent algebraic operator kernel (`Variational`, `GaugeSpin`, `Conservation`) and `FirstFiveTicks` `0D -> 3+1D` emergence trace, extended directly into the 91-law constructive physics & empirical catalog (`FinSc-Action-Dynamics`).

Each library owns its own companion `*-Wiki` repository of literate proofs and `QuickCheck` suites, so changes to upper layers never invalidate lower-layer guarantees. That architectural discipline raises the foundational question of [Part 2 — Everything Is a Box]({% post_url 2026-12-19-everything-is-a-box-hereditary-multisets-and-polynumbers %}): what single mathematical object is expressive enough to build all four layers from scratch?
