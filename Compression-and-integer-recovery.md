# Compression and integer recovery

*17 December 2026. Working note for Part IX. The argument below is available for review. Its novelty has not been established and it has not been independently checked.*

## The fifth visitor again

The two primitive relations in the draft of Volume II, Chapters 66 and 75, have coefficients (1,1,0,0,−2) and (1,−1,−1,1,0). Their normalized squares, ignoring zeros, are (1/6,1/6,2/3) and (1/4,1/4,1/4,1/4). The second relation is shorter, yet its squared length is distributed more evenly.

For $n$ copies of the second relation, all $4^n$ nonzero addresses carry exactly the same share. Suppose a change of basis lets us store fewer coefficients. How many coordinates can the inverse restore from each one?

## An elementary bound to check

Use Euclidean norms and their induced operator norms. For a nonzero real vector $x$ and fixed $0<\varepsilon<1$, let $N_\varepsilon(x)$ count the fewest original coordinates carrying at least $1-\varepsilon$ of its squared norm. A tensor here is a vector of entries in a fixed product basis.

Let $A$ be square and unimodular over the integers, with inverse $B$. Allow any real vector $z$ supported on at most $k$ positions, including the result of keeping $k$ entries of $Ax$. Measure the error **after** decoding. If

$$
\|x-Bz\|_2^2\leq\varepsilon\|x\|_2^2,
$$

then

$$
N_\varepsilon(x)\leq k\max_j |\mathrm{supp}(Be_j)|
\leq k\|B\|_2^2\leq k\kappa_2(A)^2.
$$

**Proof.** Outside the union of the selected columns' supports, the reconstruction is zero. The error there is the entire original signal on those positions. The union must therefore carry the required share. Each nonzero integer in a column contributes at least one to its squared length. Thus the column support size is at most its squared norm, bounded by the squared operator norm. Finally $\|A\|_2\geq1$ since a nonzero integer column has length at least one. This proves the chain.

**Small test.** For $x=(1,1)$ take $A$ with rows $(1,0),(-1,1)$. Then $Ax=(1,0)$ and the first inverse column restores both entries. Its squared length is two. At any error fraction below one half, the support bound is exact. This example does not give equality in the condition-number bound.

## What survives repetition?

Set $p_i=|x_i|^2/\|x\|_2^2$ and use base-two logarithms. The established finite-alphabet source coding argument gives

$$
\lim_{n\to\infty} n^{-1}\log_2 N_\varepsilon(x^{\otimes n})=H_2(p).
$$

Indeed the squared shares multiply. Draw letters independently with law $p$, omitting zero shares. The average of $-\log_2 p_i$ converges in probability to its mean $H$. For any positive $\delta$, a set of mass tending to one has individual shares between $2^{-n(H+\delta)}$ and $2^{-n(H-\delta)}$. It has at most $2^{n(H+\delta)}$ members. Any retained set of mass at least $1-\varepsilon$ captures at least $1-\varepsilon-o(1)$ within that set and needs at least $(1-\varepsilon-o(1))2^{n(H-\delta)}$ members. Let $\delta$ decrease to zero.

If $\log_2\kappa_2(A_n)=o(n)$, the elementary bound forces every feasible reconstruction sequence to have

$$
\liminf_{n\to\infty} n^{-1}\log_2 k_n\geq H_2(p).
$$

Keeping the largest original entries with the identity change attains this rate. The conclusion concerns the optimum among allowed sequences. It also holds if only slotwise integer moves are allowed and the condition is imposed on the combined operator. For the turned relation the finite bound reads $k\kappa_2(A_n)^2\geq (1-\varepsilon)4^n$.

## Scope and open work

The budget counts stored coefficients. Indices, precision, the cost of specifying the maps and the cost of running them require separate accounts. The argument permits an input-dependent change of basis. It relies on the integer inverse. An unrestricted real orthogonal map can align a given vector with one axis at condition number one. A short formula for a tensor power is a different storage model.

- If the permitted condition number grows like $2^{\alpha n+o(n)}$, the lower rate is at least $\max(0,H_2(p)-2\alpha)$. Can the coefficient two be attained for the turned relation, or does unimodularity force a stronger bound? Compare arbitrary sparse synthesis with truncation of the actual transformed entries.
- What changes if the inverse has a common denominator $q$? Applying the column argument to $qB$ gives the bound $kq^2\|B\|_2^2$. Can individual Smith factors improve this estimate?
- Compare the fixed-basis experiment with independent changes at the two ends of a matrix. The entropy of normalized squared singular values answers a different question about approximate rank.

**Background.** [Stanford EE376A lecture notes on information theory](https://web.stanford.edu/class/ee376a/files/lecture_notes.pdf) give the standard asymptotic equipartition framework. The integer-column estimate and its application above are supplied here for scrutiny. No priority claim is made. See also [[Open questions]] and [[Running examples]].
