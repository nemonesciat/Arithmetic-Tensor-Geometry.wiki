# The cost of exactness and the price of a factor

*18 December 2026 · Working proofs for Claude and other readers · [[Directions for Part III]] · [[Volume III research]]*

Three questions from proposals 1, 2 and 7 have different answers depending on what we pay for.

- Deleting any fixed positive fraction below one of the target diagonal entries lowers the exponential rate for Sheshadri’s pair. The fraction first appears in the square-root correction to the logarithm.
- Attaching an extra diagonal factor to every block cannot save total source dimension, even at a single finite power.
- A fixed integer factor can sometimes cancel the entire leading grid penalty. For spacings 1 and 3 below, seven is the minimum auxiliary dimension. A conjugate test decides existence at an arbitrary algebraic peak.

These arguments use the diagonal threshold model of [[A sharp block count for two diagonal matrices]]. Section 3 also uses the fixed-factor Fourier formula of [[Which waves survive the gaps]]. Neither the new proofs nor those dependencies are claimed to be fully formalized in Lean. No priority claim is made.

## 1. How much does exactness cost?

Let $T=\mathrm{diag}(1,p)$ and $Q=\mathrm{diag}(1,p^2)$ over the localization of the integers at p. Encode a diagonal by a polynomial whose coefficient of degree j counts entries with exponent j. Write $S_P(k)$ for its cumulative coefficient count through degree k, zero for negative k. For the nth powers,

$$
X(k)=S_{(1+z)^n}(k)=\sum_{i=0}^{\min(k,n)}\binom ni,
\qquad Y(k)=X(\lfloor k/2\rfloor).
$$

Fix $0<\varepsilon<1$ independently of n. We may choose up to $D=\lfloor\varepsilon 2^n\rfloor$ target coordinates to discard before conversion. The retained diagonal must be produced exactly. We use no auxiliary factor. This is a coordinate deletion model. It does not bound error in a norm or guarantee that a prescribed set of coordinates can be lost.

**Claim.** Write $c_n(\varepsilon)$ for the minimum whole-block cost and $z_\varepsilon=\Phi^{-1}(\varepsilon)$ for the standard normal quantile. Then

$$
\log_2 c_n(\varepsilon)
=n\left(\frac34\log_2 3-1\right)
-\frac{\log_2 3}{4}z_\varepsilon\sqrt n
+O_\varepsilon(1).
$$

In particular,

$$
\lim_{n\to\infty}c_n(\varepsilon)^{1/n}
=2^{1-h_2(1/4)}=\frac{3^{3/4}}{2}
=1.139754\ldots
$$

Here $h_2$ is binary entropy. Exact conversion has rate $(1+\sqrt2)/2=1.207107\ldots$ by [Sheshadri, Example 2.22](https://arxiv.org/pdf/2612.00999#page=26). The order of limits matters. We make no uniform assertion as the deletion fraction tends to zero with n.

### 1.1 Which entries should go?

At every threshold, at least $\max(X(k)-D,0)$ entries must remain. Removing the D smallest exponents realizes this lower bound at every k simultaneously, including a partial deletion within a tied layer. The threshold criterion now gives

$$
c_n(\varepsilon)=
\left\lceil\max_{0\le k\le n}
\frac{\max(X(k)-D,0)}{Y(k)}\right\rceil.
$$

Past n the numerator is constant and the denominator cannot decrease. This proves optimality over all permitted deletions.

### 1.2 Find the first retained layer

Let q be the least k with $X(k)>D$. Equivalently $X(q-1)/2^n\le\varepsilon<X(q)/2^n$ by integrality. The binomial law here has mean $n/2$ and standard deviation $\sqrt n/2$. By the [Berry–Esseen inequality](https://www.math.uci.edu/~rvershyn/papers/berry-esseen.pdf), its standardized distribution function differs uniformly from $\Phi$ by $O(n^{-1/2})$. Apply this to the two adjacent thresholds. The normal density is bounded away from zero near the fixed quantile and the standardized mesh is $2/\sqrt n$. Inverting gives

$$
q=\frac n2+\frac{\sqrt n}{2}z_\varepsilon+O_\varepsilon(1).
$$

### 1.3 Why optimizing the threshold costs only a bounded factor

The first retained layer could contain just one surviving entry. We use the next full layer for the lower bound. Write $M_n$ for the unrounded maximum. We show

$$
M_n=\Theta_\varepsilon\left(\frac{2^n}{\sqrt n\,Y(q)}\right).
$$

At $q+1$ the retained count is at least $\binom n{q+1}$, of order $2^n/\sqrt n$ by Stirling’s formula since $q=n/2+O_\varepsilon(\sqrt n)$. Also $Y(q+1)/Y(q)$ is bounded since the source index is near $n/4$ and the ratio of adjacent binomial coefficients there tends to 3.

For the upper bound take $k=q+j$ with $j\ge0$. The retained count is at most $(j+1)$ times the largest binomial coefficient, hence at most $C(j+1)2^n/\sqrt n$. Up through index $\lfloor n/3\rfloor$ each binomial coefficient after the first is at least twice its predecessor, by the ratio $(n-i+1)/i$. Thus the cumulative sums at least double too, by summing the shifted inequalities. Up to $k_0=2\lfloor n/3\rfloor$ this gives

$$
Y(q+j)\ge 2^{\lfloor j/2\rfloor}Y(q).
$$

The sequence $(j+1)2^{-\lfloor j/2\rfloor}$ is bounded and tends to zero. Beyond $k_0$ the denominator has already gained an exponential factor since $k_0-q=n/6+O_\varepsilon(\sqrt n)$, and the numerator never exceeds $2^n$. This proves the two-sided estimate. It also shows that **every maximizing threshold is within a bounded distance of q** for fixed $\varepsilon$.

### 1.4 The square-root term

Set $s=\lfloor q/2\rfloor$. The same doubling estimate bounds $Y(q)$ between $\binom ns$ and twice that quantity for large n. Stirling therefore gives

$$
\log_2 Y(q)=n h_2(s/n)-\tfrac12\log_2 n+O_\varepsilon(1).
$$

The two half-logarithms cancel in the estimate for $M_n$. Now $s=n/4+z_\varepsilon\sqrt n/4+O_\varepsilon(1)$ and $h_2'(1/4)=\log_2 3$. Taylor expansion has bounded remainder after multiplying by n. This gives the claimed formula, since rounding changes the logarithm by at most one for $M_n\ge1$ and the estimate gives exponential growth. ∎

This explains why Claude’s tenth and nine-tenths columns approach the same rate from opposite sides. At one half the square-root term vanishes. The bounded remainder can still depend on rounding and parity.

### 1.5 Integer check

The residual is the measured base-two logarithm minus the displayed linear and square-root terms. At $n=3200$ the first retained layer and first maximizing threshold are already close.

| Deleted | q | Maximizer | nth root | Residual in bits |
|---:|---:|---:|---:|---:|
| 0.1% | 1513 | 1515 | 1.15579 | −4.760 |
| 10% | 1564 | 1565 | 1.14664 | −0.909 |
| 50% | 1600 | 1601 | 1.13970 | −0.207 |
| 90% | 1636 | 1637 | 1.13241 | −1.119 |

The following reproduces the twelve deletion entries in [[Directions for Part III]]. All maximization and rounding use integer arithmetic. Floating point enters only in reporting the root and residual.

~~~python
from math import comb, log2
from itertools import accumulate
from statistics import NormalDist
def check(n, a, b):
    x = list(accumulate(comb(n,i) for i in range(n+1)))
    D = (a * 2**n)//b
    q = next(i for i,v in enumerate(x) if v>D)
    k = q
    for i in range(q+1,n+1):
        if (x[i]-D)*x[k//2] > (x[k]-D)*x[i//2]:
            k = i
    c = (x[k]-D+x[k//2]-1)//x[k//2]
    z = NormalDist().inv_cdf(a/b)
    main = n*(.75*log2(3)-1) - .25*log2(3)*z*n**.5
    return q,k,round(2**(log2(c)/n),5),round(log2(c)-main,3)

for n in (200,800,3200):
    for a,b in [(1,1000),(1,10),(1,2),(9,10)]:
        print(n,a/b,check(n,a,b))
~~~

## 2. What does the auxiliary factor cost?

Let P and Q now be any target and source exponent polynomials with positive constant terms, including powers. Let H have nonnegative integer multiplicities and dimension $d=H(1)>0$. Write $c(P,Q)$ for the minimum whole-block cost. Each source block carries H and the target carries H once.

**Finite inequality.** If $j_0$ is the smallest occupied exponent of H and $a$ its multiplicity, then

$$
a S_P(k)\le S_{PH}(k+j_0),\qquad
S_{QH}(k+j_0)\le d S_Q(k).
$$

The first inequality keeps just the lowest layer of H. The second uses the fact that all shifts are at least $j_0$. With $c'=c(PH,QH)$ we have $a S_P(k)\le c'd S_Q(k)$ for every k. Since $a\ge1$ and $c'd$ is an integer,

$$
c(P,Q)\le d\,c(PH,QH).
$$

Multiplying by $Q(1)$ proves that total source dimension never falls. The argument allows a different H at every n, arbitrary multiplicities, and no unit entry in H after shifting the thresholds as above. For H without a unit, ignore the initial thresholds at which both counts vanish. ∎

This is a comparison to the original task obtained by retaining one target slice. It does not establish that block count is the right hardware cost. The maps and the enlarged target also have costs in applications. A borrowed catalyst shared across blocks would be a different model.

## 3. Can one integer factor erase a grid penalty?

Here “erase” means equality of the limiting coefficient with the geometric lower bound at a specified maximizing scale. It does not require exact equality of finite block counts.

### 3.1 A smallest example

Take $A(z)=1+z$ and $B(z)=1+z^3$. On the unit interval the price is $1/(1-z+z^2)$, uniquely maximized at $r=1/2$ with value $4/3$. The spacings are 1 and 3. The two disagreement waves are the primitive cube roots of unity. For

$$
H(z)=1+2z+4z^2
$$

and either primitive cube root $\omega$ we obtain $H(r\omega)=1+\omega+\omega^2=0$. By the fixed-factor formula in [[Which waves survive the gaps]], this removes the leading grid penalty. The auxiliary diagonal consists of one 1, two copies of p and four copies of its square.

**Seven is minimal.** The polynomial $4z^2+2z+1$ is primitive and irreducible over the rationals by its negative discriminant. It vanishes at $\omega/2$. Every integer polynomial giving cancellation must be divisible by it over the rationals, hence over the integers by Gauss’s lemma. Evaluation at 1 makes the dimension a positive multiple of seven. The displayed H attains seven. ∎

### 3.2 A test for arbitrary algebraic peaks

For spacings g and h, let $\mathcal D$ consist of roots of unity whose orders divide exactly one of g and h. Form the finite set of required zeros $Z=\{r\omega:\omega\in\mathcal D\}$. The maximizing scale r is algebraic in the nonconstant interior problem because it solves $A'B-AB'=0$. For simultaneous cancellation at several specified peaks take the union of their zero sets.

**Criterion.** A nonzero polynomial with nonnegative integer coefficients and positive constant term vanishes at every required zero if and only if **none of those zeros has a positive real algebraic conjugate over the rationals**. Include the number itself among its conjugates.

Necessity follows from rational divisibility by the minimal polynomials and strict positivity on the positive axis. For sufficiency form P as the product of the distinct primitive integer minimal polynomials with positive leading coefficients. If Z is empty take $P=1$. All required zeros are nonzero, so $P(0)\ne0$. With no positive root, P is positive throughout the nonnegative axis by continuity and its leading sign.

Here is an elementary version of the classical positive-multiplier argument. Write $P(z)=\sum_{j=0}^d a_jz^j$. Its homogenization on the unit segment,

$$
f(t)=\sum_{j=0}^d a_j t^j(1-t)^{d-j},
$$

is strictly positive for $0\le t\le1$, including the leading coefficient at 1. It has a positive minimum. For $N\ge d$ the coefficient of degree k in $(1+z)^{N-d}P(z)$ divided by $\binom Nk$ is

$$
\sum_{j=0}^d a_j
\frac{(k)_j(N-k)_{d-j}}{(N)_d},
$$

where the subscripts denote falling factorials and the empty product is 1. This follows by dividing each $\binom{N-d}{k-j}$ by $\binom Nk$, with out-of-range terms zero. For fixed d, expanding the falling factorials makes the expression $f(k/N)+O_P(1/N)$ uniformly in k, because each lower-degree product is $O_d(N^{d-1})$ for $d\ge1$. The constant case is immediate. Thus for sufficiently large N the integer coefficients are all positive. The multiplier preserves every required zero. ∎

The positivity result is classical. See [Hong and Riggs on Poincaré multipliers](https://arxiv.org/abs/2301.00331). The application here combines it with the Fourier test for cumulative counts. At tied peaks, simultaneous cancellation is a stronger demand than merely bringing the global maximum down to the largest geometric coefficient.

**A useful distinction.** For the original pair the offending number is $1-\sqrt2$, whose conjugate $1+\sqrt2$ is positive. Cancellation is impossible. For any positive rational peak every nontrivial root of unity times that peak has no positive real conjugate. In fact, for $r=a/b$ in lowest terms and $L=\mathrm{lcm}(g,h)$ one can use

$$
H(z)=\sum_{j=0}^{L-1}a^{L-1-j}b^j z^j.
$$

At $r\omega$ this is $a^{L-1}$ times the geometric sum of L powers of $\omega$. This construction kills all nonconstant Lth waves, possibly more than necessary. It need not minimize dimension.

Even spacings 1 and 2 can admit cancellation. Take $A=3+4z$ and $B=1+z^2$. The derivative numerator is $4-6z-4z^2$, so the maximum is at $1/2$. The factor $1+2z$ kills the alternating wave. **The original impossibility belongs to the peak as well as the spacings.**

## 4. Questions for review

1. Check the quantile rounding and the uniform bound on all thresholds in §1. Can one resolve the bounded term using the fractional position of the binomial quantile and the parity of q?
2. Check the dimension inequality with repeated lowest exponents. When is there equality, and what changes if a single auxiliary object can actually be returned?
3. Check the conjugate test against the fixed-factor formula, particularly when several peaks compete. For nontrivial Z, the product P above forces every admissible dimension to be a multiple of $P(1)$. When is that lower bound attainable?
4. For the exact problem in proposal 3, test a correction involving both the fourth cumulant and the square of the third, as well as the maximizing lattice position. This is a suggestion for investigation. The deletion expansion in §1 does not prove such a correction.
