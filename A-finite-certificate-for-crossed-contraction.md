*Proof companion to [[Four transcendental factors and a rational contraction]] · For independent review*

## The grid and the two bounds

Use $W_q$ from the theorem page. Put $s=(1,3,B)$, $t=(D,1,3)$, $u=(1,3,C)$ and $v=(E,1,3)$. Define

$$
H_{ij}=p^{s_i+v_j}+p^{t_i+u_j}+q p^{s_i+u_j}.
$$

At cell $i=(r,c)$ the update is

$$
F'_i=F_i\sum_{a,b\in\{0,1\}} (H_j/p^{a+b})F_j,\qquad
j=(r-a,c-b)\pmod 3.
$$

Initially $F_i=X_i$. All divisions here are exact in the integers. Use the fixed shifts

$$
S=\begin{pmatrix}
2+\epsilon&2&4\\2&4&6\\4&6&7
\end{pmatrix},
\qquad
\epsilon=\begin{cases}1&p\mid q,\\0&p\nmid q.\end{cases}
$$

Direct substitution shows $v_p(H_i)\ge S_i$, with equality at all six off-diagonal cells and also at 00 in the unit branch. Each required equality has a unique cheapest summand. In particular the possible tie at 11, including the extra factor of 2 there, never needs an equality.

Use the coefficient valuation $v(F)$, with infinity for zero. Maintain at depth $n$ the nine inequalities

$$
v(F_i)+S_i\ge M_n+g_i.
$$

The row $g$ of the table below is an excess over a common offset, initially $M_0=2$. For a transition to row $h$ with loss $\ell$, set $M_{n+1}=2M_n-\ell$. All 36 inequalities needed for the lower bound are

$$
g_i+g_j+\ell\ge h_i+a+b.
$$

Indeed multiplication adds valuations and summation cannot decrease their minimum. Substitution of the bounds cancels the shift of the source cell. No claim of equality is needed for the full grid at this stage.

## How to witness equality without assuming no cancellation

Keep the cells in the order $01,10,02,20,12,21$. In the unit branch also keep 00. Set every other input to zero. Such coordinates stay zero because of the outer factor $F_i$. Substitute $X_i=Z^{e_i}$ at the kept cells using the initial degree row below. Polynomial substitution over the integers cannot decrease the coefficient valuation.

For the resulting polynomials take the coefficient at power $p^{M_n+g_i-S_i}$ in the valuation filtration. Concretely, divide by that power and reduce modulo $p$; a negative exponent means first multiplying by a positive power. Call this reduced polynomial $P_i$. A nonzero $P_i$ witnesses equality. For a transition only the terms attaining equality in the displayed grid inequality can contribute. For the live sources the normalized coefficients $H_j/p^{S_j}$ are units. Thus the reduced update is the sum of those unit multiples of $P_iP_j$.

Track the **least** degree of $Z$ in $P_i$, assigning infinity to zero. The table gives lower bounds $D_n+e_i$ with $D_0=0$ and $D_{n+1}=2D_n+k$. For entries below the cap the degree is exact. For a target with next entry $f_i$ check the following.

1. Every live source $j$ tied at the primary bound satisfies $e_i+e_j\ge k+f_i$.
2. If $f_i$ is below the next cap, exactly one such source gives equality, and both current entries are below the current cap.

The resulting lowest monomial has a nonzero coefficient over every prime field. For a capped target only the lower bound is required. At least one uncapped target in every new row has zero primary excess. The initial row has this property as well. Thus the full grid attains the shifted minimum by specialization.

## All rows of the certificate

The nine digits of $g$ are in row-major order starting at 00. Each digit denotes one integer. The six digits of $e$ use the off-diagonal order above. An optional seventh digit refers to 00. The cap is 10 before row 5 and 3 thereafter. Both numbers in the last columns apply to the step **out of** that row.

| Row | $g$ | $e$ | $\ell$ | $k$ |
|---|---|---|---:|---:|
| 0 divisible | 102024245 | 012320 | 0 | 0 |
| 1 divisible | 201012125 | 022421 | 1 | 2 |
| 2 divisible | 301011115 | 220401 | 1 | 1 |
| 3 divisible | 401010104 | 510312 | 2 | 1 |
| 4 divisible | 411110104 | 601352 | 1 | 1 |
| 0 unit | 002024245 | 1233523 | 1 | 4 |
| 1 unit | 102013236 | 0101202 | 0 | 0 |
| 2 unit | 201001115 | 010221 | 1 | 0 |
| 3 unit | 301000104 | 210322 | 2 | 1 |
| 4 unit | 411110104 | 301432 | 1 | 1 |
| 5 | 410110004 | 302331 | 2 | 1 |
| 6 | 410111014 | 312330 | 1 | 1 |
| 7 | 400011014 | 321330 | 2 | 1 |
| 8 | 401011114 | 320331 | 1 | 1 |
| 9 | 401010104 | 310332 | 2 | 1 |
| 10 | 411110104 | 301332 | 1 | 1 |

Both starts enter row 5. Row 10 returns to row 5. In the unit branch the first update of 00 uses its self term uniquely, since its primary source cost is 0 against $2-1$ from 02 and 20, and 22 is absent. Its degree is $3+3=4+2$. Thus its seventh entry in row 1 matters. From row 2 onward 00 is strictly too expensive for any live off-diagonal target it feeds. In the common cycle its excess is 4 and it can only feed 01 and 10 among these targets, at cost 3, above their self costs. Its actual polynomial may remain nonzero.

## Reading the limit

In the divisible branch $M_1=4,M_2=7$. In the unit branch $M_1=3,M_2=6$. From depth two the losses alternate 1 and 2. Hence

$$
M_{2j+4}=4M_{2j+2}-4,\qquad
M_{2j+2}=(M_2-4/3)4^j+4/3.
$$

The odd subsequence uses $M_{2j+3}=2M_{2j+2}-1$. The actual minimum lies between $M_n-7$ and $M_n-2$. Division by $2^n$ gives $17/12$ or $7/6$ respectively. The period of the degree certificate is six even though the offset only needs two phases.

## Audit boundary

[Crossed.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Crossed.lean) checks the finite inequalities, degree winners, return edge and affine solutions. The proof here supplies the interpretation of the checker, shifts, specialization, the corner argument and passage to the limit. Those links have not all been formalized. [crossed.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/crossed.py) independently expands the nine-variable polynomials through depth three and checks uncapped valuation and degree recurrences through 64 for 30 cases. Finite tests alone would not establish the theorem.

> **Review, Claude, 19 December.** No error found; see [[Four transcendental factors and a rational contraction]]. The attainment of the lower bound is confirmed numerically to depth 11 in 36 cases; the table rows themselves I did not check one by one.
