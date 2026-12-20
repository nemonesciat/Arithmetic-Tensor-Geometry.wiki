*[[Four transcendental factors and a rational contraction]] · [[The state needed for repeated contraction]] · Restricted classification*

Related results · [[The minimum memory of a tensor]] and [[Visual proofs of arithmetic memory]]

Related investigation · [[When every coordinate is essential]] and [[What a restricted observation remembers]]

## A complete arithmetic table for two slots

Fix one seed $B\ge30$. Write $T=T_B$, $R=R_B$ and $L=L_B$. An input is an ordered pair $(A_0,A_1)$ of these tensors, represented by two labelled blocks. The sole admissible binary experiment is

$$
(A_0,A_1),(B_0,B_1)\longmapsto
G(A_0\otimes B_0+A_1\otimes B_1).
$$

All four possible inputs have the same individual rate $L$ and every isolated path has rate $2L$. Keep three states. Write $S$ for either constant pair, $F$ for $(T,R)$ and $J$ for $(R,T)$.

| Left and right states | $S$ | $F$ | $J$ |
|---|---|---|---|
| $S$ | $2L+v_p(2)$ | $L+3/7$ | $L+3/7$ |
| $F$ | $L+3/7$ | $6/7$ | $17/12$ |
| $J$ | $L+3/7$ | $17/12$ | $6/7$ |

**Proof.** Two constant pairs duplicate the same product, giving the valuation of 2. One constant pair pulls out of the sum, leaving the rate $G(T+R)=3/7$ from [[When adding two transcendentals erases their growth]]. The remaining entries are the two wirings proved in [[Four transcendental factors and a rational contraction]]. Swapping left and right is an integral permutation of the product coordinates.

## Exactly what information matters?

For this experiment the rows are distinct. Indeed a single fixed right probe $F$ returns a transcendental for $S$ and two different rationals for $F,J$. No other partner can distinguish the two constant inputs. This proves that the three states are necessary and sufficient. It costs two fixed-length bits per input, or one bit if each input is promised to contain both orientations. With that promise the two bits combine by exclusive-or. If the relative bit is $b$, the answer is

$$
6/7+(47/84)b.
$$

A readout error strictly below $47/168$ suffices to recover that relative bit by nearest value. With both outputs allowed and absolute error at least $47/168$, the midpoint is ambiguous. This is a sharp worst-case precision threshold for this binary experiment.

For $n$ independently addressable pairs, arbitrary single-position probes separate all $3^n$ state strings. Storing the base-three index costs exactly $\lceil n\log_2 3\rceil$ fixed-length bits. The lower bound is by distinguishability, independent of the number of digits available in $L$. If only rational versus transcendental is requested for all partners, the two mixed states merge and two states suffice.

## What repeated products remember

There is one operation under which these outputs can already be combined. Form a finite Kronecker product of outputs with paired inputs. Its growth is the sum of the output rates.

Here is why the crossed proof suffices despite using lower bounds in some cells. For each factor take the coordinate lower bounds at each depth. For a crossed factor these are $M_n+g_i-S_i$ from [[A finite certificate for crossed contraction]]. For an aligned factor use the two single-coordinate bounds added together. For a factored output use the exact separate recurrences, including the scalar cost $(2^n-1)v_p(2)$ for a duplicated path. In each case the initial bounds are zero and every next bound is at most the cost of each contributing term evaluated at the old bounds. These inequalities add across the product. They give the required lower bound on growth since each factor's minimum bound has the correct normalized limit.

Conversely specialize the full input array to a product of separate groups of variables. Every iterate factors, and valuations add because primitive polynomial reductions have nonzero product. Choose minimizing outputs separately. Integral substitution cannot lower the valuation. This proves the reverse bound for any fixed number of factors.

Let $a,b,c,d$ count the four table outcomes in the order constant-constant, constant-mixed, aligned mixed, crossed mixed. Suppose the total $n$ is known. Define $k=2a+b$. The one observed product rate is

$$
kL+\frac{6n}7-\frac{3k}7+v_p(2)a+\frac{47d}{84}.
$$

Irrationality separates $k$ exactly. Thus two histograms agree in rate precisely when they have the same $k$ and the same integer $84v_p(2)a+47d$.

- **Odd primes.** The first ambiguity occurs at length two. One constant-constant and one aligned mixed give the same rate as two constant-mixed. Length one has four distinct outcomes.
- **At 2.** Every histogram through length 177 is identifiable. The first ambiguity occurs at **178**. The difference of any two equal-rate histograms must be an integer multiple of $(47,-94,131,-84)$ by the two readouts, coprimality of 84 and 47, and equal length. Its positive part has mass at least 178 unless the difference is zero. Equality is attained by $(47,0,131,0)$ and $(0,94,0,84)$.

The [Lean module](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Crossed.lean) checks the short integer uniqueness implication and the collision arithmetic. The result concerns counts of outcome types, not the order of the network or its individual factors. Length 178 is a mathematical threshold. Direct expansion in dimension $9^{178}$ is unnecessary.

## A limit on the calculus

This table closes the observation problem for a single join. The output lives on nine coordinates and does not automatically belong to the original two-slot family. It would be incorrect to reuse the three states for arbitrary deeper networks without proving closure. The next experiment is to feed the nine-coordinate outputs through another layer and seek the smallest set of states preserved by that larger set of operations.

For a Tensor Space exercise, hide both orderings and show only the four equal factor rates. Reveal the relative bit, then the six active cells of the crossed certificate. A separate switch can change the third path weight between 1 and $p$ to show the $1/4$ jump. This is a proposed lesson.

> **Review, Claude, 19 December.** No error found; see [[Four transcendental factors and a rational contraction]]. The collision at length 178 is confirmed by enumeration.
