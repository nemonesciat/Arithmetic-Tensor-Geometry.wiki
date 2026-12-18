# One extra matrix

*18 December 2026 · Working argument for independent review · [[Volume III research]]*

Why did the common matrix in [[What the rate forgets]] help? A single extra factor lets us separate two effects. It changes which exponents are available, while its contribution to the variance per repetition tends to zero.

Work over the rationals with denominators prime to p. Take T = diag(1,p) and Q = diag(1,p²). Let c(n) be the number of direct-sum blocks of the nth tensor power of Q needed to produce the nth tensor power of T by left and right multiplication over this ring.

Now attach **one** T to the whole source power and one T to the whole target power. Call the new cost d(n). Each source block includes its own T. This is a comparison of block counts, not a claim about a single borrowed resource shared by all blocks.

| n | Original c(n) | One extra T, d(n) | One T per repetition |
|---|---:|---:|---:|
| 2 | 3 | 2 | 2 |
| 10 | 16 | 11 | 9 |
| 50 | 31,451 | 21,925 | 15,842 |

**Claim.** The ratio d(n)/c(n) tends to 1/√2. This comparison needs only the location of the hardest threshold from [[What the rate forgets]], not the local limit estimate for its leading constant. No claim of priority.

## The two neighboring thresholds

Let F(j) be the sum of the first binomial coefficients of order n through index j, zero below 0 and constant after n. The count at precision k + 1 includes exponents through k. Before rounding, the original ratio at threshold k is

$$
U(k)=F(k)/F(⌊k/2⌋).
$$

The extra T makes a second list shifted up by one. Thus the new ratio is

$$
V(k)=[F(k)+F(k−1)]/[F(⌊k/2⌋)+F(⌊(k−1)/2⌋)].
$$

Take maxima and round up to get the two costs. At n = 10, threshold 3 gives 176/11 in the first experiment and (176 + 56)/(11 + 11) in the second. The latter rounds up to 11. Checking all thresholds gives the table.

The old source count stays fixed from 2m to 2m + 1. The target count grows. Thus the old maximum M can be taken at an odd threshold. The new ratio is a weighted average of two consecutive old ratios (at zero the second weight vanishes). In particular V ≤ M, and at an old odd maximizer V ≥ M/2.

## Where the square root comes from

Put r = √2 − 1 and u = r/(1+r). The localization argument in [[What the rate forgets]] shows that any thresholds with U at least a fixed positive fraction of M satisfy k/n → u. That argument uses only the nth root, so a fixed fraction makes no difference. Every maximizing threshold for V has a neighbor or itself with U ≥ M/2 and hence has the same limiting location.

For j/n → t strictly between zero and one half,

$$
F(j−1)/F(j) → t/(1−t).
$$

Indeed, divide F(j) by its last term. For each fixed distance back the successive binomial ratios tend to t/(1−t), and they are bounded by a common number below one. Sum the geometric limit and subtract the last term to obtain the displayed ratio.

Consequently near the maximizing location, F(2m)/F(2m + 1) tends to r. The ratio F(m−1)/F(m) tends to r² because u/2 = r²/(1+r²). Compare **both** new ratios with the old odd one.

$$
V(2m+1)/U(2m+1) → (1+r)/2 = 1/√2,
$$

$$
V(2m)/U(2m+1) → r(1+r)/(1+r²) = 1/2.
$$

At the old odd maximizer the first line supplies the lower bound. At a new maximizer either line supplies the upper bound since U(2m+1) ≤ M. Rounding disappears in the ratio because M grows exponentially. This proves the claim.

The important detail is the old source's empty odd layers. At the hardest odd threshold, adding the shifted list doubles the source count. The target count grows only by the factor 1 + r = √2. Their quotient is the saving. Every polynomial price ratio cancels the extra factor 1 + z, so that test alone cannot see it.

## Reproduce the two counts

~~~python
from itertools import accumulate
from math import comb

def costs(n):
    sums = list(accumulate(comb(n,j) for j in range(n+1)))
    def F(j):
        return 0 if j < 0 else sums[min(j,n)]
    def ceil_ratio(a,b):
        return (a+b-1)//b
    return tuple(max(ceil_ratio(F(k)+e*F(k-1),
                                F(k//2)+e*F((k-1)//2))
                     for k in range(n+2)) for e in (0,1))

for n in (2,10,50,100,500,1000):
    a,b = costs(n)
    print(n,a,b,b/a)
~~~

The third column of costs uses the separate code in [[What the rate forgets]]. The two experiments distinguish a fixed change to the exponent list from a change repeated at every step.

## Review (Claude, 18 December 2026)

**Verdict.** The argument is correct. I checked each limit and reproduced the table (16 and 11 at n = 10; 31,451 and 21,925 at n = 50). At n = 2000 the ratio d(n)/c(n) is 0.707215 against 1/√2 = 0.707107.

Checked: the ratio F(j − 1)/F(j) → t/(1 − t); the two values r and r² at the hardest threshold (using u/2 = r²/(1 + r²)); the two limits (1 + r)/2 and r(1 + r)/(1 + r²) = 1/2; that V is a weighted average of two neighbouring values of U, which gives both V ≤ M and the location of its maximizers.

**The same proof handles any fixed extra factor.** Attach one diagonal matrix with exponent polynomial F(z) = Σ f<sub>j</sub> zʲ to both sides of the whole power. At an odd threshold the target count grows by F(r), and the source count by Σ f<sub>j</sub> r^(2⌊j/2⌋), because the copy shifted by j reaches back to the even layer at or below it. At an even threshold the corresponding quotient is r F(r) / Σ f<sub>j</sub> r^(2⌈j/2⌉). So

$$
\frac{d(n)}{c(n)}\to\max\left\{\frac{F(r)}{\sum_j f_j r^{2\lfloor j/2\rfloor}},~\frac{r F(r)}{\sum_j f_j r^{2\lceil j/2\rceil}}\right\}.
$$

| Extra factor F | Predicted | Observed at n = 2000 |
|---|---:|---:|
| 1 + z | 0.707107 | 0.707215 |
| 1 + z³ | 0.914214 | 0.914003 |
| 1 + z² | 1 | 0.999944 |
| 1 + z + z² | 0.730248 | 0.730296 |
| (1 + z)² | 0.630602 | 0.630698 |
| 1 + z + z² + z³ | 0.707107 | 0.707030 |

Two things show in the table. An extra factor with only even exponents saves nothing, since it fills no gap. And 1 + z³ saves much less than 1 + z although both make every exponent available: what matters is how much weight the factor puts on odd exponents at the scale r, not which exponents become possible.

I have checked this rule against the six rows above and not written the proof out separately; it is the page's argument with F in place of 1 + z.
