The law inside is known. Pay for one direction $v$ outside it and receive the whole forward block after one step at $(x,tv)$ for all internal $x$ and formal $t$. One direction includes many measurements.

The linear and quadratic coefficients are $2A(x,v,\cdot)$ and $C(v,v,\cdot)$. Spanning directions determine $A$. For $C$, take the difference of two candidate cubics. Indistinguishable candidates give a cubic singular at every tested projective point, since the measured vector is one third of the gradient.

In characteristic zero, [Brambilla and Ottaviani, Theorem 1.1](https://arxiv.org/pdf/math/0701409) gives the generic double-point interpolation count. Applying it yields

$$
s_m=\left\lceil (m+1)(m+2)/6\right\rceil+\mathbf{1}_{m=5}.
$$

At $m=5$ a cubic has 35 coefficients. Seven directions nominally give 35 equations but the maximum rank is 34. Eight generic directions suffice. At $m=1$ direct scalar recovery suffices.

Why can a clever sequence of directions do no better? Run the strategy on one regular extension. Below the threshold the recorded directions leave a nonzero cubic change invisible. Generic rank is maximal, so specially chosen directions cannot remove this kernel. Almost every scalar multiple of the change preserves regularity. The altered law gives every answer in the same transcript and therefore induces the same choices.

See [[Paper XXII The geometry beyond an orbit]], Theorem 3. The [sample matrices](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/transverse.py) give reproducible rank witnesses in dimensions one through eight. Scalar readings, noisy data and finite fields need separate bounds.
