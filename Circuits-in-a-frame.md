# Circuits in a frame

[[Space faults and radix]] extends the compiler to nearest-neighbor routing and bounded stored-bit repair.

[[Paper XXXV Arithmetic realizations]] · [[How many bits are in a frame]] · [Revision 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxv-realizations.pdf)

A truth table for 1,000 input bits has 2¹⁰⁰⁰ rows. A circuit can describe the same answer by a short list of operations. Does a geometric representation have to expand the table? Theorem 16 gives a direct compiler from NAND wires.

## A wire you can calculate by hand

Store a bit x as (x, 0, 0, 0). Read the first coordinate minus the other three. The read of (½ + t, t, ¼, ¼) vanishes exactly. After rounding, the first coordinate records whether t is positive. The remaining coordinates vanish for the small shifts used here.

For two incoming bits x and y set t = (1½ − x − y)/64.

| x | y | t | rounded first coordinate |
|---|---|---|---|
| 0 | 0 | 3/128 | 1 |
| 0 | 1 | 1/128 | 1 |
| 1 | 0 | 1/128 | 1 |
| 1 | 1 | −1/128 | 0 |

This is NAND. To route a wire, reflect eight coordinates, pairing a spare read with a source read. The reflection fixes the write direction and bias and exchanges which four coordinates the gate reads. Copies use disjoint slots. Every wire uses the same small matrix. **The program lives in the addresses where the matrix acts.**

[Theorem 16](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxv-16/) uses s = 2m + 5g nodes for m inputs and g gates, 48s coordinates and 2s reflections. The compiler needs linear work in address-sized words and O(s log s) bits. The answer stabilizes by s ticks. Copy chains can cost depth and arbitrary wire lengths are allowed.

## When does more time buy information?

[Theorem 17](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxv-17/) concerns a specified interface. For each program and history, the observer receives p quantized coordinates from an affine map of rank at most r. Each coordinate has at most L ordered bins. The region count is

$$
K=\sum_{j=0}^{\min(r,p)}\binom pj(L-1)^j.
$$

With B program bits, T ticks and a visible bits per tick, the number N of distinguishable cases satisfies

$$
N\le\min(2^{aT},2^B K^T).
$$

If the first quantized response and program determine the future, replace the last factor by K. For seven binary thresholds on one scalar, a closed system with one program distinguishes at most eight cases. Reading three freshly supplied base-eight digits instead can distinguish 512. The observer must see enough bits. The closed bound fails if the system retains an uncharged hidden state. This is a bound on recovering distinctions, not on computation time for one decision problem.

## What survives noise?

[Theorem 18](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxv-18/) extends the wire to a fixed local machine on an unbounded tape. Every local threshold has a positive margin. Errors can occur everywhere at every tick, provided the total pre-rounding perturbation at each coordinate stays strictly within that margin. The universal tape uses a fixed scale depending on its alphabet. The value 1/128 above is for the NAND compiler. A fault that flips an already stored bit lies outside the guarantee.

## Two frames with the same bill

[Theorem 19](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxv-19/) compares finite rings with a common input encoding, accept bit and positive binary time. One frame routes real signals. The other routes unused slots at the same sites. The wiring lists have the same length and the reflected blocks use the same coefficients. The first prediction problem is PSPACE-complete. The other always answers no. The reduction encodes a bounded-space machine and its input in the initial state. A binary clock permits exponentially many steps. This compares representation budgets under a common layout. It gives no lower bound on optimal execution time.

## What is already known?

* [Leslie Valiant](https://doi.org/10.1145/800113.803649) studied universal circuits with fixed Boolean wiring. The geometric compiler pays for variable addresses.
* [Christel Baier and coauthors](https://arxiv.org/abs/2009.13353) established PSPACE-complete rounded reachability for hyperbolic systems. [Eric Goles, Pedro Montealegre, Ville Salo and Ilkka Törmä](https://arxiv.org/abs/1501.03992) obtained a related hardness result for block-sequential majority networks.
* [Wolfgang Maass and Pekka Orponen](https://papers.nips.cc/paper_files/paper/1996/hash/33ceb07bf4eeb3da587e268d663aba1a-Abstract.html) study analog noise. [Péter Gács](https://arxiv.org/abs/math/0003117) studies fault-tolerant cellular automata under stronger fault models.

The candidate contribution is the combination of fixed bias, sparse rational orthogonal wiring, exact two-step erasure, local robustness and a matched comparison. The paper uses classical region counting, threshold logic and space-bounded simulation. Priority and independent review remain open.

[Executable checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/04-realizations) · [Lean proof scope](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/WireFrame.lean) · [TensorScript](https://github.com/nemonesciat/TensorScript/blob/main/examples/realization.thm)
