# Paper XIII Changing interactions

<!-- library -->
[5 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xiii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XIII) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for XIII](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-feedback-and-memory#paper-xiii) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xiii/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xiii/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

*Review draft 4 · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xiii-changing.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xiii-changing.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ChangingTensor.lean) · [Integer checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/changing.py)*

**Can the integer image keep changing when the rational relations have stopped changing?** Yes. In this example the relations stay fixed from the outset. The local lattice index has a transcendental growth rate at every prime from five onwards.

**Draft 4.** [[Two pasts in one smooth fiber]] gives distinct arithmetic rates for genuine infinite pasts with identical future angular observations, using a smooth rule and a separate readout.

**Draft 3.** [[When memory changes the arithmetic]] gives a degree-nine polynomial with no common polynomial factor. Its normalized eleven-adic content rate changes from zero to transcendental on changing the direction of the initial memory. See Sections 11–13 and [[Memory precision and gradient stability]].

**Draft 2.** [[One angle and three arithmetic behaviors]] gives a second integral example in Sections 8–10. The angle drives the valuation. See [[Paper XIV Memory and angle]] for two-way feedback in a separate higher-order system.

## Change the state and its interaction together

Take $L_n=T_n(x_n,-)$ and update both $x_{n+1}=L_n x_n$ and $T_{n+1}=L_n T_n$. The combined matrix $M_n$ has the state as its first column followed by one tensor output per unordered basis pair. Every column undergoes the same transformation. Its rational kernel can only increase.

Start with this one integral product in dimension three.

$$
B(u,v)=(u_1v_1,\ u_1v_1+u_1v_2+u_2v_1,\ u_2v_3+u_3v_2).
$$

* To make the first rank loss occur on step $N+1$, start at $(3^N+1,1-3^N,0)$. Any delay is possible at the cost of longer input coordinates.
* To keep all rational relations unchanged forever, start at $(2,1,0)$. The state and tensor still change.

For the second start let $D_n$ be the valuation at $p$ of the gcd of all three-rowed maximal minors. This measures the local index of the output lattice. At primes $p\ge5$ the smallest entry valuation stays zero, yet

$$
D_{n+1}=2D_n+v_p(3^{n+1}-1).
$$

The affine part of the product determines when a new divisibility occurs. The last direction doubles the accumulated cost. If $r$ is the multiplicative order of 3 modulo $p$ and $a=v_p(3^r-1)$, then

$$
\lim_{n\to\infty}2^{-n}D_n=\frac{a}{2^r-1}+\sum_{j\ge1}\frac1{2^{rp^j}-1}.
$$

At five the first terms are $1/15$, $1/(2^{20}-1)$ and $1/(2^{100}-1)$. Each denominator divides the next. The truncations approximate the limit too well for an algebraic irrational by [Roth's theorem](https://doi.org/10.1112/S0025579300000644), and the strictly positive tails exclude rationality. See Sections 2–4 for the reduction and bounds.

This proves individual transcendence. Algebraic independence across primes is open here. The normalization is dictated by the last direction, even though the whole pair update is cubic.

## Which behavior comes from which assumptions?

See [[Changing tensors and attractors]] for the obstruction to compact attraction, the transition at gain two and the memory example. [[Tensor feedback and time]] introduces the notation. [[Paper XII Comparing tensor powers under embeddings that preserve iteration]] explains why a static classification may miss the dynamics.

**Review priorities.** Check the normalization from rational to integral starts, the combined matrix convention, the determinant recurrence and reduced denominators. The Lean file checks supporting identities and the delay in the scalar recurrence. The structural reduction and transcendence proof are written mathematics.
