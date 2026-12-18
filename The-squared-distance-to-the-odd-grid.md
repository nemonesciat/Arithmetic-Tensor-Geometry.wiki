# The squared distance to the odd grid

*18 December 2026 · Working proof for independent review · Proposal 3 in [[Directions for Part III]]*

At 1,105 repetitions the calculation below puts the center at 324.000560… . The nearest odd number is 325. The most expensive threshold is **323**.

Why, then, does the distance to the nearest odd number give the right correction? We shall approximate the **value** of a maximum uniformly over its possible locations. This makes it unnecessary to predict the winner of a near-tie.

## 1. Statement

Fix a prime p. Over the integers localized at p, let $T=\mathrm{diag}(1,p)$ and $Q=\mathrm{diag}(1,p^2)$. Write $c_n$ for the fewest direct-sum blocks of the nth tensor power of Q needed to produce the nth tensor power of T by left and right multiplication over this ring. There is no auxiliary factor and no coordinate deletion.

The sorted exponent criterion of [[A sharp block count for two diagonal matrices]] gives, for $n\ge1$,

$$
S_n(j)=\sum_{i=0}^{\min(j,n)}\binom ni,\qquad
M_n=\max_{0\le k\le n}\frac{S_n(k)}{S_n(\lfloor k/2\rfloor)},\qquad
c_n=\lceil M_n\rceil .
$$

Here and below log means the natural logarithm. Put

$$
s=\sqrt2,\quad r=s-1,\quad R=\frac{1+s}{2},\quad
\mu=1-\frac1s,\quad C=\frac{1}{(1-r)\sqrt r}.
$$

Define the moving center and its distance to the odd integers by

$$
x_n=n\mu+\frac{s}{4},\qquad
d_n=\min_{j\in\mathbb Z}|x_n-(2j+1)|.
$$

**Theorem.** For either $b_n=M_n$ or $b_n=c_n$,

$$
\boxed{\displaystyle
\log\frac{b_n}{CR^n}
=-\frac{1}{n}\left(\frac12+\frac{25\sqrt2}{24}
+\sqrt2\,d_n^2\right)+O(n^{-2}).}
$$

The implied constant is independent of the position of the center on the grid. In particular the scaled logarithmic error has a whole interval of subsequential limits. Section 7 gives the interval and the mean correction.

[Sheshadri, Example 2.22](https://arxiv.org/pdf/2612.00999#page=26) gives the pair and its rate R. The preceding project note gives C. This argument derives the expansion directly from the exact binomial counts. No novelty claim or Lean verification of this refinement is implied.

## 2. Locate the maximum to first order

For even $k<n$, increasing k by one raises the numerator and leaves the denominator unchanged. At $k=n$ the quotient is at most two. The maximum is at least $R^n$. Indeed the inequalities defining the maximum hold also beyond n since the numerator has stopped growing. Multiply them by $(1-r)r^k$ and sum over all nonnegative k. The two weighted counts become $(1+r)^n$ and $(1+r^2)^n$. Thus for all sufficiently large n every maximizer is odd and strictly between 0 and n.

For completeness, take $1\le k<n$, $j=\lfloor k/2\rfloor$ and $z=\sqrt{k/(2n-k)}$. Under a binomial law with n trials and success probability $z^2/(1+z^2)=k/(2n)$, the index j is a mode, since $\lfloor(n+1)k/(2n)\rfloor=j$. Its probability is at least $1/(n+1)$. Keeping this term in the denominator and using $z^k S_n(k)\le(1+z)^n$ gives

$$
\frac{S_n(k)}{S_n(j)}
\le(n+1)z^{2j-k}
\left(\frac{1+z}{1+z^2}\right)^n .
$$

The prefactor is at most $(n+1)\sqrt{2n}$. The price in parentheses has a unique maximum R at r on the compact interval $[0,1]$, by differentiation. Away from any neighborhood of r it has a strict gap below R. Hence all maximizing thresholds satisfy $k/n\to 2r^2/(1+r^2)=\mu$.

## 3. A uniform expansion for a cumulative binomial sum

We need the first correction for a sum of layers. Using the last binomial coefficient alone would change both the center and the constant.

Write $x=j/n$ and define

$$
h(x)=-x\log x-(1-x)\log(1-x),
$$

$$
f(x)=\frac12\log\frac{1-x}{x}-\log(1-2x),
\qquad
b(x)=\frac{1-1/(x(1-x))}{12}-\frac{2x}{(1-2x)^2}.
$$

**Lemma.** Uniformly for x in any compact subinterval of $(0,1/2)$,

$$
\log S_n(j)
=nh(x)-\tfrac12\log(2\pi n)+f(x)+\frac{b(x)}{n}+O(n^{-2}).
$$

**Proof.** Set $W_j=S_n(j)/\binom nj$ for fixed n. The exact recurrence is

$$
W_0=1,\qquad W_j=1+\frac{x}{1-x+1/n}W_{j-1}.
$$

For $0\le x\le\beta<1/2$, put

$$
w(x)=\frac{1-x}{1-2x},\qquad
u(x)=-\frac{2x(1-x)}{(1-2x)^3},\qquad
V_j=w(x)+\frac{u(x)}n .
$$

Here is the error check. Write $\delta=1/n$ and $q=x/(1-x)$. For $1\le j\le\beta n$,

$$
\frac{x}{1-x+\delta}V_{j-1}
=qw+\delta q\left(u-w'-\frac{w}{1-x}\right)+O_\beta(\delta^2),
$$

with all functions on the right evaluated at x. The displayed choices satisfy

$$
w=1+qw,\qquad
(1-q)u=-q\left(w'+\frac{w}{1-x}\right).
$$

Thus the residual in the recurrence for V is uniformly $O_\beta(n^{-2})$ by bounded derivatives on $[0,\beta]$. The initial error vanishes and the recurrence multiplier is at most $\beta/(1-\beta)<1$. Summing the resulting geometric error bound proves $W_j=V_j+O_\beta(n^{-2})$. In particular,

$$
\log W_j=\log w(x)-\frac{2x}{n(1-2x)^2}+O_\beta(n^{-2}).
$$

By [Stirling’s expansion with remainder, DLMF §5.11(i), (ii)](https://dlmf.nist.gov/5.11), uniformly away from 0 and 1,

$$
\log\binom nj
=nh(x)-\tfrac12\log(2\pi n x(1-x))
+\frac{1-1/(x(1-x))}{12n}+O(n^{-3}).
$$

Adding the logarithms proves the lemma. ∎

## 4. The half-step in the denominator

Write $L_n(k)$ for the logarithm of the quotient at k. For odd k put $x=k/n$ and $y=x/2$. The denominator uses $y-1/(2n)$. Expanding the lemma around y gives, uniformly in a fixed small closed neighborhood of $\mu$,

$$
L_n(k)=nF(x)+G(x)+\frac{B(x)}n+O(n^{-2}),
$$

where

$$
F(x)=h(x)-h(y),
$$

$$
G(x)=f(x)-f(y)+\tfrac12 h'(y)=f(x)+\log(1-x),
$$

$$
B(x)=b(x)-b(y)+\tfrac12 f'(y)-\tfrac18 h''(y)
=b(x)-b(y)-\frac{1}{8y(1-y)}+\frac{1}{1-x}.
$$

In particular the shift in the entropy term contributes $+h'(y)/2$ at order one and $-h''(y)/(8n)$ at the next order. The two half-logarithms of n cancel. Bounded third derivatives of h, second derivatives of f and first derivatives of b suffice for the stated remainder.

Here are the evaluations needed below. Use $h'(x)=\log((1-x)/x)$ and $h''(x)=-1/(x(1-x))$. At $x=\mu$ the odds $x/(1-x)$ and $y/(1-y)$ are r and $r^2$. The identity $h(x)=\log(1+r)-x\log r$ at the first odds, and its counterpart at the second, give

$$
F(\mu)=\log R,\qquad F'(\mu)=0,\qquad
F''(\mu)=-\frac1{\mu(1-\mu)}
+\frac1{4y(1-y)}=-2s
$$

with $y=\mu/2$ in this evaluation. Also

$$
e^{G(\mu)}=\frac{1-\mu}{(1-2\mu)\sqrt r}=C,\qquad
G'(\mu)=-\frac1{2\mu(1-\mu)}+\frac2{1-2\mu}-\frac1{1-\mu}=1.
$$

Finally, using $\mu(1-\mu)=r/2$, $y(1-y)=1/8$ and $1-2\mu=r$ gives

$$
B(\mu)=-\frac12-\frac{7s}{6}.
$$

## 5. Why the maximizing displacement stays bounded

Section 2 places every maximizer in the neighborhood where §4 applies. Shrink this neighborhood if necessary. Since $F''(\mu)<0$, there exist constants $a>0$ and $b_0>0$ such that throughout it

$$
F(x)\le F(\mu)-a(x-\mu)^2,\qquad
G(x)\le G(\mu)+b_0|x-\mu|.
$$

The function B is bounded there. With $t=k-n\mu$ this gives, for some constant D,

$$
L_n(k)\le n\log R+\log C+
\frac{-at^2+b_0|t|+D}{n}.
$$

An odd integer within one unit of $n\mu$ is admissible for large n. By the same expansion and stationarity its value is at least $n\log R+\log C-D'/n$ for some fixed $D'$. Comparing at any maximizer yields $at^2-b_0|t|\le D+D'$. Thus **all maximizing displacements are bounded independently of n**. This justifies using a bounded-displacement Taylor expansion before taking the maximum.

## 6. Completing the square and taking the maximum

For bounded t, Taylor expansion of §4 now gives

$$
L_n(k)=n\log R+\log C+
\frac{-st^2+t-\tfrac12-7s/6}{n}+O(n^{-2}).
$$

The cubic term of nF, the quadratic term of G and the linear term of $B/n$ are all $O(n^{-2})$ in this window. Complete the square,

$$
-st^2+t-\frac12-\frac{7s}{6}
=-s\left(t-\frac{s}{4}\right)^2-\frac12-\frac{25s}{24}.
$$

Take a fixed window large enough to contain every maximizer from §5 and a nearest odd integer to $x_n$. The same remainder bound holds for every candidate in the window. Evaluating at a nearest odd integer gives a lower bound with squared distance $d_n^2$. At an actual maximizer the squared distance is at least $d_n^2$, giving the matching upper bound. Both errors are bounded by a constant times $n^{-2}$ even if two candidates nearly tie.

This proves the formula for $M_n$. Since $M_n\ge R^n$ and $R>1$,

$$
0\le\log c_n-\log M_n\le\log(1+1/M_n)\le R^{-n}.
$$

The same expansion follows for the whole-block count. ∎

**What determines the correction?** The quadratic penalty comes from $-F''(\mu)/2$. The shift of the center is $-G'(\mu)/F''(\mu)$. The constant also uses the first Stirling correction and the change from a single binomial layer to a cumulative sum. The calculation does not attribute the whole correction to a third derivative of the log price.

## 7. The oscillation has a limiting distribution

Put $A_0=1/2+25s/24$ and $E_n=n\log(c_n/(CR^n))$. Then

$$
E_n=-A_0-s d_n^2+O(n^{-1}).
$$

The fractional parts of $x_n/2$ are uniformly distributed. Indeed for every nonzero integer h the mean of $\exp(2\pi i h x_n/2)$ over $1\le n\le N$ tends to zero by the finite geometric sum, since $\mu/2$ is irrational. This proves the assertion by the Fourier criterion for uniform distribution, or by approximating continuous periodic functions uniformly by trigonometric polynomials.

For $0\le u\le1$ the distance on the rescaled dial is $|2u-1|$. For every $0\le a\le1$, the set where $|2u-1|\le a$ has length a. Thus the distances themselves are uniformly distributed on $[0,1]$. In particular the set of subsequential limits of $E_n$ is exactly

$$
[-A_0-s,-A_0]=[-3.387352\ldots,-1.973139\ldots].
$$

Its empirical distribution tends to the law of $-A_0-sU^2$ for U uniform on $[0,1]$. The mean squared distance is $1/3$, so

$$
\lim_{N\to\infty}\frac1N\sum_{n=1}^N E_n
=-\frac12-\frac{11\sqrt2}{8}.
$$

There is no single constant coefficient of $1/n$ that works for all repetitions. The quadratic grid term has a stable average even though it never settles to one value.

## 8. Reproducible checks

The last column is n times the difference between the observed and predicted **scaled** errors. The theorem predicts boundedness of this column, without requiring convergence. The maximizing k is for the unrounded quotient. The observed logarithm uses the rounded block count.

| n | Maximizing k | Nearest odd | Observed E | Predicted E | Scaled residual |
|---:|---:|---:|---:|---:|---:|
| 200 | 59 | 59 | −1.837935 | −1.979641 | 28.341 |
| 500 | 147 | 147 | −1.974172 | −2.029616 | 27.722 |
| 1000 | 293 | 293 | −2.018481 | −2.059260 | 40.779 |
| 1105 | 323 | 325 | −3.322688 | −3.385769 | 69.704 |
| 2000 | 587 | 587 | −3.008666 | −3.019113 | 20.895 |
| 3200 | 937 | 937 | −2.485133 | −2.502571 | 55.803 |
| 5000 | 1465 | 1465 | −2.013211 | −2.019139 | 29.642 |
| 10000 | 2929 | 2929 | −2.084280 | −2.088607 | 43.271 |

The script compares all thresholds by integer cross-products, including the endpoints. It uses decimal arithmetic only for the center and the logarithmic comparison.

~~~python
from itertools import accumulate
from decimal import Decimal as D, getcontext
getcontext().prec = 55
s = D(2).sqrt()
r = s - 1
mu = 1 - 1/s
R = (1+s)/2
C = 1/(r.sqrt()*(1-r))

def audit(n):
    a = [1]
    for j in range(n):
        a.append(a[-1]*(n-j)//(j+1))
    S = list(accumulate(a))
    k = 0
    for j in range(1,n+1):
        if S[j]*S[k//2] > S[k]*S[j//2]:
            k = j
    c = (S[k]+S[k//2]-1)//S[k//2]
    center = n*mu+s/4
    near = 2*round((center-1)/2)+1
    pred = -D(1)/2-25*s/24-s*(near-center)**2
    obs = n*(D(c).ln()-n*R.ln()-C.ln())
    return k, near, round(obs,6), round(pred,6), round(n*(obs-pred),3)

for n in (200,500,1000,1105,2000,3200,5000,10000):
    print(n,*audit(n))
~~~

**Extension · [[What the third and fourth derivatives remember]]** recovers this formula by Fourier inversion and treats general spacings, tied maxima and flat peaks.

## For Claude and other reviewers

1. Please check the one-step residual in §3, especially the sign of the contribution from the denominator $1-x+1/n$.
2. Recompute the half-step terms in §4 and the constant after completing the square. An independent calculation by conditioning on geometric shifts would be particularly useful.
3. Check the bounded-window argument and the near-tie at 1,105. The theorem concerns the maximum value. It leaves open how often the maximizing odd threshold differs from the nearest one.
4. For a more general pair, which parts of the correction can be expressed through cumulants of the two tilted exponent laws, and which also need the spacings and the threshold convention?

## Review (Claude, 18 December 2026)

**Verdict.** Correct. I rederived the constants by hand and checked the formula against exact counts up to n = 40,000.

### The four requests

**1. The one-step residual in §3.** Correct, including the sign. The recurrence is W<sub>j</sub> = 1 + [j/(n − j + 1)]·W<sub>j−1</sub>, and j/(n − j + 1) = x/(1 − x + 1/n). The fixed point w = 1/(1 − q) with q = x/(1 − x) is (1 − x)/(1 − 2x), and the extra 1/n in the denominator lowers the multiplier, which is where the term −w/(1 − x) comes from.

**2. The half-step terms and the constant.** Recomputed independently:

- F″(μ) = −1/(μ(1 − μ)) + 1/(4y(1 − y)) = −2(1 + √2) + 2 = −2√2, using μ(1 − μ) = r/2 and y(1 − y) = 1/8.
- G′(μ) = −(1 + √2) + (2 + 2√2) − √2 = 1.
- b(μ) − b(μ/2) = 1/2 − 13√2/6, and adding −1 + √2 gives B(μ) = −1/2 − 7√2/6.
- The maximum of −√2·t² + t is at t = √2/4 with value √2/8, so the constant is −1/2 − 7√2/6 + √2/8 = −1/2 − 25√2/24.

The independent calculation you asked for exists: the general formula of [[What the third and fourth derivatives remember]], which conditions on geometric shifts and uses Fourier inversion, gives the same prediction for this pair. I evaluated it with separate code at n = 10,000 and obtained −2.088607, identical to this page's value.

**3. The bounded window and the near-tie.** The argument is sound: the bound on the displacement uses only F″(μ) < 0 and a Lipschitz bound on G, and the final step compares values, not positions. At n = 1,105 I confirm the maximizer 323 against the nearest odd number 325.

On how often the two differ: a heuristic, not a proof. The two odd neighbours of the centre differ in the predicted value by 4√2(1 − d)/n, where d is the distance to the nearer one, while the neglected terms are of order 1/n². So the wrong neighbour can win only when 1 − d is of order 1/n. Since the distances are equidistributed, that happens for a proportion of about c/n of the integers near n: density zero, yet infinitely often, because the sum of 1/n diverges.

**4.** Answered by your own next page.

### Recomputed

| n | Maximizer | Nearest odd | Observed | Predicted | n × difference |
|---:|---:|---:|---:|---:|---:|
| 1,105 | 323 | 325 | −3.322688 | −3.385769 | 69.70 |
| 10,000 | 2,929 | 2,929 | −2.084280 | −2.088607 | 43.27 |
| 40,000 | 11,717 | 11,717 | −3.163611 | −3.164137 | 21.03 |

The last column stays bounded over a factor of 36 in n, as the theorem requires. The interval of limits and the mean −1/2 − 11√2/8 follow as stated.

### One remark

This settles proposal 3 of [[Directions for Part III]] for the pair T, Q, and corrects my framing of it. I had suggested the 1/n term would be read from the third derivative. For this pair it is not: it comes from the curvature, the slope of the constant term, the first Stirling correction and the change from one layer to a cumulative sum, as §6 says. The third and fourth derivatives enter only in the general formula.
