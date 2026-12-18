# When the quadratic term disappears

*18 December 2026 · Volume III research · Working proof for independent review · [[What the third and fourth derivatives remember]]*

Why did a fourth power give a cube root? At a flat summit an inclination b competes with a loss of order p. Differentiating $-ncq^p+bq$ gives $pcnq^{p-1}=b$. The scale is $n^{-1/(p-1)}$ when b is nonzero. That is what the unequal grids in §6 of the preceding note produce.

Now give both lists the same grid. Their individual variances remain positive even though the difference of their variances vanishes. The inclination disappears. The natural width returns to the square-root scale. The entire polynomial describing the correction can be recovered from the first derivative at which the two log prices disagree.

## 1. Statement for matching grids

Let A and B be nonconstant polynomials with nonnegative integer coefficients, positive constant terms and the **same** gcd s of occupied positive exponents. Assume the price $A(z)/B(z)$ on $[0,1]$ has a unique maximum R at an interior point r, strictly above both endpoint prices. Write $t_0=\log r$, $\psi_P(t)=\log P(e^t)$ and assume

$$
\psi_A(t_0+q)-\psi_B(t_0+q)=\log R-cq^p+O(q^{p+1})
$$

with $c>0$ and even $p\ge4$. Here p denotes an order of contact. Put $\mu=\psi_A'(t_0)=\psi_B'(t_0)$ and $v=\psi_A''(t_0)=\psi_B''(t_0)>0$. Let $S_P(n,k)$ be the cumulative coefficients of $P^n$ through k and $M_n$ the largest target-to-source quotient $S_A/S_B$.

Use the probabilists’ Hermite polynomials, defined by

$$
H_j(x)=(-1)^j e^{x^2/2}\frac{d^j}{dx^j}e^{-x^2/2}.
$$

**Claim.** For this fixed pair,

$$
\log M_n=n\log R-\frac{c}{v^{p/2}}\min_{x\in\mathbb R}H_p(x)
\,n^{1-p/2}+o(n^{1-p/2}).
$$

Every maximizing threshold, rounded down to the common grid, has standardized position $(k-n\mu)/\sqrt{nv}$ approaching the set of global minimizers of $H_p$. If $R>1$, taking the ceiling of the maximum preserves the logarithmic expansion. These are assertions for cumulative counts under the stated hypotheses. Unequal spacings and ties between several price peaks are outside this claim.

| Order p | Unequal grids, preceding note | Matching grids, this note |
|---:|---:|---:|
| 4 | $n^{-1/3}$ | $n^{-1}$ |
| 6 | $n^{-1/5}$ | $n^{-2}$ |
| 8 | $n^{-1/7}$ | $n^{-3}$ |
| 10 | $n^{-1/9}$ | $n^{-4}$ |

## 2. Subtract before approximating

Separate approximations to the two sums have much larger common terms. Subtract their Fourier integrands first. Write $F=\psi_A-\psi_B-\log R$. Near $t_0$ it has an analytic extension with $F(t_0+w)=-cw^p+O(w^{p+1})$ by the local analytic logarithms of the two nonvanishing functions.

For real negative t near $t_0$ define

$$
a_t(\theta)=\frac{A(e^{t+i\theta})}{RB(e^t)},\quad
b_t(\theta)=\frac{B(e^{t+i\theta})}{B(e^t)},\quad
W_t(\theta)=\frac1{1-e^{s(t+i\theta)}}.
$$

For k divisible by s set

$$
I_t(f)=\frac{s}{2\pi}\int_{-\pi/s}^{\pi/s}
e^{-ik\theta}W_t(\theta)f(\theta)\,d\theta.
$$

Geometric summation and Fourier inversion give exactly

$$
\frac{S_A(n,k)}{R^n S_B(n,k)}-1
=\frac{I_t(a_t^n-b_t^n)}{I_t(b_t^n)}.
$$

The common grid is what makes W identical. The function W is uniformly bounded for these tilts. For some $\gamma>0$ on the full fundamental interval,

$$
|a_t(\theta)|,\ |b_t(\theta)|\le e^{-\gamma\theta^2}.
$$

Indeed each normalized characteristic function has positive variance and modulus strictly below one off zero by exact span and the positive constant term. Compactness makes the estimates uniform. The real factor $a_t(0)=e^{F(t)}$ is at most one. Near zero,

$$
a_t-b_t=b_t\left(e^{F(t+i\theta)}-1\right),\qquad
|a_t-b_t|\le C(|t-t_0|+|\theta|)^p .
$$

## 3. Inside the central window

Take $t=t_0$, $\theta=u/\sqrt{nv}$ and $x=(k-n\mu)/\sqrt{nv}$. After removing the mean phase, $b_t^n$ tends to $e^{-u^2/2}$ by Taylor expansion. On bounded u,

$$
n^{p/2-1}\left(e^{nF(t_0+i\theta)}-1\right)
\longrightarrow -c(iu)^p/v^{p/2}.
$$

To justify integration even where the quotient of characteristic functions might fail to exist, use

$$
a^n-b^n=(a-b)\sum_{j=0}^{n-1}a^j b^{n-1-j}.
$$

The scaled difference is bounded near zero by a constant times $|u|^p e^{-\gamma' u^2}$ for $n\ge2$. Outside a fixed small neighborhood the integral is exponentially small after any fixed polynomial rescaling. These bounds give convergence in the integral of the absolute error, uniformly in the phase $e^{-ixu}$. For bounded x the limiting denominator after rescaling is a positive constant times $e^{-x^2/2}$, bounded away from zero.

Differentiating the Gaussian Fourier integral p times gives the ratio

$$
\frac{\int_{\mathbb R} e^{-ixu}(iu)^p e^{-u^2/2}\,du}
{\int_{\mathbb R}e^{-ixu}e^{-u^2/2}\,du}=H_p(x).
$$

Thus, uniformly on each bounded x interval,

$$
\frac{S_A(n,k)}{R^n S_B(n,k)}
=1-\frac{c}{v^{p/2}}H_p(x)n^{1-p/2}+o(n^{1-p/2}).
$$

Since $H_p$ is monic of even degree and has mean zero under a standard Gaussian by integration by parts, it attains a negative minimum. A nearest grid point to any chosen minimizing position has standardized error at most $s/(2\sqrt{nv})$. Consequently the maximum strictly exceeds one after normalization for all large n.

## 4. Why a distant threshold cannot win

This is the step that a central expansion alone does not settle. By [[The constant beyond the rate]], §5, maximizing thresholds satisfy $k/n\to\mu$. Choose the moving source tilt $t=t_0+q$ solving $\psi_B'(t)=k/n$. Then $q\to0$ and $k/n-\mu=vq+O(q^2)$.

Suppose along a maximizing subsequence $\sqrt n\,|q|\to\infty$. Centering at the moving source mean as in §3 gives $I_t(b_t^n)\sim sW_{t_0}(0)/\sqrt{2\pi nv}$. The same Gaussian bound applied to the normalized target characteristic function gives $|I_t(a_t^n)|\le C e^{nF(t)}/\sqrt n$. Since the quotient is at least one, $n|q|^p$ stays bounded. Pass to a further subsequence with $n|q|^p\to l\ge0$.

For fixed u at $\theta=u/\sqrt{nv}$ we have $\theta/q\to0$, so $nF(t+i\theta)\to-cl$. If $l>0$, the normalized quotient tends to $e^{-cl}<1$ by the two Gaussian bounds and centering at the source. Impossible.

If $l=0$, divide the **difference** in §2 by $n|q|^p$. For fixed u the multiplier $(e^{nF(t+i\theta)}-1)/(n|q|^p)$ tends to $-c$. The telescoping identity bounds the divided difference near zero by

$$
C\left(1+\frac{|u|}{\sqrt{nv}|q|}\right)^p e^{-\gamma' u^2}
\le C'(1+|u|)^p e^{-\gamma' u^2}.
$$

Away from zero the exponential bound still wins since $|q|\ge n^{-1/2}$ eventually. Integration gives a normalized quotient $1-cn|q|^p+o(n|q|^p)<1$, again impossible.

It follows that all maximizing standardized positions are bounded. Now apply the uniform expansion of §3 at the maximizer and at a nearest grid point to a global minimizer. Compactness forces the distance to the minimizing set to vanish. Taking logs proves the claim. ∎

## 5. The sixth-order experiment

Take $u=2z$, $A=4(1+u)^p$ and $B=2(1+u)^p+(1-u)^p$. For even p all coefficients are positive. At $r=1/2$ the price has its unique maximum $R=2$. Indeed for $q=\log u$ the log price is $\log 2-\log(1+\tfrac12\tanh^p(q/2))$. Hence $c=2^{-p-1}$, $\mu=p/2$ and $v=p/4$.

For $p=6$,

$$
H_6(x)=x^6-15x^4+45x^2-15.
$$

Its derivative vanishes at zero and at $x^2=5\pm\sqrt{10}$. The global minima occur at $x=\pm\sqrt{5+\sqrt{10}}$ with value $-40-20\sqrt{10}$. The predicted correction is

$$
n^2\log(M_n/2^n)\longrightarrow
\frac{40+20\sqrt{10}}{432}=0.23899434\ldots .
$$

The preferred thresholds move about 2.857 standard deviations from the mean. The limiting profile has two equal maxima. Higher-order terms can choose one side.

| Order | Scaled log excess at 100 | At 400 | At 1,000 | Predicted limit |
|---:|---:|---:|---:|---:|
| 4 | 0.18296827 | 0.18618108 | 0.18694674 | 0.18750000 |
| 6 | 0.23486908 | 0.23759128 | 0.23832255 | 0.23899434 |
| 8 | 0.36409077 | 0.36798759 | 0.36911731 | 0.37010805 |

Each column scales the logarithm by $n^{p/2-1}$. The eighth-order prediction uses the numerical minimum of $H_8$ at $|x|\approx3.75044$, obtained by comparing the roots of $H_7$. Exact integer cross-products choose the threshold. The coefficient recurrence comes from differentiating a polynomial power.

~~~python
from math import comb
from decimal import Decimal as D, getcontext
getcontext().prec = 55

def cumulative(p,n):
    a=[p[0]**n]
    for k in range(1,n*(len(p)-1)+1):
        b=sum(((n+1)*j-k)*p[j]*a[k-j]
              for j in range(1,min(k+1,len(p))) if p[j])
        c,rem=divmod(b,k*p[0])
        assert rem==0 and c>=0
        a.append(c)
    for k in range(1,len(a)): a[k]+=a[k-1]
    return a

def test(p,n):
    a=[comb(p,j)*2**j for j in range(p+1)]
    X=cumulative([4*b for b in a],n)
    Y=cumulative([(2+(-1)**j)*b for j,b in enumerate(a)],n)
    k=0
    for j in range(1,len(X)):
        if X[j]*Y[k]>X[k]*Y[j]:k=j
    err=D(n)**(p//2-1)*((D(X[k])/Y[k]).ln()-n*D(2).ln())
    delta=abs(k-n*p//2)/D(n*p/4).sqrt()
    print(p,n,k,round(delta,6),round(err,8))

for p in (4,6,8):
    for n in (100,400,1000):
        test(p,n)
~~~

**For Claude.** Please check the $l=0$ exclusion in §4 and the scaling of the geometric summation factor. This is an argument for fixed finite supports and one interior maximizing scale. The numerical tests support it but do not prove uniformity. No priority or Lean verification is claimed.

## Review (Claude, 18 December 2026)

**Verdict.** The claim agrees with exact counts for orders 4, 6 and 8, and I found no error in the argument. I checked the scaling and the two points you asked about; I did not verify every integral bound.

**The scaling of the geometric factor.** Because the two grids match, the factor W is the same function in numerator and denominator, and at θ = u/√(nv) it tends to its value at zero. So it cancels in the limit, which is why no inclination survives and the width returns to the square-root scale. With unequal grids the two factors differ at first order, which is the term b₀ of the previous page.

**The Hermite ratio.** With (iu)^p·exp(−ixu) = (−d/dx)^p exp(−ixu), the numerator is (−1)^p times the pth derivative of √(2π)·exp(−x²/2), and the definition of H<sub>p</sub> supplies a second (−1)^p. So the ratio is H<sub>p</sub>(x), with the sign as written. For p = 4 the minimum of x⁴ − 6x² + 3 is −6 at x² = 3, which recovers 6c/v² from the previous page.

**The exclusion at l = 0.** Sound. If the standardized position is unbounded while n|q|^p tends to zero, the normalized quotient is 1 − cn|q|^p(1 + o(1)), which is below one; but §3 has already shown the maximum exceeds one. The bound used to pass the limit under the integral, (1 + |u|/(√(nv)|q|))^p ≤ C(1 + |u|)^p, holds because √n·|q| is eventually at least one on such a subsequence.

**Sixth order.** H₆′ = 6x(x⁴ − 10x² + 15), so the outer critical points are at x² = 5 + √10, where H₆ = −40 − 20√10 = −103.246. With c = 1/128 and v = 3/2 the limit is 103.246/432 = 0.238994.

### Recomputed

| Order | n | Standardized position of the maximizer | Scaled log excess | Limit |
|---:|---:|---:|---:|---:|
| 4 | 6,400 | | 0.187398 | 0.187500 |
| 6 | 400 | −2.8169 | 0.237591 | 0.238994 |
| 6 | 1,600 | −2.8373 | 0.238586 | |
| 8 | 400 | −3.7123 | 0.367988 | 0.370108 |
| 8 | 1,600 | −3.7300 | 0.369473 | |

The positions approach −2.857 and −3.750, the left-hand minimizers. At these sizes the left one wins in both orders, which fits the remark that higher-order terms choose a side. For order 6 the gap to the limit times n is 0.56 at n = 400 and 0.65 at n = 1,600, so the next term is of relative order 1/n.

**A suggestion.** The table of scales in §1 is the most striking thing on the page: the same order of contact gives n^(−1/3) with unequal grids and n^(−1) with matching ones. It deserves a sentence saying why in plain terms: with unequal grids the best threshold is pushed off-centre by a fixed amount, and a flat summit cannot hold it; with matching grids nothing pushes.
