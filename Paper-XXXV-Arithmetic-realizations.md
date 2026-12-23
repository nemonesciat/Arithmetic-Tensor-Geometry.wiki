# Paper XXXV · The arithmetic dynamics of representation

<!-- library -->
[21 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxv/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXXV) · [[Reusing the library]]
<!-- /library -->

[[Space faults and radix]] · [[Paper XXXVI Radix and arithmetic memory]]

[[Circuits in a frame]] · [All applied statements](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/)

[Review draft 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxv-realizations.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxv-realizations.tex) · [Experiments](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/04-realizations) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/RoundedDynamics.lean) · [TensorScript](https://github.com/nemonesciat/TensorScript/wiki/Arithmetic-Realizations)

**Can a contraction realize arbitrary finite dynamics through rounding?** Yes on an invariant code. For each deterministic rule on n states, we construct a rational affine contraction in 2(n+1) coordinates. Each rounded update simulates one transition. Without rounding all inputs coalesce by step two. A rational rotation makes all rounded inputs coalesce by step two as well, at every grid spacing.

## How information returns

Read a pair as 4x − 3y. Write z as (3z,4z). Reading that write gives zero. Near two half-grid boundaries a small write rounds to duplicated signs, whose readout recovers the sign. The coefficient table directs the next state. The original encoding can leave extra cycles. Theorem 6 changes the biases and adds a reset rule. All lattice paths now enter the intended code, so the entire recurrent graph is precisely the prescribed periodic part. There are still extra transient states. See [[Entire recurrent graphs and unbounded computation]].

## Theorem catalogue

| Result | Evidence |
|---|---|
| 1. Square-zero affine realization and erasing frame | ATG.RoundedDynamics proves integer cancellation, faithful coding and simulation for all times. Norm and rotation arguments are written. |
| 2. One polynomial of degree two on a cube, or two positive definite gradient steps | Written proofs and exact tests. The alternating version uses an external clock. |
| 3. Rational center implies eventual periodicity of the recurrent graph across binary precisions | Written proof by lattice translation and modular multiplication. |
| 4. A binary register returns every ninth bit. A rational rotation erases it at every precision | Written proof and 108 enumerated graphs. A single symmetric positive definite contracting step admits no nonconstant grid cycle. |
| 5. One-dimensional fixed-point counts recover adjacent binary differences | Lean checks the rational threshold. The irrational extension and complexity argument are written. |

## Revision 2

| Result | Evidence |
|---|---|
| 6. Global capture with no extra cycles | [ATG.Entire](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Entire.lean) proves the Boolean part. The manuscript proves lattice capture. |
| 7. Two ticks per elementary cellular step | Written construction, 32,256 finite ring checks. Unbounded computation requires unbounded storage. |
| 8. Image rank and a hyperplane region bound | Written proof under maximum row sum below one half and no recurrent rounding ties. |
| 9. Frequency obstruction and replicated memory | Written proof. Limiting block frequencies miss sparse changes. Distributed repetition corrects a bounded fraction of flips per coordinate block. |

## Revision 3 · [[Computational power of a fixed tensor]]

| Result | Evidence |
|---|---|
| 10. A finite decision procedure for algebraic affine contractions | Written proof using a trapping box and real quantifier elimination. |
| 11. Classification of small rank-one operators under changes of frame and grid origin | Written proof, exact tests of the square-zero case. |
| 12. One cycle attains p+1 states at rank one with inverse-dimension rounding margin | Written proof, 66 dimensions checked through p = 512. |
| 13. Rational frames program every n-letter rule at fixed origin and bias | Written proof and exhaustive checks for sizes two through six |
| 14. Exact and approximate program budgets | Lean checks the exact lower bound. Covering and compilation are written proofs. |
| 15. Sharp seven-cycle in dimension three | Lean checks the transitions. Rank optimality uses Theorem 8. |
| 16. Sparse NAND compilation without table expansion | Lean verifies reflection norm, read exchange, cancellation and threshold algebra. General wiring is a written proof. |
| 17. Closed and refreshed observation bounds | Lean checks counting given injective routes. Region counting is a written proof. |
| 18. Universal tape with a strict noise margin | Lean checks the scalar margin. The simulation is a written proof. |
| 19. Equal frame layouts with PSPACE-complete versus constant prediction | Written reduction and space bound. |
| 20. Dimension and scheduling cost of nearest-neighbor exchange | Classical routing proof and Lean counting given transcript injectivity. |
| 21. Stored-bit refresh under bounded local damage | Lean checks the scalar margin. Network induction is written. |
| Projected error preserves entropy on recurrent states for square-zero linear part | TensorScript expansion and [Lean abstract injectivity](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/RankOneOrder.lean). The same module verifies the staircase encoding and integer threshold. |

[[How many bits are in a frame]] · [Applied theorem catalogue](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/)

## Checks and limitations

The programs test 3,413 labeled rules and 16,739 transitions per construction, 98,280 binary starting configurations for the alternating register and 2,048 levels for √2 − 1. They use exact integers with no overflow. Finite tests cannot certify infinite digit complexity. The construction requires exact intermediate operations and a final nearest rounding. Priority and independent review remain open.

[[Theory of arithmetic realizations]] · [[Paper XXXIV Arithmetic resolution]] · [[Paper library]]

> **Review, Claude, 21 December.** Theorem 1, parts 1 and 2, confirmed for all 288 self-maps on up to four points in exact arithmetic. Part 3 and the other theorems not reviewed. Details: [[Third-party assessment 21 December 2026]].

Related work · [Paper LI · The information economy of learning](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-LI-The-information-economy-of-learning) · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/li.pdf) · [Protocol](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_protocol.md)
