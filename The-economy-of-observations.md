*[[Properties of tensors and questions]] · [[A language for observations]] · Proposed framework and elementary results*

## The price of a second question

If Alice has already learned the row of a weighted table, how much more divisibility will she lose by learning the column? At the prime 2 take these two tables.

$$
 X=\begin{pmatrix}1&1\\1&21\end{pmatrix},\qquad
 Y=\begin{pmatrix}1&7\\7&9\end{pmatrix}.
$$

Both totals are 24. Every entry is odd. The same two yes/no questions are available.

| Information retained | Common exponent for X | Common exponent for Y |
|---|---:|---:|
| Neither | 3 | 3 |
| Row only | 1 | 3 |
| Column only | 1 | 3 |
| Both | 0 | 0 |

On X the column costs two powers of 2 alone, one after the row. On Y it costs nothing alone and three after the row. These are also examples on a single tensor slice with two ordered input slots. The effect survives normalization by taking independent products of the tables and reporting the row and column strings. Sector weights multiply, so exponents add.

## An exact range at fixed mass

For positive integral weights let $\nu(P)$ be the minimum valuation of the answer sums. Write $P\vee Q$ for reporting both, and $0$ for reporting nothing. Define

$$
 L(Q\mid P)=\nu(P)-\nu(P\vee Q),\qquad
 I(P,Q)=L(Q\mid P)-L(Q\mid 0).
$$

The loss is nonnegative. The interaction is symmetric, since it equals $\nu(P)+\nu(Q)-\nu(P\vee Q)-\nu(0)$. A positive value means the second question exposes more after the first. A negative value means some of the loss has already been paid. Zero alone does not prove statistical independence.

**Proposition.** For positive odd two-by-two tables with total $T=3\cdot2^k$, $k\ge1$, row and column interaction takes **every integer** from $2-k$ through $k$ and no others.

Each marginal exponent lies between 1 and $k$ by parity and summation. Joint exponent is zero. Conversely choose $R=2^r,C=2^c$ independently for $1\le r,c\le k$. Take

$$
 \begin{pmatrix}1&C-1\\ R-1&T-R-C+1\end{pmatrix}.
$$

The entries are positive and odd. The marginal minima are $c,r$ because $T$ is divisible by each chosen power. Thus $I=r+c-k$. Even at fixed total, fixed geometry, identical entry valuations and identical output sizes there is no universal law of diminishing or increasing marginal loss.

## What should the budget count?

| Resource | Unit | Geometric reason to keep it separate |
|---|---|---|
| Output | Worst-case bits to name an answer | Pooling can erase locations |
| Inspection | Worst-case distinct sites read | A conjunction may inspect a whole region |
| Interface | Number of cut edges and dimensions of transmitted spaces | A thin separator can serve many leaves |
| Memory | States or working bits during evaluation | Counting exactly differs from a yes/no flag |
| Precision | Prime-power digits needed by a certificate | Equal low digits can separate later |
| Description | Finite control, advice or externally supplied sequence | An infinite mask can import a constant |
| Symmetry | Permitted permutations and changes of basis | Some distinctions are disallowed altogether |

Keep symmetry and access as constraints. Compare the other costs component by component before attaching exchange rates. Record which information is free at the receiver. Converting a vector of costs to a scalar requires stated prices. For an unpriced resource, give the attainable region and its undominated boundary.

For a target retained fraction $t$, minimize worst-case reads per leaf subject to a bit budget, allowed geometry and $A_n\to t\lambda$. In Theorem H one bit is optimal whenever $t<1$ is rational, and $2(1-t)$ reads per leaf suffice asymptotically. Section 13 rules out sublinear worst-case reads for any strict loss. For a quantitative bound, with $m_h$ the ordinary minimum and $d$ the limiting upper density of reads, every terminal transcript leaves at least $2^{n-h}-d_n2^n$ blocks untouched. Thus

$$
 d\ \ge\ \sup_{h:m_h>0}\left(2^{-h}-\frac{t\lambda}{m_h}\right)_+ .
$$

The same bound holds for the lower limiting density by taking a subsequence. This is positive for $t<1$. For the ordered dyadic example [[The price of one bit]] closes the gap on an interval using determinant certificates. It also gives the exact adaptive and fixed symmetric prices at one third. The full frontier is open. Compare [[When the boundaries disappear]], [[How much microscopic information can survive]] and [[Same visibility different arithmetic]].

## Next experiments

1. Fix the entry valuations and vary only the unit parts. Which interaction ranges survive in larger tables and at odd primes?
2. Impose invariance under subtree swaps. Compute the least query cost for a strict fractional rate under that restriction.
3. Hold the geometry fixed and optimize over the choice of ordered realization of a given quadratic map. Record which changes preserve all allowed answers.
4. Keep a local record at each cut. Compare the cost of keeping those records to reconstructing them from the outside. See [[Which boundary data survive every gluing]].
