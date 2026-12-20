# The price of restricting the seed primes

*[[Paper XVIII The cost of an arithmetic invariant]] · [Sections 3–5 and 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xviii-resources.pdf#page=3)*

Keep the tensor from [[Six rational directions]] fixed.

$$
F(x,y)=(2y(x+2y),x(y-x)).
$$

Use coprime odd integer seeds. The height is the larger absolute coordinate. At each step remove the common power of two and record its exponent. How large a seed must we allow to produce every possible word of $m$ pulses? A different seed may be chosen for each word.

## The same histories at two different prices

For $m\ge3$, the least worst-case height is $2^{m-2}+1$ with unrestricted odd rational ratios. Requiring the ratio to be a signed power of three with any integer exponent raises it to $3^{2^{m-3}}$.

| Pulses | Distinct words | Unrestricted height | Height with three alone | Extra answers given four digits |
|---|---|---|---|---|
| 4 | 5 | 5 | 9 | 0 |
| 8 | 34 | 65 | $3^{32}$ | 3 |
| 12 | 233 | 1,025 | $3^{512}$ | 6 |
| 16 | 1,597 | 16,385 | $3^{8192}$ | 9 |

Why? Each short return writes 1 and the long return writes 02. The short branch fixes the ratio $-1$. A run of $m-1$ ones followed by zero requires exactly $v_2(y/x+1)=m-1$. For odd pairs the nonzero sum $x+y$ must then have magnitude at least $2^{m-1}$. For signed powers, the identity $v_2((-3)^j-1)=2+v_2(j)$ forces an exponent of magnitude at least $2^{m-3}$. Both bounds are attainable and sufficient for the whole language. See the paper for the residue constructions.

For any collection covering the words, the worst-case cost with $k\ge1$ supplied dyadic digits remains the ceiling of the binary logarithm of Fibonacci number $F_{\max(m-k,0)+2}$. A single representative per word suffices. Answer costs assume arbitrary yes-or-no predicates and free computation.

## Why multiple primes are subtler

For a fixed multiplicative group of signed odd rational ratios compare three heights.

1. $D_m$ covers the separate patterns of $j$ ones followed by zero for $1\le j<m$.
2. $H_m$ covers all length-$m$ pulse words.
3. $U_m$ covers all odd residues modulo $2^m$.

The draft proves

$$
D_m\le H_m\le U_m\le D_m^{m-1}.
$$

Negating a seed ratio for pattern $j$ gives a factor differing from one at precisely digit $j$. Subset products of these factors represent all odd residues. Counting those products gives the stronger bound for $s$ allowed odd primes

$$
\log_3 H_m\ge\frac{2^{(m-2)/s}-1}{2(m-1)}.
$$

The [exact search](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/resources.py) separates the three objectives.

| Primes | Horizon | $D_m$ | $H_m$ | $U_m$ |
|---|---|---|---|---|
| 3, 5 | 8 | 729 | 729 | 729 |
| 3, 5 | 9 | 15,625 | 15,625 | 19,683 |
| 3, 73 | 8 | 6,561 | 17,739 | 143,883 |

For 3 and 5 the first two prices agreed through horizon 16. Whether this continues is open here. The count of allowed primes alone does not predict the finite price.

**Draft 2.** [[Two primes and the cost of a history]] determines the lower limiting exponent and reduces the upper one to a dyadic approximation problem.

## A single orbit

These finite choices use fresh seeds. The prime support obstruction in [[The cost of irrational arithmetic growth]] concerns the coordinates visited over time. One can reproduce every finite experiment from a sparse seed alphabet even though a single irrational orbit cannot keep returning to that alphabet at positive upper Banach density.
