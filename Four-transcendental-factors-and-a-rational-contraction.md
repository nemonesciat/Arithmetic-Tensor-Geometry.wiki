*[[A proposal for arithmetic tensor dynamics]] · Proposed theorem for independent review · [[A finite certificate for crossed contraction]]*

## One choice of wiring changes the answer

Fix any prime $p$, including 2. Use zero-based cyclic indices and the ordered bilinear tensor

$$
T_s(x,y)_i=x_i(p^{s_i}y_i+p^{s_{i-1}-1}y_{i-1}).
$$

Write $T_B$ for the triple $(1,3,B)$ and $R_D$ for $(D,1,3)$. The latter is a rotation of $T_D$. Use any four integers $B,D,C,E\ge30$. The four growth rates are $L_B,L_D,L_C,L_E$, all transcendental. They may even be chosen algebraically independent using [[A family of independent transcendentals]].

With the two lists $(T_B,R_D)$ and $(T_C,R_E)$ contract the common two-valued label, keeping each pair of internal inputs and outputs as a single nine-valued index. The result acts on all nine variables, including inputs that do not split as outer products. See [[Intrinsic tensor contraction]] for the three matching label legs of the direct-sum implementation.

| Wiring | Resulting tensor | Normalized rate |
|---|---|---|
| Aligned | $T_B\otimes T_C+R_D\otimes R_E$ | $6/7$ |
| Crossed | $T_B\otimes R_E+R_D\otimes T_C$ | $17/12$ |

Each path on its own has transcendental growth by [[Recovering products from one growth rate]] when the seeds are independent or all equal. Taking all four seeds equal is particularly revealing. Every path has rate $2L_B$ in both experiments. The two contracted rates differ by $47/84$.

**These are sums of tensors before iteration.** Each step of the iteration can use different summands at different nodes. The scalar sum of the two path rates describes a different operation.

## A sharp change at one residue digit

Add a third path to the crossed rule with any integer weight $q$,

$$
W_q=T_B\otimes R_E+R_D\otimes T_C+qT_B\otimes T_C.
$$

Then

$$
G_p(W_q)=
\begin{cases}
17/12 & p\mid q,\\
7/6 & p\nmid q.
\end{cases}
$$

The zero weight includes the original crossed example. All positive multiples of $p$ give the same value, while switching from $p$ to 1 lowers the rate by $1/4$. No signs or zero weights are needed for the change. For nonzero $q$, its scalar can be absorbed in one factor, shifting that factor's rate by an integer and preserving transcendence.

## What coupling means here

Both lists consist of linearly independent pairs over the rationals, as their coefficient ratios show. The coefficient matrix of the crossed sum in these lists is

$$
\begin{pmatrix}q&1\\1&0\end{pmatrix}.
$$

Its determinant is $-1$, so the left versus right flattening has rank two. This remains true at every weight.

There is a stronger test. Write $H_{ij}$ for the coefficient of $X_{ij}^2$ in output $ij$. In the crossed family $v_p(H_{01})=v_p(H_{10})=2$, while $v_p(H_{00})\ge2$ and $v_p(H_{11})\ge4$. The off-diagonal sum of valuations is 4 and the diagonal sum is at least 6. They would agree in a single Kronecker product. Thus even the valuation pattern cannot agree with any such product in the specified grid. The aligned rule has the opposite strict inequality, with diagonal sum 4 and off-diagonal sum 8.

This rules out the product comparison used in [[When adding two transcendentals erases their growth]]. It does not classify arbitrary changes of basis. Coordinate subspaces still exist. In the crossed case a six-coordinate restriction suffices to witness the sharp bound. Its full-grid lower bound needs a separate argument.

## Proof of the aligned rate

Let $s=(1,1,3)$, the componentwise minimum triple on either side. Every term in the aligned update has valuation at least its cost in $T_s\otimes T_s$. Induction gives the sum of the two single-factor coordinate valuations as a lower bound, since the single-factor recurrence is exact. The single-factor minimum has rate $3/7$ by the three-step proof in [[When adding two transcendentals erases their growth]].

For the opposite inequality set all off-diagonal inputs to zero. They stay zero because every output contains its own variable. On the diagonal, at each position the smaller exponent comes from the same path on both sides, uniquely. The square weights have valuations $2s_i$ and the cross weights $2s_{i-1}-2$. The three-variable leading-monomial argument applies with nonzero units as usual. The shifted valuation recurrence is twice the one for $s$. Thus the restriction attains the lower bound on the minimum at every depth. This proves $6/7$.

## Proof of the crossed rates

See [[A finite certificate for crossed contraction]] for the full proof. Two facts make the computation finite. The lower bounds for all nine variables return to the same pattern after removing a common offset. A second degree breaks the ties on a smaller set of variables, so the predicted minimum is attained at every depth and at every prime.

## What is still open

The example settles coupling in the fixed grid and at the level of its valuation pattern. A stronger question asks whether every proper coordinate restriction can have strictly larger growth. Another asks for the same phenomenon when no coordinate subspace is invariant. Neither follows from the present construction. [[When every coordinate is essential]] answers the first question using nine paths. The two-path question remains open. See [[The cost of remembering a wiring]] for the observation problem.
