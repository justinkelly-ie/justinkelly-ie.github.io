---
layout: post
title: "Arc I.2 — Everything Is a Box: Signed Hereditary Multisets and Exact PolyNumbers"
date: 2026-12-19 18:00:00 +0000
---

Scientific software typically fragments its ontology across separate types for scalars, vectors, matrices, polynomials, and graphs. Layer 1 ([`FinSc-Box`](https://github.com/justinkelly-ie/FinSc-Box)) replaces them all with one height-cached, zero-pruning signed multiset container (`Box v k` and recursive `RecBox c`) where `[+1, -1] = []` cancellation does the algebraic heavy lifting before a single physics assumption is introduced.

<!--more-->

*Arc I: Core Architecture · Part 2 of 5 · Prev: [Part 1 — The Power of Limits]({% post_url 2026-12-19-the-power-of-limits-sterling-definitions-and-qtt %}) · Next: [Part 3 — Geometry Generates Its Own Time]({% post_url 2026-12-20-geometry-generates-its-own-time-rational-spacetime-and-goh-fuel %})*

## 1. One Container, Zero Physics Leakage

Most numerical libraries bake domain assumptions—such as fixed `3D` coordinate vectors, complex floating-point arrays, or particle tags—directly into their foundational data structures. Once those assumptions live at the bottom of the stack, every downstream experiment inherits hidden constraints that are nearly impossible to disentangle.

`FinSc-Box` keeps Layer 1 strictly domain-free by parameterizing a single AVL-balanced multiset `Box v k` over an ordered key `k` and a `ZeroGroup` multiplicity weight `v` (`BoxInt` for signed integers, `SignedBit` for balanced ternary polarity, or `MultisetBit` for $\mathbb{Z}_2$ parity). Whenever opposite weights meet at the same key, `[+1, -1] = []` prunes the entry automatically back to `BoxLeaf` (`[]`), ensuring every multiset has a unique canonical representation verified in [`BoxSterlingSpec.md`](https://github.com/justinkelly-ie/FinSc-Box-Wiki/blob/main/Library/Wiki/BoxSterlingSpec.md) and [`BoxCoreSpec.md`](https://github.com/justinkelly-ie/FinSc-Box-Wiki/blob/main/Library/Wiki/BoxCoreSpec.md).

By minimizing the ontology to one zero-pruning container, every conservation law later built on top becomes a structural consequence of multiset cancellation rather than a hand-maintained invariant.

## 2. Nesting Without Matrices — Parent-Child `Box`es and Hereditary `RecBox`

Once vectors are just multisets over coordinate keys, it is tempting to introduce separate `Matrix`, `Tensor`, and `Graph` records to represent linear operators and interactions. Yet adding bespoke wrapper types forces every library layer to reimplement equality, addition, scaling, and serialization.

Instead, `FinSc-Box` obtains operators of arbitrary rank simply by nesting `Box` inside `Box`: a parent-child `Box (Box v b) a` maps row keys `a` to sparse column multisets `Box v b`. Matrix multiplication (`composeNested`), transposition (`transposeNested`), diagonal/off-diagonal splitting (`partitionDiagOffNested`), Kronecker products (`kroneckerNested`), and exact determinants (`detOn`) all emerge as pure multiset reductions, while recursive `RecBox c` supports arbitrarily deep hereditary trees and hyper-operations (`hyperOp` `+`, `*`, `^`) audited in [`BoxPropertySpec.md`](https://github.com/justinkelly-ie/FinSc-Box-Wiki/blob/main/Library/Wiki/BoxPropertySpec.md) and [`BoxBench.md`](https://github.com/justinkelly-ie/FinSc-Box-Wiki/blob/main/Library/Wiki/BoxBench.md).

Matrix algebra and hereditary tree rewriting thus collapse into two views of the exact same multiset structure, eliminating an entire tier of redundant types.

## 3. PolyNumbers and Symbolic Multivariate Rings as Multisets

Polynomials are usually implemented as dense coefficient lists or symbolic expression trees, which require separate normalization passes and custom evaluators. Yet a univariate polynomial $\sum_{d \ge 0} c_d \alpha^d$ is nothing more than a finite multiset of monomial degrees weighted by integer coefficients.

In `FinSc-Box`, `PolyNumber` is not a new `data` type at all—it is literally `RecBox BoxInt`. Multiset union (`+`) adds polynomials, Cauchy convolution (`*`) multiplies them, `derivePoly` computes exact algebraic derivatives, and `recognizePolyNumber` certifies canonical non-negative monomial keys at the Sterling boundary. Better still, indexing `Box BoxInt` by the additive coordinate monoid `Space n` turns `Box BoxInt (Space n)` directly into the sparse multivariate polynomial ring $\mathbb{Z}[x_0, \dots, x_{n-1}]$ via `polyVar`—allowing downstream physical identities to be proved **universally for all symbolic inputs** via `QTT 0` kernel normalization (`Refl`) rather than merely tested on single numeric examples.

<details>
  <summary><strong>View Verified Idris 2 Source on GitHub: PolyNumber.idr (L15–L45)</strong> (click to expand)</summary>
  <br>
  <script src="https://emgithub.com/embed-v2.js?target=https%3A%2F%2Fgithub.com%2Fjustinkelly-ie%2FFinSc-Box%2Fblob%2Fmain%2Fsrc%2FFinScBox%2FPolyNumber.idr%23L15-L45&style=atom-one-light&type=code&showBorder=on&showLineNumbers=on&showFileMeta=on&showFullPath=on&showCopy=on"></script>
</details>

With `Box`, nested `Box`, and `PolyNumber` in place as pure domain-free algebra, [Part 3 — Geometry Generates Its Own Time]({% post_url 2026-12-20-geometry-generates-its-own-time-rational-spacetime-and-goh-fuel %}) shows how these multisets generate rational geometry, relativistic boosts, and intrinsic time without trigonometry or external clocks.
