# Space, faults and radix

[[Arithmetic links and spatial cuts]] · XXXVI, Theorems 3–7 · [Try the five-tick exchange](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-5/)

[[Paper XXXV Arithmetic realizations]] · [[Paper XXXVI Radix and arithmetic memory]] · [Experiments](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/04-realizations)

A line of cells can compute universally with a growing tape. An arbitrary message crossing that line can still take time proportional to its length. Changing the number of coordinates inside each cell is a third operation. It can change the allowed arithmetic frames without shortening the line.

## What does efficient exchange mean?

Place one bit at each of N sites on a d-dimensional grid of equal side lengths. Each tick permits simultaneous swaps along disjoint nearest-neighbor edges. A planner knows where each message must end up, independently of its contents.

| Maximum time allowed up to a constant | Minimum spatial dimension |
|---|---|
| N | 1 |
| Square root of N | 2 |
| Cube root of N | 3 |
| A fixed power of log N | No fixed dimension |

[Theorem 20](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxv-20/) follows from a corner-to-corner lower bound and the classical product routing argument of [Alon, Chung and Graham](https://doi.org/10.1137/S0895480192236628). Its explicit schedule takes at most (2d−1)n rounds for side length n. Generating and distributing the schedule costs extra. The result assumes a known permutation and does not solve autonomous routing.

A second bound tracks an actual bottleneck. If M independent bits must cross, B bits are already available on the receiving side and C bits can arrive per round, then M ≤ B + TC after T rounds. The same argument works with the region count of [[Circuits in a frame]] when each edge transmits a quantized affine response. See [Thompson on VLSI](https://doi.org/10.1145/800135.804401).

## Building the nearest-neighbor circuit

Split a bounded-degree circuit update into five matchings of sources to destination pins. Move one set of copies at a time and retain the originals. Evaluate the gates locally after delivery. With s nodes this takes order s^(1/d) time per layer, with constants depending on dimension. The algorithm trades the earlier long wire addresses for short hops and advance scheduling.

## Repair after a bit actually flips

[Theorem 21](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxv-21/) stores a bit x as k copies of (x,0). Read the sum of first entries minus second entries. A single coordinate flip changes that sum by at most one. A gate with h signed inputs sees at most hf error if at most f coordinates in each bundle flip between updates. Use k = 2hf + 1 so the half-step margin k/2 beats that damage. Rounding restores the copies.

For NAND with two inputs and one flip per bundle, five pairs suffice. A new error may occur in every bundle at every tick. The proof excludes excessive faults concentrated in one bundle, failures of the schedule and destruction of entire sites. [Gács](https://www.cs.bu.edu/faculty/gacs/papers/GacsReliableCA86.pdf) previously studied reliable one-dimensional computation with probabilistic faults. Our result concerns implementing a specific deterministic repair model in affine maps whose linear parts cancel after two steps.

## Why number theory appears

The mesh controls how fast information can move. Prime factors of the numeral base control which orthogonal coordinate changes can be implemented exactly. In binary, even infinitely many extra finite digits cannot make a three-coordinate orthogonal block mix axes. Four suffice. See [[Paper XXXVI Radix and arithmetic memory]] and the [interactive radix calculation](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-1/).

## Evidence and open issues

The mesh script checks 524 permutations and 968 NAND cases. [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/MeshRadix.lean) checks the scalar repair and injective transcript bounds. The general network analysis is a written proof. Next charge the schedule itself, test concentrated faults and optimize the number of replicas. No physical dimension follows without specifying geometry and a latency requirement.
