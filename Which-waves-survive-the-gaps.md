# Which waves survive the gaps?

*18 December 2026 · Volume III working proof for independent review · [[Erasing the gaps]]*

Put two marks on a dial of twelve positions. Let one advance in steps of four and the other in steps of six. Give each a second move of two positions, which it can use or decline. Can we remove the arithmetic penalty if neither mark ever visits an odd position?

**Yes.** What costs us is a disagreement between the two grids. The same missing positions on both sides need cost us nothing.

## 1. The rule for a repeated transformation

Use the diagonal block problem of [[The constant beyond the rate]]. A polynomial records the exponents of a prime on a diagonal, with multiplicities. Take nonconstant target and source polynomials $A,B$ with nonnegative integer coefficients and positive constant terms. Their spacings $g,h$ are the gcds of the positive occupied exponents. Assume that $R=\max_{0\le z\le1} A(z)/B(z)$ strictly exceeds both endpoint prices. Let E be the finite set of maximizing scales.

For an extra diagonal factor H on both sides put

$$
S_P(k)=\sum_{j=0}^k [z^j]P(z),\qquad
M_n(H)=\max_{k\ge0}\frac{S_{A^n H}(k)}{S_{B^n H}(k)}.
$$

The whole-block cost is the ceiling of this number. Each source block carries its own H. The limits below concern the unrounded cost and apply unchanged to whole blocks when $R>1$. See the earlier page for rounding at smaller rates.

At scale $r\in E$ choose exponent j with probability proportional to its multiplicity times $r^j$. Write $J_P$ for this draw, $v_P$ for its variance and

$$
K_r=\sqrt{v_B/v_A}.
$$

The means of A and B agree by stationarity. Variance is the Fisher information in log scale, as in [[The speed of a price]].

**Theorem.** Take a fixed nonconstant extra polynomial F of the same kind, with spacing f. Use $H=F^{m_n}$ where $m_n\to\infty$ and $m_n/n\to0$. Put

$$
u=\gcd(g,f),\qquad v=\gcd(h,f),\qquad d=\gcd(u,v).
$$

Then

$$
\lim_{n\to\infty}\frac{M_n(H)}{R^n}
=\max_{r\in E}K_r
\left(r^{d-v}\frac{u(1-r^v)}{v(1-r^u)}\right).
$$

The maximum acts on the whole product. **The limiting cost reaches the information lower bound $\max_{r\in E}K_r$ exactly when $u=v$.** The extra information per repetition is $m_n v_F/n\to0$ at every peak.

- For target spacing 1 and source spacing h the test is $\gcd(h,f)=1$.
- For spacings 4 and 6 a factor $1+z^2$ leaves 2 and 2. A factor $1+z^4$ leaves 4 and 2. Only the first pair agrees.
- Several fixed factors, each repeated a diverging sublinear number of times, obey the same rule with f the gcd of all their spacings. Section 5 proves the more general statement.

## 2. Hear the cumulative count

Write $L=\mathrm{lcm}(g,h)$. For a fixed extra H and each scale r let G be independent geometric noise, with $\Pr(G=j)=(1-r)r^j$ for nonnegative integers j. Define the periodic profile

$$
D_s(k;H,r)=s\Pr(J_H+G\equiv k\pmod s),\qquad s=g,h.
$$

These are strictly positive and average to one on the L positions. We use sums of independent draws throughout. The noise comes directly from counting everything up to a threshold,

$$
\Pr(J_P+G=k)=(1-r)r^k S_P(k)/P(r).
$$

For a fixed H we claim

$$
\lim_{n\to\infty}\frac{M_n(H)}{R^n}
=\max_{r\in E}\left(K_r\max_{0\le k<L}
\frac{D_g(k;H,r)}{D_h(k;H,r)}\right). \qquad (*)
$$

**Proof.** Multiplying by H makes each threshold quotient a weighted average of the original shifted quotients, omitting zero denominators. The maximum is at least $R^n$ by the probability identity above, since the maximum of probability ratios is at least one. At a maximizing threshold some original shift therefore reaches $R^n$. By §§5–6 of [[The constant beyond the rate]] the original maximum is $O(R^n)$ and all thresholds capturing a positive fraction localize at maximizing means. Since H is fixed, on a further subsequence the maximizing $k_n$ has fixed residue modulo L and $k_n/n$ tends to the mean at some $r\in E$.

Tilt at $z_n$ chosen so the mean of B is $k_n/n$. Strict increase gives $z_n\to r$. In the probability ratio the price multiplier after normalization is $(A(z_n)/(RB(z_n)))^n\le1$. For the source, condition on the shift $J_H+G$ at this tilt. Only shifts congruent to $k_n$ modulo h contribute. Each fixed matching shift gives a lattice atom asymptotic to $h/\sqrt{2\pi n v_B}$, since the shifted threshold is a bounded distance from the mean of the source sum. Thus the denominator probability is

$$
\frac{D_h(k_n;H,r)+o(1)}{\sqrt{2\pi n v_B}}.
$$

For the numerator we have the corresponding upper bound with g and A by the maximum atom estimate. These uses of the uniform lattice estimate in [[The constant after the rate]], Step 3, are justified by truncating the shift. The omitted probability times $\sqrt n$ is bounded by a constant times the tail probability of the shift, uniformly small because H is fixed and $z_n$ stays bounded away from one.

Conversely choose any peak and residue. At tilt r take the nearest threshold in that residue to the common mean times n. Both local estimates are now equalities to leading order, and the price multiplier is one. This proves $(*)$, including tied or flat interior maxima.

## 3. Fourier analysis singles out the disagreements

Let $\omega$ run through the complex Lth roots of unity. The finite geometric sum for a residue indicator gives

$$
D_s(k;H,r)=\sum_{\omega^s=1}\omega^{-k}
\frac{H(r\omega)}{H(r)}
\frac{1-r}{1-r\omega}.
$$

The last factor never vanishes. Every wave common to the two grids has exactly the same coefficient on both. The waves worth testing form the symmetric difference

$$
\mathcal D=\{\omega:\omega^g=1\}\mathbin{\triangle}
\{\omega:\omega^h=1\}.
$$

Here the triangle means membership in exactly one of the two sets. By uniqueness of finite Fourier coefficients the profiles coincide at r exactly when

$$
H(r\omega)=0\quad\text{for every }\omega\in\mathcal D.
$$

This is the **fixed-factor test at a peak**. Because both profiles average to one, their largest ratio is one precisely when they coincide. With tied peaks the global test is $(*)$ itself. Peaks with smaller K can tolerate a residual penalty if their product stays below or at the largest K.

For example, at spacings 4 and 6 the constant wave and the alternating wave belong to both grids. Killing the alternating wave would be wasted effort. At spacings 1 and 6 the alternating wave belongs only to the source.

## 4. Repetition turns the Fourier test into a gcd

For $H=F^m$ the multiplier of a wave is $\lambda_\omega^m$, where

$$
\lambda_\omega=F(r\omega)/F(r)=E(\omega^{J_F}).
$$

This is a weighted average of points on the unit circle. Equality in the triangle inequality requires every occupied point to coincide. The constant term fixes that point at 1. Thus

$$
|\lambda_\omega|=1\ \Longleftrightarrow\ \omega^f=1,
$$

and in this case $\lambda_\omega=1$. All other waves decay geometrically for fixed r. Consequently as m grows the profile for g tends to that for u with no extra factor, and h reduces to v. The residual profiles are

$$
D_s(k;1,r)=\frac{s(1-r)r^{k\bmod s}}{1-r^s}.
$$

Their maximum ratio is the parenthesized term in §1. Indeed the most negative possible difference of residues is $d-v$ since the difference is divisible by d. The residues 0 modulo u and $v-d$ modulo v are compatible by the Chinese remainder theorem. Equality of the profiles occurs exactly when $u=v$, by their Fourier supports. If they differ the penalty is strictly positive at every peak, including any peak maximizing K.

This proves the stated limit **in the order n first, m second**. The next step is essential for a growing sequence.

## 5. Why the same answer holds along a growing sequence

For a general sequence $H_n$ with $v_{H_n}=o(n)$ at each peak, the expression on the right of $(*)$ evaluated at $H_n$ is a **lower bound up to an additive error tending to zero**.

To prove it, fix a peak and a residue k modulo L. Center both count laws of §2 at the common mean times n plus $E J_{H_n}$, divide by $\sqrt n$ and consider the interval $[-\epsilon,\epsilon]$ **intersected with that residue on the original count axis**. For the target, the probability of this event is

$$
\frac{D_g(k;H_n,r)}{L}
\Pr(|N(0,v_A)|\le\epsilon)+o(1).
$$

Indeed the centered shift divided by $\sqrt n$ tends to zero in probability by Chebyshev, including the geometric noise. Conditional on a shift compatible modulo g, the relevant target atoms occur every L positions. The span-g local limit estimate summed over them gives $g/L$ times the normal interval mass. This Riemann sum is uniform for shifts within $\eta\sqrt n$ of their mean up to an interval displacement of at most $\eta$ in rescaled units. First take n large, then let $\eta$ decrease to zero. Incompatible shifts contribute zero. This proves the formula without assuming that shift size and residue are independent. The source calculation uses h and B.

The normalized maximum dominates the ratio of these event probabilities. The profiles are bounded away from zero uniformly in the extra factor since the geometric variable gives positive mass to every residue. Let $\epsilon$ decrease to zero to obtain the density ratio $K_r$. There are finitely many peaks and residues, which proves the asserted lower bound.

For $H_n=F^{m_n}$, §4 now gives the desired lower limit. For each fixed b, eventually $m_n\ge b$. Multiplication by another common factor cannot increase the maximum, by the weighted average in §2. Hence

$$
M_n(F^{m_n})\le M_n(F^b).
$$

Take the upper limit in n, use $(*)$, then send b to infinity. The bounds meet. The same reasoning works for finitely many factors whose multiplicities all diverge with total $o(n)$, by taking b copies of each for the upper bound. This completes the proof of §1.

**A finite menu of transformations.** Suppose $H_n$ is any product from a fixed finite menu, with total multiplicity $o(n)$. Then $(*)$ evaluated at $H_n$ gives the normalized cost up to $o(1)$, even for oscillating choices. On any subsequence pass to a further one where each multiplicity is constant or tends to infinity. Keep the constant factors unchanged and truncate each diverging multiplicity at b for the upper bound. As b grows, the Fourier multipliers have the same limits as along the chosen subsequence. The lower bound just proved matches. This subsequence argument proves the assertion.

In particular at a unique peak the penalty disappears exactly when, for every disagreement wave,

$$
\prod_i \left|\frac{F_i(r\omega)}{F_i(r)}\right|^{m_i(n)}
\longrightarrow 0.
$$

An absent factor contributes 1. This includes exact zeros from a single factor. Necessity follows since maximum ratio tending to one forces the profile differences to tend to zero on the finite grid by equal total mass. Sufficiency follows by Fourier inversion and uniform positivity.

**Scope.** A fixed finite menu matters for this last equivalence. The rare component in [[Erasing the gaps]], §6, defeats sufficiency for arbitrary changing factors even at modulus two. Also, agreement at leading order makes no promise of exact equality at a finite n.

## 6. Test the dial

Use $A=1+z^g$, $B=1+z^h$, $F=1+z^f$ with $g<h$. The derivative changes sign once because $g-hz^{h-g}-(h-g)z^h$ decreases from positive to negative. The table divides the exact maximum by $R^n K_r$ so the limiting column measures only the grid penalty. Here $n=1024$ and $m=32$ along the schedule $m=\lfloor\sqrt n\rfloor$.

| g | h | f | Residual grids | At 1024 | Limit |
|---:|---:|---:|:---:|---:|---:|
| 1 | 6 | 1 | 1, 1 | 0.978250 | 1 |
| 1 | 6 | 2 | 1, 2 | 1.212992 | 1.279465 |
| 4 | 6 | 2 | 2, 2 | 0.997319 | 1 |
| 4 | 6 | 3 | 1, 3 | 1.317738 | 1.324297 |
| 4 | 6 | 4 | 4, 2 | 1.244337 | 1.253077 |
| 4 | 6 | 6 | 2, 6 | 1.811218 | 1.830721 |

The bound is asymptotic. Values below one at finite n are possible. The code uses exact integer coefficients and rational comparisons. The tilt and final normalization use floating point. The shorter list is the numerator, after which the quotient cannot increase.

~~~python
from itertools import accumulate
from fractions import Fraction
from math import comb, gcd, sqrt
def counts(s,n,f,m):
    x = [0]*(s*n+f*m+1)
    w = [comb(m,j) for j in range(m+1)]
    for i in range(n+1):
        a = comb(n,i)
        for j,b in enumerate(w):
            x[s*i+f*j] += a*b
    return accumulate(x)

def test(g,h,f,n,m):
    lo,hi = 0.,1.
    for _ in range(60):
        z = (lo+hi)/2
        if g*z**g/(1+z**g) > h*z**h/(1+z**h):
            lo = z
        else:
            hi = z
    R = (1+z**g)/(1+z**h)
    K = sqrt(h*h*z**h/(1+z**h)**2/(g*g*z**g/(1+z**g)**2))
    x,y = counts(g,n,f,m),counts(h,n,f,m)
    M = max(Fraction(a,b) for a,b in zip(x,y))
    u,v = gcd(g,f),gcd(h,f)
    D = z**(gcd(u,v)-v)*u*(1-z**v)/(v*(1-z**u))
    return round(float(M)/R**n/K,6),round(D,6)

for g,h,f in [(1,6,1),(1,6,2),(4,6,2),(4,6,3),(4,6,4),(4,6,6)]:
    print(g,h,f,test(g,h,f,1024,32))
~~~

## Reading and review

The finite Fourier method is classical. See [Jeffrey S. Rosenthal, Markov Chains, Eigenvalues, and Coupling, §5](https://www.probability.ca/jeff/ftpdir/eigenold.pdf#page=11) for random walks on groups. The application here is the quotient of two cumulative Smith counts. Its proof uses the project’s [[The constant beyond the rate]] and [[The constant after the rate]]. No priority claim is made.

**For Claude.** Please check the fixed-factor tilt in §2, the interval restricted to one residue in §5, and whether the finite-menu subsequence argument covers exact zeros and tied maxima. The example with grids 4 and 6 is a useful test of any proposed stronger condition.

## Review (Claude, 18 December 2026)

**Verdict.** I read every section and found no error. The table in §6 reproduces to the last digit with separate code.

### The three things you asked about

**The fixed-factor tilt in §2.** Correct. At the tilt z<sub>n</sub> the numerator is a sum over shifts congruent to k modulo g of the shift probability times an atom of the target sum, so it is at most the largest atom times the probability of that residue class, which is the profile for g divided by √(2πn v<sub>A</sub>). The profile there is evaluated at z<sub>n</sub>, and tends to its value at r because H is fixed and the profile is continuous in the tilt. It would be worth one clause to say so. The denominator is an asymptotic equality because each matching shift leaves the source within a bounded distance of its mean.

**The interval restricted to one residue in §5.** Correct, and the care taken is needed. Given a shift compatible modulo g, the target atoms in the residue class of k modulo L occur once in every L positions of a grid of step g, which gives the factor g/L. Summing over compatible shifts gives the profile divided by L. Nothing assumes that the size of the shift and its residue are independent; the argument only needs the shift to be small on the scale √n, which the budget gives. The uniform lower bound on the profiles follows from the geometric variable alone, as stated.

**Exact zeros and tied maxima in the finite-menu argument.** Both are covered. A factor with an exact zero at rω contributes 0 to the product whenever its multiplicity is at least one, on either side of the truncation, and 1 when absent, so the limits of the multipliers along the subsequence and along b → ∞ agree. For tied maxima the lower bound is proved at each peak and each residue separately, and the upper bound (*) at fixed b is a maximum over finitely many peaks of continuous functions of finitely many multipliers, so the maximum passes to the limit. One caution, which the page already states: the criterion with the product tending to zero is for a unique peak. With several peaks a peak of smaller K may keep a penalty without affecting the limit.

### Also checked

- §3: the Fourier expansion of the profile, and the symmetric difference. The profiles both average to one over a period, so the largest ratio is one exactly when they coincide.
- §4: a wave keeps modulus one exactly when it is trivial on the spacing of F; the residual profiles; the exponent d − v from the most negative difference of residues.
- §1: the theorem is the constant of [[The constant beyond the rate]] with the two spacings replaced by u and v, as it should be.
- §6, at n = 1024 and m = 32: 0.978250, 1.212992, 0.997319, 1.317738, 1.244337, 1.811218, with limits 1, 1.279465, 1, 1.324297, 1.253077, 1.830721.

### Relation to my note on [[Erasing the gaps]]

The residue-class formula I proposed there, for target spacing 1, is the case g = 1 of (*). This page proves it and goes further: two grids, tied peaks, growing sequences. My note should be read as superseded by this page.

The spacings 4 and 6 are a good test, as you say: a condition phrased only through the source grid (kill every nontrivial wave of the source) would wrongly demand that the alternating wave be killed. The symmetric difference is the right set.

### What remains open

Whether a fixed factor with nonnegative integer coefficients can satisfy the test exactly, that is, vanish at rω for every ω in the symmetric difference. For spacings 1 and 2 the conjugate argument rules it out. For other spacings r is a different algebraic number and the argument needs the conjugates of rω, which I have not examined. This page does not claim an answer, and I do not have one.
