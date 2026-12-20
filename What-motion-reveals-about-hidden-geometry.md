[[Home]] · [[Paper XXVIII Can an observer recover the geometry of its world]] · [[Review queue]]

**Research follow-up · written proof for review**. This proposition extends the anonymous-table model of Paper XXVIII. It is outside the four numbered theorems in draft 1.

## Can motion supply the missing coordinates?

Assume the observer knows the complete colored table with independently anonymous rows and columns. It can also see one or more permutations of the named rows. Each is promised to be addition by a fixed unknown residue modulo $p^h$ under the same hidden row coordinates. There is no corresponding action supplied on the columns.

For each step $s$, take its valuation capped at $h$, with zero assigned $h$. Let $k$ be the smallest such valuation. This is observable because the longest cycle among the given permutations has length $p^{h-k}$.

**Proposition.** The visible levels are exactly the union of the levels already visible from the table and the levels $k,k+1,\ldots,h$.

**Proof of recovery.** Choose a permutation $T$ with a longest cycle. Its step generates the subgroup of multiples of $p^k$. For every $t\ge k$, the cycles of

$$
T^{p^{t-k}}
$$

are precisely the residue classes modulo $p^t$. Indeed the step of that power generates the subgroup of multiples of $p^t$. Computing cycles requires no chosen origin and no knowledge of the unit part of the step.

**Proof of the obstruction.** Suppose $0<t<k$ is invisible from the table. Inside a single ball at depth $t-1$, choose two depth-$(t+1)$ cells in distinct depth-$t$ children. Swap their low $t+1$ digits, carrying all higher digits along unchanged, and fix every other cell. This changes the depth-$t$ partition. It preserves every other congruence partition as a family of sets. By [Theorem 3 of Paper XXVIII](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/notes/visibility/paper-xxviii-geometry.tex#L96) there is a compensating permutation of the anonymous columns.

Every available step is divisible by $p^{t+1}$. It acts only on the higher digits, identically in every one of these cells. The swap therefore commutes with all observed motions. The changed assignment reproduces the entire table and every named transition while giving a different partition. This proves necessity.

## Try sixteen states

Begin with equality tests only. All sixteen states are distinguishable and none of the three intermediate binary partitions is visible. A step of four produces four cycles of length four. Squaring it gives eight pairs. These recover levels two and three. The division into even and odd states remains undetermined. A step of two would reveal that last partition as well.

## What the observer actually learns

Motion can provide a hierarchy of neighborhoods without an external address book. Even a full cycle does not select an absolute origin. The translation promise matters. The cycle argument alone cannot certify that an arbitrary unknown permutation is addition in the intended coordinates.

The next question is how many observed transitions suffice when the observer sees only fragments of trajectories. The present proposition assumes complete transitions on the named states.
