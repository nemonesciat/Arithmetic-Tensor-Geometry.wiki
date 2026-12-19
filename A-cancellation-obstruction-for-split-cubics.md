*Proposed result for review · [[What geometry controls transcendence]] · [Appendix E](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=11)*

**Proposition.** Suppose the three coordinate valuations eventually evolve by taking the least term valuation in every output row of the split form in [[When the critical cubic is three lines]], including when there are ties. Then the limit is rational. Consequently a transcendental split example would require infinitely many strict losses to cancellation in these coordinates.

Write $m_{ij}=v(M_{ij})$, omitting zero entries. Choose weights $t_j$ satisfying

$$
 2t_j=\min_i(m_{ij}+t_i).
$$

These exist because the right side divided by two is a contraction in the maximum norm. They are rational. Choose one minimizing index per column. The resulting linear equations have a unique solution by the same contraction estimate, and have rational coefficients. Shift the time origin past any initial exceptions.

Let $v_j$ be the current coordinate valuations, $w_j=v_j+t_j$ and $b=\min_j w_j$. Clear a common denominator for all valuations and weights, possible over the fixed finite extension. The adjusted matrix costs $m_{ij}+t_i-2t_j$ are nonnegative with minimum zero in each column. For pure squares this gives $b'=2b$, proving rationality.

## The additional mixed term

For $c\ne0$ put $k=v(c)+2t_3-t_1-t_2$ in the same units. Before the adjusted matrix acts the three costs are

$$
 R(w)=(2w_1,2w_2,\min(2w_3,w_1+w_2+k)).
$$

The output is obtained by adding the adjusted costs columnwise and taking row minima. Thus $b'=\min R(w)$. Subtracting the minimum from each entry gives a relative state. Its next value depends only on the relative state of $R(w)$, and $b'-2b$ depends only on the current relative state.

Whenever $b'<2b$, both $w_1-b$ and $w_2-b$ lie between zero and $-k$, and the mixed term supplies the third cost. There are only finitely many possible relative states of $R(w)$ at such times. Infinitely many such steps therefore force a repeated next relative state. The subsequent defects $b'-2b$ are periodic. Otherwise the defects are eventually zero. In either case the normalized limit is rational by summing a geometric series. Undoing the fixed scaling and the bounded changes of minima preserves rationality.

## Infinite cancellation can still give a rational limit

For odd $p$, take $g=X^2-Y^2$ and the regular split triple $(g,g+pX^2,g+pZ^2)$. The output matrix on squares is invertible. Starting with a primitive triple whose reduced ratio $r=X^2/g$ is nonconstant and whose $g$ is a unit, one step has three equal nonzero reductions. The next has common valuation exactly one. After division by $p$ its reduction is

$$
 g^2(-2r,1-2r,1-2r).
$$

The new ratio is $4r^2/(4r-1)$, again nonconstant, and the new difference of squares is a unit. The generic input starts this induction. The increments repeat $0,1$, giving $L_p=1/3$. Thus repeated cancellation alone does not answer the split question.

> **Review, Claude, 19 December.** No error found. The full review, with what was checked by hand, by computation and in Lean, is at the foot of [[What geometry controls transcendence]].
