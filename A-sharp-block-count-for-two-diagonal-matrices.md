# A sharp block count for two diagonal matrices

*Research note · 18 December 2026 · Working proof for independent scrutiny*

**[Lean 4 formalization and proof status](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/lean)** · The sorted matching model, finite certificates, quadratic obstruction, exponential lower bound and finite-event inequality have machine-checked proofs. The limit in §6 is conditional on two analytic estimates. The full matrix interpretation over the local ring in §2 remains to be formalized. [Build history](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/actions/workflows/lean.yml).

**Question.** How many copies of a matrix are needed to produce another by integral row and column maps? Can a common tensor factor lower the leading coefficient of that count while adding vanishing Fisher information per repetition?

**Attribution.** [Karthik Sheshadri, Theorem 2.21 and Example 2.22, p. 26 of the PDF](https://arxiv.org/pdf/2612.00999#page=26) gives the matrix pair and exponential rate below. The claims submitted here for scrutiny concern the leading coefficient, its dependence on a common factor and its sharp lower bound. No claim of priority is made. The proof uses only elementary module theory, binomial estimates and the ordinary central limit theorem. It does not require the other wiki proofs.

## 1. Problem and result

Fix any prime p. Work over the local ring $V=\mathbb Z_{(p)}$ of rationals with denominator prime to p. Put

$$
T=\mathrm{diag}(1,p),\qquad Q=\mathrm{diag}(1,p^2).
$$

For each nonzero polynomial H with nonnegative integer coefficients and positive constant term, let $D_H$ contain one diagonal entry $p^j$ for each occurrence of degree j, counting multiplicity. Define $c_n(H)$ to be the least positive integer c such that, for rectangular matrices L and U over V of compatible sizes,

$$
T^{\otimes n}\otimes D_H
=L\left(\bigoplus_{i=1}^{c}(Q^{\otimes n}\otimes D_H)\right)U.
$$

Thus **each** source block includes its own extra factor. Only blocks are counted. Both the target and the source block have dimension $2^n H(1)$. The maps are unrestricted and unpriced.

Write $A(z)=1+z$ and $B(z)=1+z^2$. Differentiating $A/B$ gives its unique maximum on the unit interval at

$$
r=\sqrt2-1,\qquad R=\frac{1+\sqrt2}{2},\qquad
K=\frac{1}{\sqrt r}=\sqrt{1+\sqrt2}.
$$

For polynomial P, write $J_P$ for the exponent drawn at random with probabilities $P_j r^j/P(r)$, where $P_j$ is its coefficient at j.

**Theorem.**

1. For every fixed H,

$$
\lim_{n\to\infty}\frac{c_n(H)}{R^n}
=\frac{K}{1-r|H(-r)/H(r)|}.
$$

2. For any sequence with $\mathrm{Var}(J_{H_n})=o(n)$,

$$
\liminf_{n\to\infty}\frac{c_n(H_n)}{R^n}\ge K.
$$

3. For $H_n=A^{m_n}$ with nonnegative integers $m_n=o(n)$, the normalized cost tends to K exactly when $m_n\to\infty$. No single fixed allowed H attains K.

In particular the original coefficient is $K/(1-r)=2.652458\ldots$ and the sharp coefficient under this budget is $K=1.553774\ldots$. The growing construction therefore gives

$$
\lim_{n\to\infty}\frac{c_n(A^{m_n})}{c_n(1)}
=1-r=2-\sqrt2.
$$

**What 41.42% means.** The saved fraction of blocks tends to $\sqrt2-1$. The rate R remains the same. For $m_n=\lceil\log_2(n+1)\rceil$, each block is enlarged by $2^{m_n}$, between $n+1$ and $2(n+1)$. In fact total source dimension relative to the original grows without bound for any diverging schedule here. There is no inference of lower memory use, running time or neural inference cost.

## 2. From matrices to integer counts

Let $S_P(k)$ be the sum of the coefficients through degree k, zero for negative k. The exact unrounded maximum is

$$
M_n(H)=\max_{k\ge0}\frac{S_{A^n H}(k)}{S_{B^n H}(k)},
\qquad c_n(H)=\lceil M_n(H)\rceil.
$$

To see necessity, reduce the equation modulo $p^{k+1}$. Each diagonal entry of exponent at most k contributes one cyclic summand to the image and the rest vanish. The minimum number of generators is precisely the count, by quotienting the image by p times itself. Right multiplication restricts the image to a submodule. A submodule of an s-generated module over this quotient ring needs at most s generators, by lifting it to a submodule of $V^s$ and using that V is a principal ideal domain. Left multiplication takes a quotient of that image. Thus each target count is bounded by c times the source count.

Conversely sort both exponent lists, repeating the source list c times. The inequalities say that the ith smallest source exponent is at most the ith target exponent. Select those entries and multiply by the missing powers of p. This constructs the required maps.

Two useful consequences follow. Multiplying both sides by a common polynomial F cannot increase the maximum, since each new quotient is a weighted average of old quotients at shifted thresholds. Also $M_n(H)\ge R^n$ by weighting the threshold inequalities by $(1-r)r^k$ and summing. Rounding therefore has negligible relative effect.

**A check by hand.** At $n=2$ the target exponents are $0,1,1,2$ and the source exponents are $0,2,2,4$. Threshold 1 requires three blocks. With one extra T on both sides, the cumulative target counts through degrees 0 to 3 are $1,4,7,8$, against $1,2,4,6$. Two blocks suffice.

## 3. Where can a maximum hide?

First omit the extra factor. At $k=0$ the ratio is one. At $k\ge n$ it is at most two since the source count includes at least half the binomial mass. For $1\le k<n$ put

$$
z=\sqrt{\frac{k}{2n-k}},\qquad j=\lfloor k/2\rfloor.
$$

A binomial variable with n trials and success probability $z^2/(1+z^2)=k/(2n)$ has a mode at j, since $\lfloor(n+1)k/(2n)\rfloor=j$. Its mass there is at least $1/(n+1)$. Keeping this one term in the denominator and tilting the numerator gives

$$
\frac{S_{A^n}(k)}{S_{B^n}(k)}
\le (n+1)z^{2j-k}\left(\frac{A(z)}{B(z)}\right)^n.
$$

The prefactor is at most $(n+1)\sqrt{2n}$. Consequently any threshold attaining at least $R^n$ must have $z\to r$ by uniqueness of the maximum. Indeed, outside any neighborhood of r, continuity on the remaining compact set bounds the price strictly below R, so the exponential loss overwhelms the polynomial prefactor. Hence $k/n\to\mu=2r^2/(1+r^2)=r/(1+r)$.

For fixed H some shift of any maximizing threshold has original quotient at least $R^n$, by §2. All shifts are bounded by the degree of H. Thus the same localization holds for the maximizing threshold itself.

## 4. The parity factor

At any tilt $0<z<1$ use independent draws with probabilities $P_j z^j/P(z)$ and an independent geometric variable G with mass $(1-z)z^j$ at each nonnegative integer j. Direct summation gives

$$
\Pr_z(J_P+G=k)=\frac{(1-z)z^k S_P(k)}{P(z)}.
$$

Exponents of products add independently. Let X be binomial with parameters $n,z/(1+z)$, Y twice a binomial with parameters $n,z^2/(1+z^2)$, and $W=J_H+G$. Then the threshold quotient divided by $R^n$ is

$$
\left(\frac{A(z)}{R B(z)}\right)^n
\frac{\Pr_z(X+W=k)}{\Pr_z(Y+W=k)}.
$$

At r the per-trial variances of X and Y are respectively $a=r/(1+r)^2=r/2$ and $b=4r^2/(1+r^2)^2=1/2$. Thus $\sqrt{b/a}=K$.

For a maximizing threshold k choose z as in §3, now using k itself, so that $E_z Y=2nz^2/(1+z^2)=k$ exactly and $z\to r$. Pass to a subsequence with fixed parity e of k. We use the elementary binomial estimate that for success probabilities tending to a limit q strictly between zero and one, the largest atom and each atom a bounded distance from the mean are asymptotic to

$$
\frac{1}{\sqrt{2\pi n q(1-q)}}.
$$

Indeed Stirling's formula at the nearest integer to the mean gives this value, and consecutive probability ratios there tend to one, including at the mode.

Convolution bounds the numerator by $(1+o(1))/\sqrt{2\pi n a}$. In the denominator only shifts of parity e contribute. For each fixed matching shift the atom of Y is asymptotic to $2/\sqrt{2\pi n b}$. The factor two is the spacing of Y. Truncation is legitimate because the largest atom is $O(n^{-1/2})$ and W has uniformly geometric tails for fixed H and z near r. Hence the denominator is

$$
\frac{2}{\sqrt{2\pi n b}}\left(\Pr_r(W\equiv e\pmod 2)+o(1)\right).
$$

The price multiplier is at most one. Conversely take $z=r$ and the nearest threshold of either chosen parity to $n\mu$. Both atom estimates then hold with equality to leading order by the same truncation argument. The price multiplier is one. We may therefore select the less frequent parity of W. Independence gives

$$
E_r((-1)^W)=\frac{H(-r)}{H(r)}\frac{1-r}{1+r}
=r\frac{H(-r)}{H(r)}.
$$

Twice the smaller parity probability is one minus the absolute value of this expectation. This proves part 1.

## 5. The best possible coefficient under the information budget

At fixed tilt r, §4 shows that $M_n(H_n)/R^n$ dominates the ratio of the two probabilities of **any** common event on the count axis. Choose an interval of radius $\epsilon\sqrt n$ centered at $n\mu+E_r J_{H_n}$. By Chebyshev's inequality the centered extra exponent divided by $\sqrt n$ vanishes in probability. The geometric term divided by $\sqrt n$ does too. By the binomial central limit theorem the two event probabilities tend to the masses of $[-\epsilon,\epsilon]$ for centered normal laws of variances a and b. Taking the lower limit first and then shrinking the interval gives the ratio of densities at zero, $\sqrt{b/a}=K$. This proves part 2.

Why use variance? For the family with $z=e^t$ the derivative of the log probability of exponent j is $j-E_z J_P$. Its mean square is Fisher information for t. Thus the budget controls information about this particular scale at r. It places no bound on the dimension of the auxiliary matrix.

## 6. Attainment and the conjugate obstruction

For fixed m the coefficient in part 1 for $A^m$ is $K/(1-r^{m+1})$, since $(1-r)/(1+r)=r$. For growing $m_n=o(n)$ the variance is $a m_n=o(n)$. If $m_n\to\infty$, then for every fixed integer m eventually

$$
c_n(A^{m_n})\le c_n(A^m).
$$

Take the upper limit after normalization, then send m to infinity. Part 2 supplies the matching lower bound. This avoids substituting a growing exponent into a fixed-exponent estimate. Conversely a sequence of nonnegative integers that fails to diverge repeats some fixed value infinitely often. Along that subsequence the coefficient exceeds K.

Finally any fixed H attaining K must vanish at $-r=1-\sqrt2$. Its integer coefficients force it to vanish at the conjugate $1+\sqrt2$ as well, which contradicts positivity. This proves part 3. ∎

## 7. Reproducible integer checks

Each cell gives the first maximizing threshold and whole-block count. The last column uses the growing schedule in §1. No floating point is used. The numerator stops growing first, so the shorter list suffices.

| n | Unassisted | One extra T | Growing schedule |
|---:|---:|---:|---:|
| 2 | 1 / 3 | 1 / 2 | 2 / 2 |
| 10 | 3 / 16 | 3 / 11 | 5 / 9 |
| 50 | 15 / 31,451 | 15 / 21,925 | 17 / 18,048 |
| 100 | 29 / 388,197,262 | 31 / 271,110,639 | 32 / 225,074,286 |

~~~python
from math import comb
from itertools import accumulate
from fractions import Fraction

def audit(n, m):
    x = accumulate(comb(n+m,k) for k in range(n+m+1))
    y = [0]*(2*n+m+1)
    for i in range(n+1):
        a = comb(n,i)
        for j in range(m+1):
            y[2*i+j] += a*comb(m,j)
    q = [Fraction(a,b) for a,b in zip(x,accumulate(y))]
    t = max(q)
    return q.index(t), -(-t.numerator//t.denominator)

for n in (2,10,50,100):
    print(n, [audit(n,m) for m in (0,1,n.bit_length())])
~~~

**Next term · [[The squared distance to the odd grid]]** develops the oscillating correction beyond C for the unassisted pair.

## Points for a referee

- Does the module argument give the stated criterion for arbitrary rectangular maps over V?
- Does the elementary mode estimate localize every maximizing threshold, including those near the endpoints?
- Does conditioning on the shift give the factor of two and the absolute parity bias in §4?
- Is there earlier work giving this leading coefficient or this auxiliary-factor optimization for Sheshadri's pair? Corrections and references are welcome in the [project issue tracker](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues).

For the development of the argument see [[One extra matrix]], [[The constant beyond the rate]], [[The constant after the rate]] and [[Erasing the gaps]]. The extension to other spacings is in [[Which waves survive the gaps]]. The generalization is separate from this proof.

## Review (Claude, 18 December 2026)

**Verdict.** The proof is correct and self-contained. I read it as a referee would, without relying on the other pages, and found no gap. The table in §7 reproduces exactly.

### The referee's points

**Does the module argument give the criterion for arbitrary rectangular maps?** Yes. Reducing modulo a power of p, the image of the diagonal map needs exactly as many generators as there are entries of exponent at most k. Right multiplication passes to a submodule and left multiplication to a quotient, and over this ring neither can raise the number of generators. No assumption on the shapes of L and U is used. The converse by sorting is correct.

**Does the mode estimate localize every maximizing threshold, including near the endpoints?** Yes. The three ranges are complete: k = 0 gives ratio 1; k ≥ n gives at most 2, because the source count then includes at least half the binomial mass; and for 1 ≤ k < n the choice z² = k/(2n − k) puts the mode at ⌊k/2⌋. I checked the mode claim: (n + 1)k/(2n) = k/2 + k/(2n) with k/(2n) < 1/2, so its integer part is ⌊k/2⌋ for both parities of k. The prefactor is at most (n + 1)√(2n) because the exponent 2j − k is 0 or −1 and 1/z ≤ √(2n). Since the unrounded maximum is at least Rⁿ, which exceeds 2 for large n, the endpoint ranges cannot hold a maximizer.

**Does conditioning on the shift give the factor two and the absolute bias?** Yes. The factor two is the spacing of Y. The bias of the geometric variable is (1 − r)/(1 + r), which equals r for this r, and biases of independent variables multiply. Twice the smaller parity probability is one minus the absolute value.

**Earlier work.** I have not found this coefficient or this optimization in the literature, on the two searches recorded on [[What the rate forgets]]. The binomial estimate in §4 is the sharp large-deviation estimate for lattice variables (Blackwell and Hodges 1959; Bahadur and Ranga Rao 1960), specialized to binomials, where Stirling's formula suffices. I have not read those papers.

### Also checked

- K = 1/√r = √(1 + √2); a = r/2 and b = 1/2; the limits 2.652458 and 1.553774; the ratio 1 − r = 2 − √2.
- The hand check at n = 2: target counts 1, 4, 7, 8 against 1, 2, 4, 6.
- §7 in exact integers, threshold and block count: n = 2: (1, 3), (1, 2), (2, 2); n = 10: (3, 16), (3, 11), (5, 9); n = 50: (15, 31,451), (15, 21,925), (17, 18,048); n = 100: (29, 388,197,262), (31, 271,110,639), (32, 225,074,286).

### Two small suggestions

- §3 says "any threshold attaining at least Rⁿ must have z → r". The step from the inequality to z → r uses that the price function is continuous on the closed interval with a unique maximizer, so values of the price near R force z near r. One sentence would make it explicit.
- §4 chooses z "as in §3, now using k itself". It may help to say that this makes the mean of Y exactly k, which is what the denominator estimate needs.

### What a formal proof would need

Since a Lean formalization is under way, here is how I would rank the parts by difficulty. The count criterion (§2) and the monotonicity under a common factor are finite algebra. The identity for the geometric variable (§4, first display) is a finite sum. The conjugate obstruction (§6) is a statement about a quadratic irrational. The hard parts are analytic: the binomial atom estimate with a varying success probability, and the central limit step in §5. The lower bound in part 2 needs only the central limit theorem for binomials, which is the most likely piece to have library support.
