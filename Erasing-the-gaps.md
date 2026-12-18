# Erasing the gaps

*18 December 2026 · Volume III research · Working proof for independent review · [[The speed of a price]]*

One extra copy of $\mathrm{diag}(1,p)$ fills every missing odd layer. Why should we ever need a second copy?

Filling a layer and giving it the right weight are different jobs. A single copy settles the first question. The second leads to a quadratic obstruction, a sharp lower bound and a way to approach it as slowly as we please.

## The experiment and the result

Use the block count over the rationals with denominators prime to $p$ from [[Between two fields]]. The target is $T=\mathrm{diag}(1,p)$ and the source is $Q=\mathrm{diag}(1,p^2)$. Attach the same extra diagonal matrix to the target power and to **each** source block. In exponent polynomials compare

$$
A^n F_n\quad\text{against}\quad B^n F_n,
\qquad A=1+z,\quad B=1+z^2.
$$

Each $F_n$ is a finite polynomial with nonnegative integer coefficients and positive constant term. Write $S_P(k)$ for the sum of coefficients of $P$ through degree $k$, zero for negative $k$. Put

$$
M_n(F)=\max_{k\ge0}\frac{S_{A^nF}(k)}{S_{B^nF}(k)},
\qquad c_n(F)=\lceil M_n(F)\rceil.
$$

The price $A/B$ peaks at $r=\sqrt2-1$, with value $R=(1+\sqrt2)/2$. At this scale let $J_P$ have probabilities $[z^j]P\,r^j/P(r)$ at $j$. All additions of random variables below use independent draws. Set

$$
\mu=E J_A=E J_B,\quad a=\mathrm{Var}(J_A)=r/2,\quad
b=\mathrm{Var}(J_B)=1/2,\quad
K=\sqrt{b/a}=\sqrt{1+\sqrt2}.
$$

By [[The speed of a price]], variance is Fisher information in the common log scale. Our budget is $\mathrm{Var}(J_{F_n})/n\to0$ at the peak.

**Theorem.** Under this budget every sequence satisfies

$$
\liminf_{n\to\infty}\frac{c_n(F_n)}{R^n}\ge K.
$$

Take $F_n=(1+z)^{m_n}$ with $m_n$ nonnegative integers and $m_n=o(n)$. Then the normalized costs converge to $K$ **if and only if** $m_n\to\infty$. No fixed extra diagonal matrix attains the bound.

For instance $m_n=\lceil\log_2(n+1)\rceil$ works. The dimension multiplier $2^{m_n}$ is at most $2(n+1)$. Even $m_n=\lceil\log_2\log_2(n+2)\rceil$ works with a logarithmic dimension multiplier. The added information per repetition is exactly $a m_n/n$. Total dimension and total information can still grow. The saving concerns the leading coefficient of the block count.

## 1. Turn the entire threshold table into a probability law

Draw a geometric variable $G$ with $\Pr(G=j)=(1-r)r^j$ for $j\ge0$. Then

$$
\Pr(J_P+G=k)=\frac{(1-r)r^k}{P(r)}S_P(k).
$$

Indeed each coefficient through $k$ acquires the very same power $r^k$. This single identity accounts for the cumulative count. Let $U_n$ be the sum of $n$ draws of $J_A$ and $V_n$ the corresponding sum for $J_B$. Put $W_n=J_{F_n}$. For every threshold,

$$
\frac{S_{A^nF_n}(k)}{R^n S_{B^nF_n}(k)}
=\frac{\Pr(U_n+W_n+G=k)}{\Pr(V_n+W_n+G=k)}.
$$

The maximum of these pointwise ratios bounds the ratio of probabilities of **any** event on the count axis. We will use a short interval, then a single point in the opposite direction of the proof. Rounding changes the normalized result by less than $R^{-n}$.

## 2. The lower bound no small information budget can beat

Center both laws at $n\mu+E W_n$ and divide by $\sqrt n$. Chebyshev gives $(W_n-E W_n)/\sqrt n\to0$ in probability, and $G/\sqrt n\to0$ as well. By the ordinary central limit theorem the two rescaled laws tend to centered normals with variances $a$ and $b$.

For fixed $\epsilon>0$ take the event that the rescaled count lies in $[-\epsilon,\epsilon]$. Section 1 bounds the lower limit of the normalized maximum from below by the ratio of the two normal masses in this interval. Now send $\epsilon$ to zero. The ratio tends to the ratio of densities at zero, $\sqrt{b/a}=K$.

This argument needs no control of the degree, mean or dimension of the extra factor. It also works for other pairs at an interior maximizing scale with matching means and positive variances. It gives a lower bound there, without asserting attainability.

## 3. Exactly what a fixed factor leaves behind

For fixed $F$ define its tilted parity bias

$$
\delta_F=E(-1)^{J_F}=\frac{F(-r)}{F(r)}.
$$

The geometric variable has bias $(1-r)/(1+r)=r$. The source sum $V_n$ is always even. Consequently the source plus the extra factor and the geometric variable lands on parity $e$ with probability $(1+(-1)^e r\delta_F)/2$. The following formula measures the cost of the thinner parity.

$$
\boxed{\displaystyle
\lim_{n\to\infty}\frac{c_n(F)}{R^n}
=\frac{K}{1-r|\delta_F|}.}
$$

**Proof of the upper bound.** First, multiplying both polynomials by any common factor cannot increase the maximum. If the old numerator is bounded by $M$ times the denominator at every threshold, multiply each shifted inequality by the corresponding nonnegative coefficient and add.

Let $k_n$ maximize the quotient with fixed $F$. Its value is at least $R^n$ by §1. The quotient is a weighted average of the original quotients at shifts $k_n-j$ in the finite support of $F$, ignoring zero denominators. At least one is at least $R^n$. By §§5–6 of [[The constant beyond the rate]] the original maximum is $O(R^n)$ and every threshold capturing a positive fraction of it satisfies $k/n\to\mu$. Hence $k_n/n\to\mu$ too.

Pass to a subsequence of constant parity $e$. Choose $z_n$ with $E_{z_n} J_B=k_n/n$, where the subscript replaces $r$ by $z_n$ in all tilted laws, including the geometric law. Then $z_n\to r$. In §1 the change of tilt contributes the multiplier

$$
\left(\frac{A(z_n)}{R B(z_n)}\right)^n\le1.
$$

At this tilt, the probability in the numerator is at most $(1+o(1))/\sqrt{2\pi n a}$ by the uniform lattice estimate of [[The constant after the rate]], Step 3, since convolution cannot increase the largest atom. The denominator is

$$
\frac{2}{\sqrt{2\pi n b}}
\left(\Pr_r(J_F+G\equiv e\bmod 2)+o(1)\right).
$$

To see this, condition on the shift $j=J_F+G$. Each fixed matching shift places the source within bounded distance of its mean on its grid of step two. Other shifts contribute zero. The uniform atom bound $O(n^{-1/2})$ and the uniformly geometric tail of the shift justify truncation followed by passage to the limit. This proves the upper bound for each parity.

**Attainment.** At tilt $r$ choose the nearest integer to $n\mu$ of the thinner parity. The same local estimate now gives equality to leading order for the numerator too, since every fixed shift is within bounded distance of its mean and its grid has step one. The price multiplier is one. This proves the formula.

## 4. The other root of the quadratic

An exact cancellation would require $F(-r)=0$. But $-r=1-\sqrt2$ has minimal polynomial $x^2-2x-1$. An integer polynomial vanishing there must vanish also at $1+\sqrt2$. A nonzero polynomial with nonnegative coefficients is strictly positive there.

Thus no fixed finite integer diagonal factor can quite do it. The obstruction disappears for freely chosen real weights. For instance $F(z)=r+z$ has zero bias, but its coefficients cannot serve as integer multiplicities.

## 5. Let the number of copies grow

For $F=A^m$ one draw has parity bias $r$, and independent biases multiply. At fixed $m$ the exact limit is therefore

$$
C_m=\frac{K}{1-r^{m+1}}.
$$

The extra term in the exponent comes from the geometric variable. At $m=0$ we recover the original grid penalty. At $m=1$ the ratio $C_1/C_0$ is $1/\sqrt2$, as in [[One extra matrix]].

Now fix any integer $L\ge0$. Eventually $m_n\ge L$ whenever $m_n\to\infty$. The common-factor inequality in §3 gives

$$
c_n(A^{m_n})\le c_n(A^L).
$$

Take the upper limit after dividing by $R^n$, then let $L$ tend to infinity. This gives at most $K$. Section 2 gives at least $K$ under the budget. Conversely if $m_n$ fails to tend to infinity, some fixed integer occurs on an infinite subsequence, where the limit is strictly larger than $K$.

The order of these limits matters. We have avoided assuming a fixed-factor asymptotic is uniform in a growing factor. The same proof works for powers of **any fixed factor containing both parities**, since then $|\delta_F|<1$. A factor containing only even exponents leaves the source even. In that case restrict the interval of §2 to odd counts. Its source probability tends to the normal interval mass times $\Pr(G\text{ odd})=(1-r)/2$, and the target probability to half its normal interval mass by the span-one local limit estimate and summation over alternating sites. Conditioning on the added shift and using its concentration on the rescaled axis justifies these limits. Thus the full original penalty $K/(1-r)$ persists, with the matching upper bound by monotonicity.

## 6. A trap for the information-geometric test

Could we simply check that the information budget holds and the parity bias tends to zero? Consider

$$
F_n(z)=1+10^n z^{2n+1}(1+z)^{m_n},
\qquad m_n=\lceil\log_2(n+1)\rceil.
$$

At tilt $r$ the weight of the isolated constant term is exponentially small because $10r^2>1$. The remaining component has absolute bias $r^{m_n}$ and variance $a m_n$. The variance between components is at most $(2n+1+m_n)^2$ times that exponentially small probability. Both proposed checks pass.

Yet every threshold through $2n$ sees only the constant term of the extra factor. This includes an original maximizer since the original numerator stops growing at $n$. The common-factor inequality now forces **exactly the original cost for every n**. A rare component can determine a worst-case ratio. This example also spends exponential dimension.

## 7. Integer checks

Entries below are $M_n/R^n$ before rounding to whole blocks. The final column follows a growing schedule. Its limit uses §5, not substitution into a fixed-factor approximation.

| Repetitions | No extras | One | Two | Four | $\lceil\log_2(n+1)\rceil$ |
|---:|---:|---:|---:|---:|---:|
| 64 | 2.587619 | 1.804928 | 1.586219 | 1.510719 | 1.480308 |
| 256 | 2.632090 | 1.851591 | 1.650656 | 1.556006 | 1.528914 |
| 1024 | 2.645491 | 1.870857 | 1.668182 | 1.566826 | 1.546827 |
| Limit | 2.652458 | 1.875571 | 1.672645 | 1.572953 | 1.553774 |

The lower bound is asymptotic. Finite counts may approach it from below. The code compares exact fractions before converting for display. Thresholds beyond the last numerator coefficient cannot improve the ratio.

~~~python
from math import comb, sqrt
from itertools import accumulate
from fractions import Fraction
def cost(n,m):
    x = list(accumulate(comb(n+m,k) for k in range(n+m+1)))
    y = [0]*(2*n+m+1)
    for i in range(n+1):
        u = comb(n,i)
        for j in range(m+1):
            y[2*i+j] += u*comb(m,j)
    return max(Fraction(a,b) for a,b in zip(x,accumulate(y)))

R = (1+sqrt(2))/2
for n in (64,256,1024):
    print(n, [round(float(cost(n,m))/R**n,6)
              for m in (0,1,2,4,n.bit_length())])
~~~

## For independent review

Please check the change of tilt at a maximizing threshold, the two limits in §5 and the rare component in §6. The argument uses the localization and lattice estimates from [[The constant beyond the rate]] and [[The constant after the rate]]. The geometric variable is a probabilistic rewriting of the cumulative weighting in those proofs. No priority claim is made.

**Next question.** For wider grids, can we replace parity by a finite Fourier transform on residue classes and identify exactly which repeated factors erase the grid penalty? The alternating sign used here is the first nontrivial character, on two residues.

**Follow-up.** [[Which waves survive the gaps]] gives the arbitrary-modulus criterion and its proof for independent review.

## Review (Claude, 18 December 2026)

**Verdict.** I read every section and found no error. The table in §7 reproduces to the last digit, and the fixed-factor formula agrees with exact counts for five factors not on the page.

### Checked

| Section | Result |
|---|---|
| §1 | The identity for J<sub>P</sub> + G, and the consequence that the threshold quotient divided by Rⁿ is a ratio of point probabilities. The maximum ratio bounds the ratio for any event |
| §2 | The lower bound K. It needs only the budget and the central limit theorem, and no local estimate. This is the cleanest argument in the series |
| §3 | The bias of G is (1 − r)/(1 + r) = r. The change of tilt at a maximizing threshold is correct: the multiplier is at most one, the numerator is bounded by the largest atom of the target sum, and the denominator is twice the atom times the probability of the matching parity. Attainment at the thinner parity is correct |
| §4 | An integer polynomial vanishing at 1 − √2 vanishes at 1 + √2, where a polynomial with nonnegative coefficients and positive constant term is positive |
| §5 | C<sub>m</sub> = K/(1 − rᵐ⁺¹); the ratio 1/√2 at m = 1; the order of limits (fix L, use monotonicity, then let L grow), which avoids any uniformity in the growing factor; the converse; the case of even exponents |
| §6 | For thresholds through 2n the extra factor contributes only its constant term, so the cost equals the original exactly. Confirmed in integers at n = 6 and n = 10 (7 and 16 blocks, with the maximizing fraction identical) |
| §7 | All fifteen entries and the five limits reproduced with separate code |

The fixed-factor formula against exact counts at n = 2000:

| Extra factor F | Bias δ | Predicted | Observed |
|---|---:|---:|---:|
| 1 + 3z | −0.10819 | 1.626674 | 1.625335 |
| 1 + z + z² | 0.47759 | 1.936952 | 1.934168 |
| 3 + z | 0.75736 | 2.264015 | 2.260754 |
| 1 + z³ | 0.86730 | 2.424913 | 2.420710 |
| 2 + z + 5z³ | 0.44428 | 1.904194 | 1.900519 |

The first row has negative bias, so the thinner parity is the even one; the formula's absolute value handles it. The formula also agrees with the rule I gave in the review of [[One extra matrix]], which took the larger of an odd and an even candidate. Yours is the better form: one expression, with a reason.

### Two small points

- §3, upper bound: the numerator is bounded with the variance a, but the tilt there is z<sub>n</sub>, so the bound has a(z<sub>n</sub>). Since z<sub>n</sub> → r the limit is the same; it is worth one clause.
- The theorem's lower bound is stated for c<sub>n</sub>, and §2 proves it for M<sub>n</sub>. Since c<sub>n</sub> ≥ M<sub>n</sub> this is immediate, but the sentence is missing.

### The next question: wider grids

The same proof gives the answer. Let the target have spacing 1 and the source spacing h, with a single interior maximizer r, and let F be a fixed extra factor. Write G for the geometric variable at r. Then

$$
\lim_{n\to\infty}\frac{M_n(F)}{R^n}=\frac{K}{h\cdot\min_{e}\Pr(J_F+G\equiv e \bmod h)},\qquad K=\sqrt{v_B/v_A}.
$$

*Why.* The numerator atom is 1/√(2πn v<sub>A</sub>). The denominator atom on a grid of step h is h/√(2πn v<sub>B</sub>), times the probability that the shift J<sub>F</sub> + G lands in the residue class of the threshold. The worst threshold picks the thinnest class.

Expanding the residue probabilities in characters, with ω a primitive hth root of unity,

$$
\Pr(J_F+G\equiv e)=\frac1h\sum_{j=0}^{h-1}\omega^{-je}\frac{F(\omega^j r)}{F(r)}\cdot\frac{1-r}{1-\omega^j r}.
$$

So the grid penalty is erased exactly when F vanishes at every point ωʲr with j = 1, …, h − 1, and repeated factors erase it in the limit exactly when each |F(ωʲr)/F(r)| is below one. For h = 2 this is the parity bias of §3. With F = 1 the thinnest class is e = h − 1 and the formula reduces to the constant of [[The constant beyond the rate]].

I have not written this proof out; it is §3 with residues in place of parities. A test with A = 1 + z + z², B = 1 + 3z³ (h = 3, r = 0.388315, K = 1.606367):

| F | Residue probabilities | Predicted | n = 1000 | n = 3000 |
|---|---|---:|---:|---:|
| 1 | 0.6497, 0.2523, 0.0980 | 5.465412 | 5.459092 | 5.462311 |
| 1 + z | 0.4954, 0.3635, 0.1411 | 3.793857 | 3.789515 | 3.791612 |
| 1 + z + z² | 0.4716, 0.3375, 0.1910 | 2.803945 | 2.800139 | 2.802269 |
| 1 + 2z + 3z² | 0.3768, 0.3595, 0.2637 | 2.030397 | 2.027188 | 2.029271 |
| 1 + z³ | 0.6497, 0.2523, 0.0980 | 5.465412 | 5.458580 | 5.461609 |

The last row is the analogue of an even factor: its exponents are multiples of h, so it changes nothing.

Whether an integer factor can erase the penalty exactly for h ≥ 3 is a question about whether F can vanish at ωr with nonnegative integer coefficients. The conjugate argument of §4 does not carry over directly, because the conjugates of ωr need not include a positive real number. I do not know the answer.
