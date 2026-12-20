To split a system without changing its multiplication action require a module projection $P$. Then $P(x)=xP(1)$ and $P(1)$ is an idempotent. On the rational split algebra this selects a subset $S$ of coordinates. Sending the selected part and retaining its complement lets the two parties reconstruct the original by addition. Discarding the complement destroys the distinctions it carried.

The price is the least positive integer $d$ making the projection integral after multiplication by $d$. In one copy this is the product of the distinct primes on edges crossing the cut. On $r$ copies allow arbitrary subsets of all $4^r$ words, including correlated selections. Let $R$ denote the smallest nonzero selected rank under a numerical denominator budget $D\ge1$.

$$
R_A(r,D)=1,\qquad R_B(r,D)=4^{\max(0,r-\lfloor\log_2 D\rfloor)}.
$$

| Five copies of the star | Rank retained | Fraction |
|---:|---:|---:|
| 1 | 1024 | 1 |
| 2 | 256 | 1/4 |
| 4 | 64 | 1/16 |
| 8 | 16 | 1/64 |
| 16 | 4 | 1/256 |
| 32 | 1 | 1/1024 |

The first column is the denominator budget. One extra bit of budget buys two bits of selection until saturation. Selection measures the negative log of a retained fraction. It need not equal average information gained.

**Why joint choices cannot beat this.** Slice the selected words by first letter. If all four slices are nonempty, keep a smallest slice at the same price. Otherwise a nonempty slice touches an empty one along a prime edge. The difference of evaluations divided by that prime acts integrally on the first factor. Applying it clears the surviving slice at a price smaller by that prime factor. Repeat until no letters remain. Each step pays either a factor four in rank or at least two in denominator.

**A change of norm.** For a cleared mask charge $d|S|^{1/q}$. The optimum is the smaller of $2^r$ and $4^{r/q}$. Below $q=2$ isolation wins, above two retaining everything wins, and at two all optimal steps tie. This transition concerns a specified cost for module projections.

The four-site star is a special case. See [[Why the Euclidean exponent appears]] and [[When two copies beat separate measurements]] for a graph where joint choices win.

See [[Paper XXIII Can internal observers tell two worlds apart]], pp. 8–10 and [[What must a measurement preserve]].
