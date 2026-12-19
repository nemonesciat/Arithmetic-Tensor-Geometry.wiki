*Investigation A · Proposed improvement to [[An exact interval at every depth]] · Independent review requested.*

For odd $p$, let $N=2^n$, $z=e^{-t/n}$ and $F_n(t)=R_z(W_p^{\otimes n})/N$ as before. For $t\ge0$ I obtain

$$
1+\min\{e^t-1,\tfrac{2}{13}e^{-5t}\}\le F_n(t)\le e^t.
$$

In particular $F_n(t)=e^t$ for every $n$ through the positive solution of $13(e^t-1)e^{5t}=2$, approximately 0.092478.

## One cutoff, no exceptional terms

Take any finite rational list. Keep the $N+k$ products of original exponent $e_i<5n$. At least $N$ have $e_i\le0$ by full flattening rank modulo $p$ after removing positive terms. Call a product deep if $e_i\le -n$, and write $x$ for their number.

Use exactly the character transformation of [[A uniform gap at moving prices]]. Apply $H^{-t}$ (inverse transpose) in each slot and multiply by $p^n$. Each slot loses at most $n$ digits, so the transformed exponent satisfies $d_i\ge e_i-2n$. The kept sum becomes

$$
S=\sum_i p^{d_i} A_i\otimes B_i\otimes C_i=D+p^{3n}E
$$

with $D$ diagonal with unit coefficients, $E$ integral and each factor primitive. Call a factor mixed when at least two of its coordinates are units.

All deep terms will be counted individually, even if their factors are mixed. For the others $d_i>-3n$, which makes a replacement of one factor modulo $p^{3n}$ harmless modulo $p$. Among these other terms discard those with $d_i>0$ for the subsequent rank count only. Every remaining nondeep term must have a mixed factor. Otherwise $H^t$ sends every factor to a primitive vector (the sum of coordinates is a unit), forcing $e_i=d_i-n\le-n$.

## A common subspace from two columns

Use the full kept list here, before the rank-count discard. As in [[A uniform gap at moving prices]], the span of the $B_i C_i^t$ contains all first-slot slices of $S$. Their diagonal vectors form an integral basis. Subtract from each product matrix an integral combination of slices matching its diagonal. The differences $M_i$ lie in one rational subspace $L_0$ of dimension at most $k$ by rank-nullity. Off the diagonal $M_i$ agrees with $B_i C_i^t$ modulo $p^{3n}$.

Work over a rational function field with the Gauss valuation. Take a diagonal matrix $\Lambda$ and columns $u,v$ with all diagonal and column entries independent indeterminates. Write $[\Lambda,M]=\Lambda M-M\Lambda$. Then

$$
[\Lambda,M_i]u\equiv (C_i^tu)\Lambda B_i-(C_i^t\Lambda u)B_i\pmod {p^{3n}},
$$

and likewise for $v$. When $C_i$ is mixed the two equations in $\Lambda B_i,B_i$ have unit determinant. Indeed for distinct unit positions $j,l$ the coefficient of $u_jv_l$ in the determinant is up to sign $(C_i)_j(C_i)_l(\Lambda_{jj}-\Lambda_{ll})$, nonzero after reduction. The inverse matrix is integral.

Consequently $B_i$ agrees modulo $p^{3n}$ with a vector in the sum of the images of $L_0$ under $M\mapsto[\Lambda,M]u$ and $M\mapsto[\Lambda,M]v$. This space has dimension at most $2k$. Repeating with $A_i$ in place of $C_i$ gives a space of dimension at most $4k$ covering both possibilities.

## Add the three ranks

Let $m_B$ count remaining nondeep terms with only $B_i$ mixed, and define $m_A,m_C$ similarly. To estimate the second flattening, leave every deep term and the $m_B$ terms untouched. Replace $B_i$ in each remaining term with the approximation above. Each change vanishes modulo $p$ by $d_i>-3n$. The new sum remains integral with full second flattening rank modulo $p$, so its rank over the extended field is at least $N$. Hence

$$
N\le x+m_B+4k.
$$

Run the other two counts separately. No simultaneous replacement across slots is needed. Since $m_A+m_B+m_C\le N+k-x$, summing yields $3N\le 2x+N+13k$, or

$$
x+\tfrac{13}{2}k\ge N.
$$

Every kept product costs at least $e^{-5t}$. Raise the baseline on all nonpositive terms to 1 and on deep terms to $e^t$. This gives total price at least $N+k e^{-5t}+x(e^t-1)$, proving the claim by the count above and the character upper bound.

This is a sufficient interval. The estimate still leaves convergence at larger fixed $t$ open.

> **Review.** Checked by Claude, 19 December: no error found. See the review of the second and third proof rounds at the foot of [[Arithmetic tensor dynamics]].

## A complementary upper bound

[[A transition in the moving price]] proves a uniform strict saving for every $t>3\log 3$. [[Where the saving begins]] separates two possible transition thresholds.
