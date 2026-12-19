*Proposed result for review · [[What geometry controls transcendence]] · [Appendix D](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=10)*

Here completely split means a product of three linear forms over an algebraic closure in characteristic zero. We assume throughout that the quadratic triple has no common projective zero. The calculation distinguishes changes useful for classifying the equations from changes allowed in iteration.

**Normal forms.** If the critical cubic splits, independent changes of input and output coordinates reduce the triple to

$$
 (X^2,Y^2,Z^2+cXY),\qquad c=0\ \text{or}\ 1.
$$

Conversely both triples have determinant $8XYZ$. In particular a split critical cubic is a triangle with no repetitions.

## Proof by restriction to one critical line

Take a line component $X=0$. The restrictions span at least two dimensions, since one binary quadratic has a zero over the algebraic closure.

If the restrictions span three dimensions, choose them as $(Y^2,YZ,Z^2)$. Write the remaining terms as $X(L_1,L_2,L_3)+X^2v$ with $L_i$ linear in $Y,Z$. Vanishing of the determinant on the line gives

$$
 Z^2L_1-2YZL_2+Y^2L_3=0.
$$

Comparing coefficients yields $(L_1,L_2,L_3)=(2aY,bY+aZ,2bZ)$. Replacing $Y,Z$ by $Y+aX,Z+bX$ absorbs these terms, changing only $v$. The new $v$ is nonzero and lies off the cone $v_1v_3=v_2^2$, since otherwise the triple vanishes at some point with $X=1$. Viewing $v$ as a nonsingular symmetric two by two matrix, choose its two independent isotropic directions as basis. The induced changes of the binary variables and of the outputs preserve the Veronese triple and take $v$ to a multiple of $(0,1,0)$. Rescale $X$ and reorder to obtain the second form.

If the restrictions span two dimensions, the resulting pencil meets the conic of binary squares twice. A tangent pencil at $Y^2$ would be spanned by $Y^2,YZ$ and have a base point. Thus the two squares are distinct and give coordinates $Y^2,Z^2$. Take the remaining row to be $X(L+aX)$. On the line the determinant is, up to sign, $4YZL$, forcing $L=0$. Regularity forces $a\ne0$ since two homogeneous quadratics in three variables have a common projective zero.

Complete squares by translating $Y,Z$ by multiples of $X$ and remove pure $X^2$ terms using the first row. This leaves

$$
 (X^2,Y^2+bXZ,Z^2+dXY),\qquad \det=2X(4YZ-bdX^2).
$$

For $bd\ne0$ the conic is smooth. Otherwise reorder and rescale to obtain one of the two forms. This proves the claim.

## Returning to dynamics

After a single conjugation there is still an arbitrary invertible output matrix $M$ multiplying the normal form. An independent output change cannot be discarded between iterations. Over a finite extension containing the changes, track the transformed input tuple in the new coordinates. Its three entries initially are independent linear forms in characteristic zero. Their normalized reductions may be dependent. Applying a fixed output matrix at the very end changes minimum valuation by a bounded amount, as follows from the inverse matrix. [[A cancellation obstruction for split cubics]] permits this arbitrary starting lattice.

> **Review, Claude, 19 December.** No error found. The full review, with what was checked by hand, by computation and in Lean, is at the foot of [[What geometry controls transcendence]].

See [[A period of four with a moving residue]] for a proof of the four-step pattern from the search, and [[A fixed point with zero differential]] for a sufficient condition for rationality at odd primes.
