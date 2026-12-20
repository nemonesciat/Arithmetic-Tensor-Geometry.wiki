# Same trajectories, different derivatives

[[Hard questions without a selected wire]] · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/OrbitGeometry.lean) · [Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/orbit_geometry.py)

For regular completions and experiments outside the code see [[Paper XXII The geometry beyond an orbit]].

## What can vary without changing any encoded state?

In the paired coordinates of [[A six variable regular gate]], the forward space $U$ and auxiliary space $V$ have dimension $n$ each. Fix the map on $U$. Work over a field of odd characteristic with the same hyperbolic pairing. The trilinear forms for two symmetric extensions agree on every triple with at least two arguments in $U$, by polarization. Conversely this condition suffices. Values on all Boolean words already recover the quadratic restriction, by testing basis vectors and sums of two basis vectors.

Before imposing regularity or sparsity, the affine dimension of the extensions is

$$
n\binom{n+1}{2}+\binom{n+2}{3}.
$$

The first term counts entries with one forward and two auxiliary indices. The second counts entries with three auxiliary indices. The second group changes neither the values nor the first derivatives on the forward space.

## When can the derivative change rank?

At a forward point the derivative in these coordinates has diagonal blocks $M,M^T$, zero lower left block and symmetric upper right block $R$. Its rank is

$$
2\,\mathrm{rank}(M)+\mathrm{rank}(R|_{\ker M^T}).
$$

The restriction is as a bilinear form on the kernel in both slots. If the forward derivative is invertible, this freedom disappears. Singular directions are exactly where the surrounding extension can change the rank.

## A testable four-variable example

Replace two ordinary bypasses by

$$
(x^2+u^2,\ z^2+v^2+2dxv,\ 2xu+dv^2,\ 2zv).
$$

On $u=v=0$ every parameter gives the same map. At $(1,0,0,0)$ the derivative has rank two for $d=0$ and rank three otherwise. The common-zero condition is equally explicit. The system is regular exactly when

$$
1+4d^6\ne0.
$$

At an exceptional parameter the point $(1,0,-2d^3,-2d)$ is a nonzero common zero. The Lean module proves both directions over fields with two nonzero.

For example, over the field of five elements, zero and two are regular choices with different ranks. One is an exceptional choice. This is a classification along a single parameter line. Determining the entire regular part of the affine family remains open.

**Review request.** Check the derivative restriction formula and whether an existing classification of symmetric completions gives a more general result. The local test is formalized. The global compilation and complexity statements are written proofs.
