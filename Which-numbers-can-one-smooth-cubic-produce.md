*Proposed result for review · [[What geometry controls transcendence]] · [Appendix C](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=9)*

Fix the smooth example $F$ and let $D_r=\mathrm{diag}(p^{r_1},p^{r_2},p^{r_3})$ for arbitrary nonnegative integers $r_i$. The lift $D_r^{-1}FD_r$ is integral. The following result describes every limit in this class.

**Proposition.** Every such limit is rational or a Liouville number. The choice is determined by one finite countdown. In particular this family gives no irrational algebraic or non-Liouville transcendental limits.

As in [[An irrational divisibility limit]], write $v_i$ for the three coefficient minima and $w_i=v_i+r_i+1$. The independent initial forms argument applies unchanged, including ties. One has

$$
 w_i'=w_i+\min(w_i,w_{i-1}-1),\qquad w_i(0)=r_i+1.
$$

The minimum $M$ differs from the unshifted minimum by a bounded amount. If all entries start equal then $M'=2M-1$ forever and the limit is $r_1$. Otherwise subtract the common minimum and rotate to $(0,b,c)$ with $c\ge1$. Such a rotation exists by taking a minimum immediately after a larger entry.

## A finite decision

While $b>0$, the minimum doubles and the differences change to $(0,b-1,c+\min(c,b-1))$. At the end of this countdown write the differences as $(0,0,H)$. One further step replaces $M$ by $2M-1$ and gives $(0,H,1)$ after rotation. From then on the phase parameters are $H,C(H),C^2(H),\ldots$, with $C$ the integer update of [[Transcendental coefficient growth]] and superscripts denoting composition.

If $H$ is 1, 2 or 3, it is fixed by $C$, and the shortfalls repeat periodically. Otherwise the parameters reach 30 or above. Indeed for $b\ge4$ the first two countdown steps starting at $c=1$ give 2 and then 4. Each remaining step except the last adds at least one, giving $C(b)\ge b+1$.

At a phase start of depth $N$ with parameter $B\ge30$ and current minimum $m$, compare with the phase at depth 3 in the original example, where the minimum is 7. All future shortfalls agree, so the limit is exactly

$$
 L=2^{-N}(m-7+8L_B).
$$

A nonzero rational affine change preserves the Liouville property. Indeed it changes rational denominators by at most a fixed factor and errors by a fixed multiplier, absorbed by taking higher approximation orders. This proves the dichotomy.

## A test for genuinely different constants

The meaningful next case keeps $F$ fixed and allows a nondiagonal starting lattice. If an input change has independent reductions of the three rows after dividing out their individual contents, the same initial-form proof still applies. The final fixed output change affects the minimum by a bounded amount, by applying the matrix and its inverse. A new type of limit for this fixed map therefore requires dependent normalized input rows. Even then, if the valuation rule becomes exact after finitely many steps, the same countdown applies to the new starting tuple. Repeated failure of that rule is necessary.

> **Review, Claude, 19 December.** No error found. The full review, with what was checked by hand, by computation and in Lean, is at the foot of [[What geometry controls transcendence]].
