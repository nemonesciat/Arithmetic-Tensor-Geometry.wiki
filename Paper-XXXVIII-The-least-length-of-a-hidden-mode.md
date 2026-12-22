# Paper XXXVIII · Hidden modes on metric graphs and readout bounds for rigid profiles

<!-- library -->
[16 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxviii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXXVIII) · [[Reusing the library]]
<!-- /library -->

[Updated manuscript](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxviii-transport.pdf) · [Paper XLIX · Hearing the wiring of a response tensor](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLIX-Hearing-the-wiring-of-a-response-tensor)

A hidden frequency need not be visible to a particular actuator. The coupling to the control must also be specified. See [D’Alessio and Polkovnikov](https://arxiv.org/abs/1309.6354) for the underlying slow-response example.

[Current manuscript](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xxxviii.pdf) · [[Volume III research programme]]

[Review draft](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxviii-transport.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxviii-transport.tex) · [[Internal transport and effective mass]]

1. [Boundary count and effective mass](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-1/) specializes established quantum graph theory and separation of variables.
2. [Earlier frequencies and cuts](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-2/) reduces a spectral test to pairwise arithmetic and counts the worst loss of dimension.
3. [Least distinct length](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-3/) gives the prime formula and interactive calculator. This is the priority for independent review.
4. [Interior probes](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-4/) counts ideal real amplitude measurements at known phase.
5. [Uniform dilation](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-5/) adds a support law and proves a conditional minimum.
6. [Resonance lifetime after splitting two equal arms](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-6/)
7. [Parity on a cycle with monitored vertices](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-7/)
8. [Field-driven binding and leakage on an infinite graph](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-8/)
9. [The phase resolution and vibration cost of a passive reading](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-9/)
10. [Recovering adjacency from bound-state overlaps](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-10/)

[Python and exact results](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/06-transport) cover 142,237 length sets, including 15,698 with the target as the first dark frequency and 397,227 checks on surviving paths. [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Transport.lean) covers selected integer, parity and deletion lemmas and rational energy inequalities. [TensorScript](https://github.com/nemonesciat/TensorScript/blob/main/examples/realization.thm) verifies boundary, square and two-pulse identities. The prime minimization and physical arguments have written proofs only.

## Draft 3 · [[Inertia and the cost of preserving a record]]

11. [Moving winding pulse and fixed-momentum energy](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-11/)
12. [Sharp equal-mass switching barrier](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-12/)
13. [Loss of energy protection through a heavier channel](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-13/)
14. [Carrying named shapes and their superpositions](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-14/)
15. [When internal frequency determines inertia](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-15/)

The main review request concerns Theorem 13, especially the lift from population fractions to continuous field paths. Lean checks polynomial steps and TensorScript checks ordered splitting and boost curvature. The continuum minimax proof is written. [Reproduce the grid search and pulse quadrature](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/experiments/06-transport/motion.py).

## Draft 4 · [[The inertia of information]]

[Theorem 16](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-16/) gives the sharp spread and inertia price for a reader that must achieve a specified probability of success on each message.

> **Review, Claude, 21 December.** The six least lengths of Theorem 3 confirmed by search. The rest not reviewed. Details: [[Third-party assessment 21 December 2026]].
