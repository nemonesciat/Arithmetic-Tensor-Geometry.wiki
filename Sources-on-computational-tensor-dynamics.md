# Sources on computational tensor dynamics

[[Paper XXI Accessible invariants]] · [[Can one measurement be discarded]] · [[Literature watch]]

## Prior results and their role

| Literature | What we use or compare |
|---|---|
| [Barrett et al., Complexity of reachability problems for finite discrete dynamical systems](https://doi.org/10.1016/j.jcss.2006.03.006) | Background on computational complexity for finite dynamical systems. Reaching a target and remaining in an output kernel forever are different decisions. |
| [Goles, Montealegre, Salo and Törmä, PSPACE-Completeness of Majority Automata Networks](https://arxiv.org/abs/1501.03992) and [Perrot, Sené and Tapin, §4.1](https://arxiv.org/pdf/2503.04591) | Iterated Boolean circuit reductions. The simulation idea is established. XXI gives a synchronous homogeneous realization with explicit initialization. |
| [Gramlich, Probabilistic and Nondeterministic Unary Automata, pp. 5–6](https://ggramlich.github.io/Publications/unaryMFCS03.pdf) | Explains the prime-cycle encoding of satisfiability following Stockmeyer and Meyer. Our scales and terminal precision adapt this device to symmetric tensors. |
| [Brunton et al., Koopman invariant subspaces](https://arxiv.org/abs/1510.03007) and [Anantharaman and Sule, Observability of Nonlinear Dynamical Systems over Finite Fields](https://arxiv.org/abs/2404.02336) | Established linear evolution on functions of state. Paper XXI needs explicit sizes for representations over prime power rings. |
| [Ovchinnikov et al., CLUE](https://doi.org/10.1093/bioinformatics/btab223) | Exact constrained linear reduction of continuous models. Compare the discrete kernel iteration in Section 2. |
| [Kannan, Mossel and Yaroslavtsev, Linear Sketching over F₂](https://arxiv.org/abs/1611.01879) | Linear observations under a different error model. We require deterministic exact answers over a finite ring. |
| [Binder, Braverman and Yampolsky, On computational complexity of Siegel Julia sets](https://arxiv.org/abs/math/0502354) | Context for computational questions about fractals. The box dimension example here concerns a supplied family of seeds. |
| [Doron-Arad and Mossel, The Three-Body Problem is Computationally Hard](https://arxiv.org/abs/2612.22767) | Motivation only. Fixed physical time, real trajectories and approximation are separate from iteration of finite-ring tensors. |

## Reversibility and regularity in draft 2

* [Bennett, Time/Space Trade-Offs for Reversible Computation](https://doi.org/10.1137/0218053) supplies the recursive computation with clean intermediate storage.
* [Aaronson, Grier and Schaeffer, The Classification of Reversible Bit Operations](https://arxiv.org/abs/1504.05155) discusses dual-rail conservative universality and the role of ancillary bits.
* [Eppstein, The Complexity of Iterated Reversible Computation](https://arxiv.org/abs/2112.11607) and [Demaine, Hearn, Hendrickson and Lynch, PSPACE-Completeness of Reversible Deterministic Systems](https://arxiv.org/abs/2207.07229) establish the computational scope of reversibility. Reversible hardness alone is established prior work.
* [Abo, Seigal and Sturmfels, Eigenconfigurations of Tensors](https://arxiv.org/abs/1505.05729) gives the projective symmetric tensor and gradient context.

The search covered reversible circuit iteration, conservative gates, symmetric homogeneous maps, cubic gradients and finite-field prediction. The proposed contribution in [[Reversible computation on a regular tensor]] is the simultaneous realization, especially [[A six variable regular gate]]. No exact match was located. Priority is unresolved.

## Draft 3 · Orbit geometry

[Goles, Meunier, Rapaport and Theyssier](https://arxiv.org/abs/0912.1777) study cycle-length questions for cellular automata, including reversible ones, in a communication complexity setting. [Eppstein](https://arxiv.org/abs/2112.11607) is also relevant for local reversible simulation. [Olechnowicz and Weinreich](https://arxiv.org/abs/2607.21923) study critical loci of projective self-maps, a geometric context for derivative rank, with different hypotheses and questions.

The search included period parity, cycle length in reversible systems, iteration of permutations, critical loci and Jacobian rank along discrete orbits. We do not claim novelty for cycle length as an observable, reversible simulation, or the elementary block-rank identity. The simultaneous regular, fully symmetric realization and the two extensions agreeing on all encoded states in [[Hard questions without a selected wire]] merit a priority check. The proof deliberately constructs the rank signals. It makes no assertion about generic tensors.

## Claims worth checking for priority

The targeted search covered finite dynamical systems, iterated circuit value, unary automata, polynomial maps over finite rings, observability, exact lumping, local polynomial lifts, linear sketches and complexity of fractals. It did not settle priority. Equivalent results could appear under automata or modular recurrence terminology.

1. Does an earlier theorem classify binary-time prediction versus eventual zero for diagonals of symmetric bilinear maps over powers of two? Verify the weighted squarefree expansion and the uniformity in precision.
2. Are there earlier polynomial bounds in explicit precision for fixed dimension via residue-class monomials? The method is a finite linear representation, and no new general theory of that method is claimed.
3. Is exact measurement deletion for a succinctly presented invariant already PSPACE-complete on a three-parameter slice? The intrinsic cost formula is elementary module theory. The question concerns the computational difficulty of evaluating it.
4. Check the distinction between an externally supplied fractal input set and endogenous memory. A result for the latter would be stronger.

**Independent checks still needed.** Verify the circuit pipeline on legal seeds, the many-one reductions with precision charged in full, and the difference between an efficiently evaluable invariant and a decidable property of the eventual orbit.
