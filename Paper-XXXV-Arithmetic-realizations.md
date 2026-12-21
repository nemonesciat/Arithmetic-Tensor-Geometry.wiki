# Paper XXXV · The arithmetic dynamics of representation

[Review draft](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxv-realizations.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxv-realizations.tex) · [Experiments](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/04-realizations) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/RoundedDynamics.lean) · [TensorScript](https://github.com/nemonesciat/TensorScript/wiki/Arithmetic-Realizations)

**Can a contraction realize arbitrary finite dynamics through rounding?** Yes on an invariant code. For each deterministic rule on n states, we construct a rational affine contraction in 2(n+1) coordinates. Each rounded update simulates one transition. Without rounding all inputs coalesce by step two. A rational rotation makes all rounded inputs coalesce by step two as well, at every grid spacing.

## How information returns

Read a pair as 4x − 3y. Write z as (3z,4z). Reading that write gives zero. Near two half-grid boundaries a small write rounds to duplicated signs, whose readout recovers the sign. The coefficient table directs the next state. Reporting a result on encoded states allows additional recurrent states elsewhere.

## Theorem catalogue

| Result | Evidence |
|---|---|
| 1. Square-zero affine realization and erasing frame | ATG.RoundedDynamics proves integer cancellation, faithful coding and simulation for all times. Norm and rotation arguments are written. |
| 2. One polynomial of degree two on a cube, or two positive definite gradient steps | Written proofs and exact tests. The alternating version uses an external clock. |
| 3. Rational center implies eventual periodicity of the recurrent graph across binary precisions | Written proof by lattice translation and modular multiplication. |
| 4. A binary register returns every ninth bit. A rational rotation erases it at every precision | Written proof and 108 enumerated graphs. A single symmetric positive definite contracting step admits no nonconstant grid cycle. |
| 5. One-dimensional fixed-point counts recover adjacent binary differences | Lean checks the rational threshold. The irrational extension and complexity argument are written. |

## Checks and limitations

The programs test 3,413 labeled rules and 16,739 transitions per construction, 98,280 binary starting configurations for the alternating register and 2,048 levels for √2 − 1. They use exact integers with no overflow. Finite tests cannot certify infinite digit complexity. The construction requires exact intermediate operations and a final nearest rounding. Priority and independent review remain open.

[[Theory of arithmetic realizations]] · [[Paper XXXIV Arithmetic resolution]] · [[Paper library]]
