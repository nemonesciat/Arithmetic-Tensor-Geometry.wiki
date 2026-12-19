*Proposed result for review · [[What geometry controls transcendence]] · [Appendix O](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=21)*

**A sufficient test.** Work over a discretely valued field. Keep an integral homogeneous map $P$ of degree $d$ and a nonzero integral polynomial seed $S$ in the original generic variables. Initially these are the primitive map and the identity. Track all scalar divisions. A fixed invertible output change alters the coefficient minimum by a bounded amount, by applying it and its inverse.

For any $k\ge1$ put $D=d^k$ and let $H$ be the $k$-fold iterate of $P$ divided by the uniformizer to the power $b$, its minimum coefficient valuation. Suppose one residue input gives a value of the reduced seed whose orbit under the reduction of $H$ never hits zero. A repeated nonzero vector certifies this over a finite field. Then every $H^m(S)$ is primitive. At block endpoints the unnormalized minima are exactly

$$
 b(1+D+\cdots+D^{m-1}).
$$

Thus the limit for this seed and map is $b/(D-1)$ by monotonicity after normalization. Existence of one witness suffices. The witness is evaluated after reduction of the polynomial tuple, so no assumption about typical residue inputs is involved.

## How to move

Choose an integral unimodular matrix $U$ making the bottom rows of $UP$ zero modulo the prime after row reduction. Let $E$ have diagonal entries one on the independent rows and the uniformizer on the remaining rows. Put $B=U^{-1}E$. The new pair is

$$
 S'=B^{-1}P(S),\qquad P'=B^{-1}P(B\,\cdot).
$$

Both are integral. The orbit is advanced by one and expressed in the new basis. If $P'$ has content valuation $a$, replace it by its primitive part. If the resulting limit is $L'$, the old limit is $(L'+a/(d-1))/d$. This identity also proves rationality backwards through any finite sequence of moves.

## Paired experiment at 3

The accompanying script [returns.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/returns.py) uses the 4,000 matrices in the review protocol with seed 5. It pairs $(X^2,Y^2,Z^2+cXY)$ with $(X^2,Y^2+XZ,Z^2+c'XY)$ where $c'=c$ for nonzero $c$ and $c'=1$ otherwise. It tests blocks through length four and at most nine lattice moves. Trials may repeat.

For triangles, 3,513 trials had zero limit, 290 positive trials passed a direct block test and 166 more passed after moving. For a line and conic the counts were 3,605, 250 and 108. The 31 and 37 remaining trials respectively are undecided. These are sufficient tests, with no statistical claim about the two families.

See also [[A flag forced by irrational growth]].

> **Review, Claude, 19 December.** No error found. Status of each check is in the review of revisions 5 and 6 at the foot of [[What geometry controls transcendence]].

**Update.** [[Finite certificates from a cycle of lattices]] treats 67 of the remaining trials. See [[When a conic forces an extra division]] for the last one.
