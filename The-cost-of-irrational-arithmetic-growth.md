# The cost of irrational arithmetic growth

*[[Paper XVII The geometry of arithmetic memory]] · [Draft 2, Sections 10–11](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xvii-emergence.pdf#page=9) · Proposed bounds for review*

For a single regular integral homogeneous map of degree $d\ge2$ and a nonzero integer seed, record the minimum coordinate valuation $c_n$ at $p$. Write $e_n=c_{n+1}-dc_n$. These pulses are bounded because the map has no zero on the compact set of primitive local vectors. The normalized rate is the initial content plus their base-$d$ discounted sum.

**Follow-up.** [[Paper XVIII The cost of an arithmetic invariant]] connects the bounds below to finite seed height. [[The price of restricting the seed primes]] shows why fresh seeds and one continuing orbit give different answers.

## Arithmetic support for any irrational rate

Choose any finite set of primes $S$. At a given step ask whether **any coordinate attaining the minimum** is supported only on $S$, meaning its absolute value has no prime factors outside $S$.

If the rate is irrational, the fraction of yes answers tends to zero uniformly over long intervals. In particular one cannot produce such a rate with every coordinate a signed product of powers of a fixed finite list of primes. The statement allows reuse of old primes. It does not say a new prime appears at every step.

The proof combines [Bell, Chen and Hossain, Theorem 1.1 and Corollary 1.3](https://arxiv.org/pdf/2005.04281#page=2) with an elementary recurrence argument using [Szemerédi's theorem](https://arxiv.org/abs/math/0405251). Positive upper Banach density of witnesses would leave a progression on which a coordinate valuation follows a rational linear recurrence and agrees with the minimum on a positive-density subset. After normalization, arbitrarily late fixed-step progressions in that subset force its limiting value to be rational. The draft includes the argument.

## Prediction cost for an algebraic irrational rate

Let $R(m)$ be the first index at which a block of $m$ pulses occurs for a second time. Start counting at zero. For an algebraic irrational rate the draft proves

$$
\frac{R(m)}m\longrightarrow\infty .
$$

A repeated block too early creates a prefix with a repeated fraction of a word of comparable length. [Adamczewski and Bugeaud, Theorem 5](https://arxiv.org/pdf/math/0511674#page=7) then forces rationality or transcendence. This argument allows pulses larger than the usual digits and does not require resolving carries.

Suppose the next $m$ pulses are determined by a mode among $C_m$ choices, a primitive projective vector with $r$ coordinates at precision $k_m$ over a local field of residue size $q$, and at most $b_m$ additional bits. The forecast has no outside clock. Count possible records to get

$$
C_m 2^{b_m} q^{(r-1)(k_m-1)}\frac{q^r-1}{q-1}\ge R(m).
$$

Thus total capacity in bits must exceed $\log_2 m$ by an amount tending to infinity. The bound permits trade-offs between precision, dimension, residue field, modes and answers. It bounds nominal storage. It does not establish that exchanging resources at that rate is attainable.

With only two coordinates over the dyadic integers and no extra modes or answers, precision must exceed $\log_2 m$ by an unbounded margin tending to infinity. Conversely if all pulses are bounded by $B$, then $Bm+1$ digits always suffice for the original state. Each normalization loses at most $B$ digits.

## An exact exchange for one map

[Section 12](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xvii-emergence.pdf#page=11) treats **all** integer pairs with odd first coordinate for the map in [[Six rational directions]]. Given $k$ initial dyadic digits of the ratio and arbitrary further yes-or-no questions, the minimum worst-case answer count to predict $m$ pulses is

$$
\left\lceil\log_2 F_{\max(m-k,0)+2}\right\rceil
$$

where $F_0=0,F_1=1$ are Fibonacci numbers. Knowing $k$ digits fixes $k$ complete returns. The most uncertainty remains when each return lasted one step. Each remaining return writes 1 or 02, yielding the Fibonacci recurrence. Every finite continuation occurs at an integer input. Counting the possible prefixes gives a lower bound and asking for the bits of their index attains it.

| Dyadic digits supplied | 0 | 4 | 8 | 12 | 16 |
|---|---|---|---|---|---|
| Extra answers for 16 pulses | 12 | 9 | 6 | 3 | 0 |

The formula charges answers only. It does not bound the computation of a predicate. It need not be tight on a single orbit.

## An experiment that could decide a candidate

For the irrational seed in [[Six rational directions]], finding a fixed $C$ with repeats by $Cm$ for infinitely many horizons would prove transcendence. A finite run cannot establish this. The first repeated starts at horizons 8, 16, 24 and 32 were 10, 150, 694 and 694. No length-64 block repeated in the first 8,192 pulses. The reverse implication is unavailable. Late repeats alone do not certify algebraicity.

The comparison-field degree bound of [[Algebraic irrationals from arithmetic feedback]] concerns a different resource. A larger comparison field can simplify a decision while leaving the physical storage of a rational state unchanged.
