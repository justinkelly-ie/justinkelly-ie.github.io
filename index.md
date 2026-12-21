---
layout: home
---

FinSc (Fininte Science) is a collection of maths & science-focused libraries written in [Idris2](https://arxiv.org/abs/2104.00480) (Brady 2021). The math, science, and compute choices are interrelated; maths is limited to what can be defined with Sterling Definitions, which requires Equality and Recognition (a terminating procedure defining the type). 

This view of maths 'fits in' to the Idris2 dependantly-typed language model, leading to a view of science that is constrained by the consequences. We find that, rather than restricting our view of science, maths and compute, these 'limits' free us from approximations that would otherwise accummulate and come to dominate the results of calculations, obscuring the underlying mathmatical model.
#### Physics Model
We demonstrate the utility of this approach with four libraries that model the 'first few ticks' of a scaled down physical Universe. The model uses:
1. Box - the type of elements the universe is constructed from.
2. SpaceTime - The dynamics of the universe model.
3. Lens - the ability to oveserve the universe model.
4. Physics - observations of the universe, through the lens.

This is sufficient to prove the laws of physics in the model. 
Laws are modelled as proofs. Proofs in Idris2, use Quantative Type Theory (QTT). In QTT, proofs can be checked at complile time (when the program is building), erased at runtime (when the program is running).
