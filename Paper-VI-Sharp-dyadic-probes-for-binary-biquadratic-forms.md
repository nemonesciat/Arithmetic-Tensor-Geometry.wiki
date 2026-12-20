*Review draft 2 · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vi-probes.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vi-probes.tex) · [Literature and reproduction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/memory-review.md) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/MemoryPapers.lean)*

## How many questions determine all answers?

[[Nine probes for a biquadratic form]] gives the examples. At caps two and three the sharp fixed query counts are 9 and 36. Their profiles take only 15 and 22 bits to store. The paper also proves that at cap H of at least two, one pair of projective representatives per cell modulo 2 to the power H minus one suffices.

The [projective interpolation literature](https://math.colgate.edu/~integers/l21/l21.pdf) provides context. Please check the priority of the separating-set problem for truncated valuations. [[Seventeen adaptive questions]] gives the proposed exact depth at all caps and a new exponential fixed lower bound. See [[Tensor Space workshop on adaptive observation]].

The direct C# enumeration, binary rank computation and perturbation enumeration all returned 2,886,742. The first checks every array without the rank argument. All rely on the 36-point sufficiency proof. Lean checks interpolation, lift arithmetic, the isolating pair on 256 representatives and the weighted total given the histogram. The general lift proof, transport and histogram generation remain outside Lean.

[[Three papers for review]] · [[Review queue]]
