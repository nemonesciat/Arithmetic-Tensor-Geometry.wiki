# Paper XX · The geometry of observation

[Review draft](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xx-observation.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xx-observation.tex) · [Exact checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/observation.py) · [Supporting Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/RotationViews.lean)

In the deformed Jacobi demonstration, looking straight along a nonzero residual hides it. What would it take to recover the whole operator from such images? Assume an arbitrary real three-by-three matrix, known input unit vectors and known plane normals. Each image gives the two coordinates of the projected output. Equal sensitivity means that every matrix difference of Frobenius norm one produces the same total squared change in the images.

| Goal | Least views | Construction |
|---|---:|---|
| Exact recovery | 5 | Group two columns and measure the last separately |
| Equal sensitivity with freely chosen directions | 9 | Every coordinate input paired with every coordinate normal |
| Equal sensitivity with fixed real rotations | 9 | Turns of 40 and 120 degrees around the body diagonal |
| Equal sensitivity with fixed rational rotation matrices | 12 | Coordinate cycle and quarter turn |

## Why the number field matters

The invisible line in each output contributes one product vector, the input tensored with the normal. Pythagoras and partial traces turn equal sensitivity into a tight frame condition on those product vectors. Nine orthogonal missing directions suffice.

When a fixed rotation drives each factor, the axis and the two transverse complex modes give three frequencies per factor. The nine sums must all differ modulo the experiment length. At length nine one rotation must have order nine. Its powers require the field to contain $2\cos(2\pi/9)$, a root of $x^3-3x+1$. That cubic extension suffices.

For rational matrices the usable orders reduce to 3, 4 and 6. The joint period must be at least nine. Only twelve survives, and every positive multiple works by repetition. This restriction concerns consecutive, equally weighted views of a fixed matrix. Choosing nine rational pairs freely is easy.

**Research status.** Theorems 4 and 5 are proposed contributions for review. The latter gives a height exponent for a fixed calibration. Priority remains open. Lean covers five supporting statements. The main proofs are in the manuscript.

[[Six questions about projected measurements]] · [[Sources on projected observations]] · [[Generation evolution and observation]] · [[Paper XIX What does a change of basis cost]]
