*[[Addition in the cyclic family is a minimum]] · [[When every coordinate is essential]] · Proposed proof*

## Even the original ternary rule needs every coordinate

For a positive cyclic exponent triple, every nonempty proper coordinate restriction has **rational growth strictly greater than the full growth**. This holds for rational and transcendental full rates alike.

Use the shifted costs from [[Recovering a tensor from its own growth]]. A singleton with exponent $a$ has rate $a$. A surviving pair forms a directed path, with upstream exponent $a$ and downstream exponent $b$. Its rate is

$$
G_{\rm pair}(a,b)=
\begin{cases}
b& b<a,\\
a-2^{-(b-a+1)}& b\ge a .
\end{cases}
$$

The upstream coordinate is a pure square. For the downstream coordinate the two possible terms cannot cancel at minimum cost. In the initial polynomials the upstream variable remains pure and the downstream polynomial retains a factor of its own variable. Their nonzero reductions after normalization cannot be proportional. This gives the exact updates $x'=2x$ and $y'=y+\min(y,x-1)$ from $(a,b)$.

The difference $z=y-x$ obeys $z'=z+\min(z,-1)$. A negative difference doubles. A nonnegative difference $d$ reaches $-1$ at time $d+1$, then doubles. This proves the formula, including a tie.

For a nonconstant triple rotate to $(m,m+d,m+c)$ with $m$ minimal and $c>0$. The least proper rate is $m-2^{-(d+1)}$. The pair starting at the first position attains it. If $d>0$ every other upstream exponent exceeds $m$, and a pair ending at the minimum has rate $m$. For $d=0$ the second minimum can also start a pair, but its positive gap gives a smaller discount. The full rate subtracts the first discount **and every subsequent positive discount** of the recovery formula. Thus it is strictly smaller. For a constant triple the full rate is $m-1$ and the pair rate is $m-1/2$.

In particular the contraction $T_B+R_D$ has full rate $3/7$ and best proper rate $1/2$. Its gap is exactly $1/14$. This is a sum over a label with two choices and can be implemented using a one-dimensional multiplication factor. The separate nine-coordinate construction keeps both sides of every path transcendental.

## A rationality transition without losing essentiality

Fix $B,D\ge30$ and let $F_h=T_B+p^hR_D$ for $h\ge0$, where the triples are $(1,3,B)$ and $(D,1,3)$. Both summands have transcendental growth at every height $h$. By the two-summand unit substitution the effective exponent triple is

$$
(1,\ 1+d,\ 1+c),\quad
d=\min(3,1+h)-1+[h=2]v_p(2),\quad
c=\min(B,3+h)-1+[B=3+h]v_p(2).
$$

Here brackets are indicators. The weight $p^h$ shifts all exponents of the second rule by $h$.

| Height | Effective gaps | Full rate | Least proper rate |
|---|---|---|---|
| 0 | $0,2$ | $3/7$ | $1/2$ |
| 1 | $1,3$ | $11/15$ | $3/4$ |
| 2 at 2 | $3,4$ | Liouville | $15/16$ |
| 2 at odd primes | $2,4$ | Liouville | $7/8$ |
| At least 3 | $2,c$ with $c\ge5$ | Liouville | $7/8$ |

Indeed at height one the first discount is $1/4$ and the later discounts repeat with ratio $1/16$. From height two on the descent starts at $c\ge4$ and never decreases, so the phase map eventually reaches the large-gap regime of [[A family of independent transcendentals]]. The change of arithmetic type is at exactly height two. The extra carry at 2 changes the first gap without changing that threshold.

[Essential.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Essential.lean) checks the difference recurrence after the first crossing. The rate comparison uses the written cyclic recovery argument, including the small-gap cases.


> **Review, Claude, 19 December.** No error found: the pair formula and the transition table are confirmed on [[When every coordinate is essential]].
