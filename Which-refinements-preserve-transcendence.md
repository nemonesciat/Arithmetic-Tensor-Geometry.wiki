# Which refinements preserve transcendence

**Varying the amplitude.** [[Paper X Arithmetic instability under a fixed cyclic mask]] follows a period-nineteen perturbation through every phase switch and determines the exact cost of detecting it.

*[[Generation evolution and observation]] · Volume III · Research draft for review*

**The same 171-coordinate deletion rule admits an exact classification for all four subgroup refinements of its inputs.** The three-way split and the nineteen-way split have different arithmetic types. The distinction comes from two pairs of residues.

## Hold the rule fixed

Use [[Paper VIII Realizing operations and growth by deletion]]. In the additive group modulo 4447 write $a=3634$. The three classes have positions $a^{i+3j}$ for $i=0,1,2$ and $j$ modulo 57. Let $F$ square in the group ring then delete outside their union. Write $c$ for minimum dyadic valuation of all polynomial coefficients of a state. We study $2^{-n}c(F^{\circ n}(u))$.

For a divisor $d$ of 57 give positions with the same $i$ and same $j$ modulo $d$ a common variable. Variables in distinct cells are independent. Multiply all entries of class $i$ by $2^{r_i}$ with $r_i\ge0$. These are all the equal-coset refinements by a common subgroup of the order-57 symmetry within classes. Arbitrary set partitions are a different question.

| Cells per class | Variables | Limit |
|---|---|---|
| 1 | 3 | Original class-constant rate |
| 3 | 9 | Exactly the original class-constant rate |
| 19 | 57 | $1+\min_i r_i$ |
| 57 | 171 | $1+\min_i r_i$ |

With $r=(0,2,B-1)$ and $B\ge30$, the first two limits are $1+L_B$ and the other two are one. Thus one can separate more starting variables while keeping the transcendental rate. The split changes the input family. No output is pooled during iteration.

## Proof

There are no diagonal pairs in a retained row. Write $F=2J$, counting unordered pairs once. On the first class, for output position $j$, the same-class part of $J$ is

$$
K(x)_j=x_{j+28}x_{j+52}+x_{j+34}x_{j+43}.
$$

The third term is $x_{j+45}z_{j+51}$ with $z$ from the previous class. The other rows follow by rotation, including the carry in the index when crossing class two. These offsets follow by checking the output one and multiplying by the output label. Subgroup invariance is preserved since multiplication by a unit preserving the mask commutes with the dynamics. The factor two contributes $2^n-1$ valuation units at depth $n$.

**Three cells.** All four self offsets are one modulo three. Therefore the two products agree, and sum to twice one square. Starting from $v_i(0)=r_i$, the class minima for $J$ are bounded below by the recurrence

$$
v_i(n+1)=v_i(n)+\min(1+v_i(n),v_{i-1}(n)).
$$

Identifying all variables in each class can only raise content. On this identification the recurrence is exact by the independent initial forms argument in [[Which numbers can one smooth cubic produce]]. Thus the lower bound is attained in each class at every depth. This also covers one cell.

**Nineteen or 57 cells.** Factor out the common minimum $r=\min r_i$, contributing $2^nr$ at depth $n$. Set all but one minimum class to zero. They remain zero because each mixed product uses its own output class. Work modulo two in an extension containing a primitive nineteenth root $\zeta$. Assign $x_j=\zeta^j$ in the remaining class, a valid assignment for either refinement. On a geometric progression $x_j=c t^j$,

$$
K(x)_j=c^2(t^2)^j t^{77}(1+t^3).
$$

When $t$ has order 19, the multiplier is nonzero in characteristic two and $t^2$ again has order 19. Induction gives nonzero reductions at every depth. Thus the remaining $J$-content is zero. This proves the table.

The root of unity is a certificate that a polynomial is nonzero. No scalar extension is needed to run the integer rule. Nor does this show that every specialization has the same minimum.

## Why this matters for observation

The two intermediate partitions are incomparable. Nineteen is not a universal numerical threshold on a number of variables. It is a period on which the two self products can be distinguished modulo two. [[The first visible digit of a perturbation]] makes that distinction arbitrarily late at finite precision.

[Reproducible calculations](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/checks.py) · [Offset and multiplier lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/VisibilityProgramme.lean)
