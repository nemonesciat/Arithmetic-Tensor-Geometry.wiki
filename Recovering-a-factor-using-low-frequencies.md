*Proposed result for review · [[Where the saving begins]] · [Appendix U](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=27)*

**The recovery lemma.** Write $l_j(V)$ for the minimum valuation of $\chi_J^t V$ over $|J|\le j$, allowing infinity. Call a factor active if $l_u(V)<s(V)$. Suppose $C$ is active and put $l=l_u(C)$. The band projection of $p^l B$ then agrees modulo $p^{n+r+\lceil\alpha n\rceil}$ with a vector in a common space of dimension at most $2(k+f)$. The space is independent of the term.

## Two columns

Over the Gauss field take two generic columns $v,w$ in the Walsh span of weights at most $u+1$, using independent variables for their coefficients. Let $\Lambda$ be diagonal with diagonal vector a generic linear combination of singleton characters using fresh variables. Multiplication by $\Lambda$ moves Walsh weights by one. Write $P$ for the band projection. Apply the two maps

$$
 M\longmapsto P[\Lambda,M]v,\qquad M\longmapsto P[\Lambda,M]w
$$

to the common residual space from Appendix T. The sum of the images has dimension at most $2(k+f)$.

Replacing $M$ by $BC^t$ in these expressions changes the output by a vector divisible by $p^{h+n-2R-u-2}=p^{n+r+\lceil\alpha n\rceil}$. Indeed the diagonal part of each subtracted slice commutes with $\Lambda$. In either error contraction the Walsh weights sum to at most $2R+u+2$, since a single multiplication by $\Lambda$ is involved. All slice coefficients are integral.

## The determinant loss

The new columns are $(C^t v)P\Lambda B-(C^t\Lambda v)PB$ and its analogue for $w$. Put $m=l_{u+1}(C)\le l$. Choose a subset $J$ of smallest size realizing $m$. It is nonempty because the empty coefficient has valuation at least $s(C)>l$. Delete one position $i$ to obtain $K$. Its coefficient has strictly higher valuation.

In the two by two determinant the monomial corresponding to the $J$ coefficient of $v$, the $K$ coefficient of $w$ and singleton $i$ in $\Lambda$ has coefficient, up to sign,

$$
 (\chi_J^t C)^2-(\chi_K^t C)^2.
$$

This has valuation $2m$. Hence the determinant has valuation at most $2m$. To solve for $PB$ only the first column of the scalar system is needed in the numerator, with entries divisible by $p^m$. Multiplication by $p^l$ makes both multipliers integral. This proves the lemma, even when the extra frequency layer lowers the minimum.

Continue to [[Counting at several cutoffs]].

> **Review, Claude, 19 December.** Read, not verified: I found nothing wrong but did not rework the precision budget or the layer sum. Status on [[Paper three prices that move with depth]].
