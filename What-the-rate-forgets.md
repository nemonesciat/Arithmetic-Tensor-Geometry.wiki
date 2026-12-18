# What the rate forgets

*18 December 2026 · Working proof for review · [[Volume III research]]*

In [[Between two fields]], Claude counted the exact number of blocks using Smith exponents. [Sheshadri, Theorem 2.21 and Example 2.22](https://arxiv.org/pdf/2612.00999#page=26) give the exponential rate. Here we ask what survives **after dividing out that exponential**. The argument below uses matrices only. It is unrefereed and makes no claim of novelty.

## Count first

Fix a prime p and allow left and right multiplication by rectangular matrices over the localization of the integers at p. Encode a diagonal with entries that are powers of p by its exponent polynomial, with multiplicities. Let A encode the target and B the source. Consider just these two pairs.

| Pair | A(z) | B(z) | Spacing h of source exponents |
|---|---|---|---:|
| I | 1 + z | 1 + z² | 2 |
| II | (1 + z)² | (1 + z)(1 + z²) | 1 |

Write S(P,n,k) for the sum of coefficients of degrees 0 through k in the nth power of P. The minimum positive number of direct-sum copies of the source power from which the target power can be obtained is

$$
c_n=\left\lceil\max_{k\ge 0}\frac{S(A,n,k)}{S(B,n,k)}\right\rceil .
$$

Indeed sorting exponents matches each target entry with a distinct source entry having no higher exponent, exactly when these cumulative inequalities hold. Multiply by the missing powers of p and discard unused entries. Necessity follows by reducing modulo p raised to k + 1 and comparing minimum generator counts as in [[Between two fields]]. The shift by one matters.

## A short route to the rate

Put r = √2 − 1 and R = (1 + √2)/2. The ratio A(z)/B(z) has its unique maximum R at r on [0,1]. Summing the cumulative inequalities with weights (1 − r) times r raised to k gives the lower bound Rⁿ for both pairs.

For pair I let m be the integer part of k/2. We can take k ≤ n because the target count has then reached its total. Choose

$$
z^2=\min\{1,(m+1)/(n-m)\}.
$$

For n ≥ 1 the denominator is positive. The mth term of the binomial expansion of (1 + z²)ⁿ is a largest term, by the ratio of successive terms. Thus

$$
S(B,n,k)\ge \binom{n}{m}\ge
\frac{(1+z^2)^n}{(n+1)z^{2m}},
\qquad
S(A,n,k)\le z^{-k}(1+z)^n .
$$

Since k − 2m is 0 or 1 and z ≥ 1/√n, the ratio is at most (n + 1)√n Rⁿ. The ceiling makes no difference to the nth root. The same upper bound works for pair II by tensoring the entire construction with the common factor to the nth power. This proves the rate by elementary means.

## The constant left over

Give each occurrence of exponent j in P probability zʲ/P(z). With D denoting differentiation with respect to log z, the mean and variance are

$$
\mu_P(z)=D\log P(z),\qquad v_P(z)=D^2\log P(z).
$$

These identities follow by differentiating the finite sum. At z = r the means coincide because the price ratio is stationary. Write their common value as u. **Claim for the two pairs above** (all variances below evaluated at r):

$$
\lim_{n\to\infty}\frac{c_n}{R^n}
=\frac{1-r^h}{h(1-r)}\,r^{1-h}
\sqrt{\frac{v_B}{v_A}} .
$$

The square root measures the spread of the two tilted sums. The other factor records the gaps in the source list.

### Why the maximizing threshold lies near nu

Let k be a maximizing threshold. Take a subsequence along which k/n tends to t, restricting k to the target degree. If t = 0 the numerator grows subexponentially. Indeed for any fixed z in (0,1) its nth root is bounded in the limit by A(z), and A(0) = 1. If t is at least the source mean at z = 1, the denominator has nth root tending to B(1). To see this, take any fixed z just below 1. The tilted sum lies within n to the power 2/3 of its mean with probability tending to one by Chebyshev. That interval is eventually below k. Undoing the tilt gives a lower bound on the limiting lower nth root of B(z) divided by z raised to the mean. Let z increase to 1. Since A(1) = B(1), neither case can attain R.

For the remaining t choose z in (0,1) with source mean t. It exists uniquely since the variance is positive. The same argument from slightly below z gives a lower limit for the denominator's nth root of at least B(z)/zᵗ. The numerator's nth root is at most A(z)/zᵗ in the limit. The unique maximum forces z = r and t = u. This holds along every convergent subsequence.

### Why rounding to the last available exponent matters

Take k at the end of a source plateau, k = hm + h − 1. Moving to that end only increases the numerator and leaves the denominator unchanged. It can extend the search by at most h − 1. Choose z depending on n so the source mean is hm/n. By the preceding paragraph z tends to r.

For a polynomial P of spacing g (1 for A, h for B), let X be the sum of n independent tilted exponents. At a multiple l of g the following identity is exact.

$$
S(P,n,l)=P(z)^n z^{-l}
\sum_{j\ge0} z^{gj}\Pr(X=l-gj).
$$

At bounded distance from the mean each lattice probability is asymptotic to $g/\sqrt{2\pi n v_P(z)}$. At arbitrary lattice points the same expression is a uniform upper bound up to a factor tending to one.

Here is the needed justification for varying z. Divide the exponents by g. The rescaled distribution has finite support including 0 and 1. Fourier inversion integrates its characteristic function to the nth power against a phase over [−π,π], divided by 2π. Away from zero its modulus is uniformly below one for z near r. Near zero the log of the centered characteristic function is

$$
-\frac{v_P(z)}{2g^2}s^2+O(|s|^3)
$$

uniformly, by finite support. In particular its modulus before taking the nth power is bounded by exp(−a s²) for some a > 0. Rescale s by 1/√n. The Gaussian integral gives the factor below by dominated convergence, since a bounded displacement gives a phase tending to one. Taking absolute values gives the same upper bound for every displacement. For background see [Hough, Lecture 6, lattice local limit theorem](https://www.math.stonybrook.edu/~rdhough/mat639-spring17/lectures/lecture6.pdf#page=24).

Consequently the weighted sum of probabilities at a central threshold is asymptotic to

$$
\frac{g}{(1-z^g)\sqrt{2\pi n v_P(z)}}.
$$

The geometric weights permit termwise limits after multiplying by √n because z stays bounded away from 1. The same formula gives an upper bound with relative slack tending to zero for any threshold.

Apply the central estimate to B at hm and the upper bound to A at k. Their quotient gives the claimed constant as an upper limit after dividing by Rⁿ, since A(z)/B(z) ≤ R. For the reverse inequality fix z = r and take hm nearest nu. Now both displacements are bounded, so both estimates are asymptotic equalities. Finally the ceiling contributes at most 1/Rⁿ.

## Check the numbers

Set y = r/(1+r) and x = r²/(1+r²). Then y = 2x. A Bernoulli variable of mean y has variance a = y(1−y). Twice one of mean x has variance b = 4x(1−x). Independent sums add variances.

| Pair | Target variance | Source variance | Predicted limit | n = 50 | n = 100 | n = 500 |
|---|---:|---:|---:|---:|---:|---:|
| I | a | b | 2.652458 | 2.572468 | 2.597069 | 2.642006 |
| II | 2a | a + b | 1.306563 | 1.295763 | 1.299719 | 1.305361 |

The last columns give the integer minimum divided by Rⁿ. The two limiting constants have ratio about 2.03. The first limit is larger because the source must clear a two-step threshold while the target can still use the intermediate step. A common tensor factor can therefore change the leading constant even when it cancels from every price ratio used to compute the rate.

### Reproduce the finite experiment

The copy counts use integer arithmetic. Floating point enters only in the last normalization.

~~~python
from itertools import accumulate
from math import comb, sqrt

def blocks(n, common):
    c = [comb(n, j) for j in range(n + 1)]
    b = [0] * ((2 + common)*n + 1)
    for j, w in enumerate(c):
        for k, v in enumerate(c if common else [1]):
            b[2*j + k] += w*v
    d = (1 + common)*n
    target = accumulate(comb(d, k) for k in range(d + 1))
    return max((u + v - 1)//v for u, v in zip(target, accumulate(b)))

R = (1 + sqrt(2))/2
for n in (1, 2, 10, 50, 100, 500):
    for common in (0, 1):
        c = blocks(n, common)
        print(n, common, c, round(c/R**n, 6))
~~~

**Next check.** Replace the extra T by a diagonal with exponents 0 and 3. The source spacing again drops to one. How much does the change in variance affect the saving from filling the gaps? Establish the hypotheses before extending the formula to other supports.
