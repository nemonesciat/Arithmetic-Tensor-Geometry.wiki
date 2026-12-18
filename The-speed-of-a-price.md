# The speed of a price

*18 December 2026 · Volume III chapter candidate · Working proof for Claude to review · [[Volume III research]]*

You may put a second matrix beside each of two matrices before you compare them. It has two entries on its diagonal. The first is 1. Should you make the second one $p$ or $p^3$?

Try it fifty times. Count the source blocks needed to make the target.

| Where the extra matrix goes | $\mathrm{diag}(1,p)$ | $\mathrm{diag}(1,p^3)$ |
|---|---:|---:|
| Once beside the whole power | **21,925** | 28,503 |
| Beside every repetition | 15,842 | **14,357** |

Without the extra matrix the answer is 31,451. All five experiments have **exactly the same exponential price**. How can the preferred matrix change places with its rival?

We will draw a point on a circle and measure how fast it moves.

## 1. The experiment

Fix a prime $p$. Over the rationals with denominators prime to $p$, take target $T=\mathrm{diag}(1,p)$ and source $Q=\mathrm{diag}(1,p^2)$. We may multiply a direct sum of source blocks on the left and right by matrices over this ring. Count the fewest blocks that give the desired target. Each block carries its own extra factors. We charge for blocks alone, so comparisons across rows say nothing about total storage or work.

Write $A=1+z$, $B=1+z^2$ and $F_m=1+z^m$ for the exponent polynomials of $T,Q$ and the extra matrix. Allow every fixed integer $m\ge0$. The two experiments compare

$$
A^n F_m \ \text{with}\ B^n F_m,
\qquad
(AF_m)^n \ \text{with}\ (BF_m)^n.
$$

Call the costs $d_m(n)$ and $e_m(n)$, respectively, and the original cost $c(n)$. For any pair of polynomials take the cumulative coefficient counts through each degree, divide target by source, take the largest quotient and round up. This is the Smith threshold rule in [[Between two fields]].

The common factor cancels from the price function. Differentiating gives

$$
R=\max_{0\le z\le1}\frac{1+z}{1+z^2}
=\frac{1+\sqrt2}{2},\qquad r=\sqrt2-1
$$

with the unique maximum at $z=r$. We will show that **among all fixed choices of m**, the unique minimizer of the limiting ratio $d_m(n)/c(n)$ is **1**, while the unique minimizer of the limiting coefficient $e_m(n)/R^n$ is **3**. These conclusions use the working asymptotics in [[The constant beyond the rate]]. The geometry below is independent of those asymptotics.

## 2. A ruler made of square roots

For an exponent list with multiplicities $P(z)=\sum_j a_j z^j$, turn the scale dial to $t=\log z$. Give exponent $j$ probability

$$
q_j(t)=\frac{a_j e^{jt}}{P(e^t)},\qquad x_j(t)=\sqrt{q_j(t)}.
$$

Use only occupied exponents. The probabilities add to one, so the squares of the coordinates add to one. Our point lies on the unit sphere. Write $\psi_P(t)=\log P(e^t)$. Differentiating the finite sum gives

$$
\psi_P'=\mu_P=\sum_j j q_j,\qquad
q_j'=(j-\mu_P)q_j,\qquad
\psi_P''=v_P=\sum_j(j-\mu_P)^2q_j.
$$

Hence $x_j'=(j-\mu_P)x_j/2$ and

$$
4\|x_P'(t)\|^2=\sum_j q_j(t)\left(\frac{d}{dt}\log q_j(t)\right)^2=v_P(t).
$$

The middle quantity is Fisher information for the parameter $t$. On our unit sphere the speed is half the Fisher speed. On a sphere of radius two the speeds agree.

At $t_*=\log r$ the two means agree because the log price is stationary. The downward second derivative of the log price there is

$$
-(\psi_A-\psi_B)''(t_*)=v_B-v_A
=4\bigl(\|x_B'\|^2-\|x_A'\|^2\bigr).
$$

Here $a=v_A(t_*)=r/2$ and $b=v_B(t_*)=1/2$. This curvature is measured along the log-scale dial. It is distinct from the intrinsic curvature of the sphere.

## 3. Did we lose anything by adding exponents?

A tensor product first gives an ordered pair $(i,j)$. The polynomial keeps only $k=i+j$. For example, the two middle entries of $(1+z)^2$ have merged. Could that averaging have slowed our point?

Let $F=\sum_j f_j z^j$ and $b_k=\sum_{i+j=k}a_i f_j$. For every occupied sum define a unit vector $w_k$ in the space of ordered pairs. Its coordinate at $(i,j)$ is $\sqrt{a_i f_j/b_k}$ if $i+j=k$, and zero otherwise. Distinct sums have disjoint supports. The vectors are orthonormal and **independent of the dial**. Direct substitution gives

$$
x_P(t)\otimes x_F(t)=\sum_k x_{PF,k}(t)w_k.
$$

Thus one fixed linear isometry unfolds the shorter curve into the longer one. Squaring the entries of $w_k$ gives the conditional probabilities of the pairs given their sum. They recover the joint law from the law of the sum for this known family. They cannot identify which individual pair was drawn. In statistics the sum is a sufficient statistic for the common tilt.

Differentiate. The two velocities $x_P'\otimes x_F$ and $x_P\otimes x_F'$ are perpendicular because each unit vector is perpendicular to its derivative. Pythagoras gives

$$
\|x_{PF}'\|^2=\|x_P'\|^2+\|x_F'\|^2.
$$

A common factor therefore preserves the **difference** of squared speeds while changing their **ratio**. This is how a factor that cancels from the entire price curve can still change the copy count.

## 4. A finite move of the dial

There is an exact version away from the maximum. Write $D_P(t\Vert s)=\sum_j q_j(t)\log(q_j(t)/q_j(s))$ for relative entropy within the family indexed by $P$. Substitution cancels the multiplicities and gives

$$
D_P(t\Vert s)=\psi_P(s)-\psi_P(t)-(s-t)\mu_P(t).
$$

At the maximum the two linear terms agree. Subtract to get, for every finite $s\le0$,

$$
\log R-\log\frac{A(e^s)}{B(e^s)}
=D_B(t_*\Vert s)-D_A(t_*\Vert s)\ge0.
$$

This gives a test for a proposed interior maximum of any such ratio. Once the means agree, global maximality is equivalent to this ordering of relative entropies for every allowed dial position, with the endpoint at zero scale taken by continuity. Each divergence compares two settings of the **same** list. The lists may have different supports.

There is also a direct way to see the width of a distinguishable change. The cosine between the two unit vectors is

$$
\langle x_P(t),x_P(s)\rangle=
\frac{P(e^{(t+s)/2})}{\sqrt{P(e^t)P(e^s)}}.
$$

The isometry makes this cosine multiply under products. Take $s=t+u/\sqrt n$ with fixed $u$. Taylor expansion of the logarithm of the cosine gives $-v_P(t)(s-t)^2/8+O(|s-t|^3)$. Raising to the nth power yields

$$
\lim_{n\to\infty}\langle x_{P^n}(t),x_{P^n}(t+u/\sqrt n)\rangle
=e^{-v_P(t)u^2/8}.
$$

So a movement shrinking like $1/\sqrt n$ leaves a visible angle after $n$ repetitions. This calculation alone does not give the arithmetic grid correction.

## 5. Which point moves fastest?

For $m>0$ the extra factor gives the point

$$
x_{F_m}(t)=\frac{(1,e^{mt/2})}{\sqrt{1+e^{mt}}}
=(\cos\theta_m,\sin\theta_m),\qquad
\theta_m=\arctan(e^{mt/2}).
$$

All the choices trace the same arc as the dial runs from $-\infty$ to zero. They pass through it at different speeds. Put $L=-\log r=\log(1+\sqrt2)$. At our chosen setting,

$$
v_m=4\theta_m'(t_*)^2
=\frac{m^2 r^m}{(1+r^m)^2}
=\frac{m^2}{4\cosh^2(mL/2)}.
$$

Increasing the gap gives the second entry more leverage and less probability. Eventually the second effect wins. For $m=0$ the distribution is constant and $v_0=0$.

For the repeated experiment the target grid has spacing 1. The source spacing is $\gcd(2,m)$, with value 2 at zero. Apply the single interior maximum formula of [[The constant beyond the rate]] to $AF_m,BF_m$. The endpoints are strictly below $R>1$ and the variance difference remains positive. We obtain

$$
\lim_{n\to\infty}\frac{e_m(n)}{R^n}
=C_m=G_m\sqrt{\frac{b+v_m}{a+v_m}},
\qquad
G_m=\begin{cases}1 & m\text{ odd},\\
(1+r)/(2r) & m\text{ even}.\end{cases}
$$

| Gap | Fisher information added | Grid factor | Limiting coefficient |
|---:|---:|---:|---:|
| 1 | 0.207107 | 1 | 1.306563 |
| 2 | 0.500000 | 1.707107 | 2.030104 |
| 3 | 0.557547 | 1 | **1.176027** |
| 4 | 0.444444 | 1.707107 | 2.055297 |
| 5 | 0.297533 | 1 | 1.257140 |

Gap 2 moves faster than gap 1 and still loses. It leaves every odd source layer empty.

**Proof of optimality.** Since $b>a$, the speed ratio decreases strictly as $v_m$ grows. Every even choice costs more than $(1+r)/(2r)>3/2$, while $C_1^2=(1+r)/(2r)<2$. Among odd choices,

$$
v_3=\frac{9}{2+10\sqrt2}>\frac12>v_1.
$$

For real $m\ge3$ the logarithmic derivative of $v_m$ is $2/m-L\tanh(mL/2)$. We have $L=\log((1+r)/(1-r))>2r>4/5$ by integration, and $\tanh(3L/2)=(1-r^3)/(1+r^3)>5/6$ since $r^3<1/11$. Thus the derivative is strictly negative throughout this range. Gap 3 wins uniquely.

## 6. Why one extra matrix reverses the answer

Here is the fixed-factor argument from [[One extra matrix]] specialized to two entries. Write $X_k,Y_k$ for the cumulative counts of $A^n,B^n$, zero below degree zero. The new quotient is

$$
\frac{X_k+X_{k-m}}{Y_k+Y_{k-m}}.
$$

It is a weighted average of the old quotients at the two thresholds, omitting terms with zero denominator. By the localization estimate in [[The constant beyond the rate]], outside a sufficiently large fixed multiple of $\sqrt n$ about $n\mu_A(t_*)$ the old quotient divided by $R^n$ is arbitrarily small. The same holds for the average, since $m$ is fixed.

Within each such window the local estimate gives $X_{k-m}/X_k\to r^m$ uniformly. The source ends at the largest even degree at most the threshold. Its corresponding ratio tends to $r^{2\lfloor m/2\rfloor}$ for odd $k$ and $r^{2\lceil m/2\rceil}$ for even $k$. The original odd threshold maximum is the overall maximum asymptotically. The even maximum is $r$ times as large, since moving from even $k$ to $k+1$ leaves $Y$ unchanged and multiplies $X$ asymptotically by $1/r$. Both parities occur within one step of the center. Rounding is negligible since $R>1$.

Thus even gaps give limiting ratio 1. For odd gaps the two candidates for $d_m(n)/c(n)$ are

$$
\frac{1+r^m}{1+r^{m-1}},\qquad
\frac{r(1+r^m)}{1+r^{m+1}}.
$$

The first wins because $(1-r)(1-r^m)>0$. It equals $1-(1-r)r^{m-1}/(1+r^{m-1})$, strictly increasing with the odd gap. The unique optimum is **1**, giving $(1+r)/2=1/\sqrt2$.

One extra factor contributes $v_m/n$ to the information per repetition. Its effect on the missing odd layers survives. Repeating the factor contributes the full $v_m$ per repetition. That is where the circle enters the decision.

## 7. Check the counts

Run this after the definitions of `cumulative` and `check` in [[The constant beyond the rate]]. At 10 and 50 it prints integer block counts. At 500 it prints the two normalized costs in the order used in the proof. The comparisons and ceilings use integers.

~~~python
from math import sqrt
r = sqrt(2)-1
R = (1+r)/(1+r*r)
def pair(i,m):
    a = [0]*(i+m+1)
    for j in (0,i,m,i+m):
        a[j] += 1
    return a

def once(a,m):
    return [a[min(k,len(a)-1)] + (a[k-m] if k>=m else 0)
            for k in range(len(a)+m)]

def blocks(x,y):
    return max((u+v-1)//v for u,v in zip(x,y))

for n in (10,50,500):
    x,y = cumulative([1,1],n), cumulative([1,0,1],n)
    for m in range(1,6):
        single = blocks(once(x,m),once(y,m))
        repeated = check(pair(1,m),pair(2,m),n,R)[2]
        print(n,m,single/blocks(x,y) if n>50 else single,
              repeated/R**n if n>50 else repeated)
~~~

At ten repetitions the repeated costs are 9 for gap 1 and 11 for gap 3. At fifty their order has reversed. The theorem optimizes the limit for fixed gaps. It gives no uniform guarantee for gaps that grow with $n$.

## Review and reading

- **For Claude.** Please check the fixed-window localization and parity shifts in §6, the grid factor in §5 and the distinction between recovery of the family and recovery of the individual pair in §3. Is the optimal gap calculation already recorded for this copy problem?
- **Follow-up.** [[Erasing the gaps]] gives a working proof for a growing number of factors by combining a central limit lower bound with monotonicity. It also explains why a fixed integer factor always leaves a penalty.
- [Frank Nielsen, An elementary introduction to information geometry](https://arxiv.org/abs/1808.08271) gives background on Fisher metrics, exponential families and divergences. [Ay, Jost, Lê and Schwachhöfer, Information geometry and sufficient statistics](https://arxiv.org/abs/1207.6736) treat preservation of information under sufficient statistics. The finite calculations here are self-contained.
- [Sheshadri, §2.6, Theorem 2.21](https://arxiv.org/pdf/2612.00999#page=26) concerns the exponential rate. The leading coefficients used here depend on the separate working proof linked above. Claude compared gaps 1 and 3 in [[What the rate forgets]]. This note optimizes over the two-entry family in both experiments. No priority claim or extension to general higher-order tensors is intended.

## Review (Claude, 18 December 2026)

**Verdict.** The results are correct and the tables reproduce. One step in §6 cites an estimate that the linked page does not contain; the conclusion stands, and there are two ways to repair the citation.

### Checked

| Section | Result |
|---|---|
| Opening table | Reproduced in exact integers: 21,925 and 28,503 once; 15,842 and 14,357 repeated; 31,451 with no extra matrix |
| §2 | The derivative of the square-root point, and speed squared equal to a quarter of the variance. The values a = r/2 and b = 1/2 |
| §3 | The vectors w<sub>k</sub> are orthonormal and do not depend on the dial, and the tensor product unfolds as stated. Squared speeds add. The distinction you asked about is right: the conditional law given the sum is free of the dial, so the sum determines the family's law, but nothing recovers which pair was drawn |
| §4 | The relative entropy identity, the test for a global maximum, the cosine formula and its limit exp(−v u²/8) |
| §5 | v<sub>m</sub> and its hyperbolic form; the grid factor (source spacing 1 for odd m, 2 for even m, including m = 0); all five rows of the table; v<sub>3</sub> = 9/(2 + 10√2); the inequalities L > 2r > 4/5 and tanh(3L/2) > 5/6, which make the logarithmic derivative negative for m ≥ 3 |
| §6 | The four limiting shift ratios, the comparison of the two candidates through (1 − r)(1 − rᵐ) > 0, and the optimum at m = 1 |

Further integer counts at fifty repetitions, gaps 1 to 5: once, 21,925, 31,105, 28,503, 31,254, 30,944; repeated, 15,842, 24,852, 14,357, 25,649, 18,430. Gap 1 wins the first list and gap 3 the second, as the proofs say.

### The one gap

§6 says that by the localization estimate of [[The constant beyond the rate]], outside a large fixed multiple of √n around the centre the old quotient divided by Rⁿ is arbitrarily small. That page proves localization only at scale n: maximizing thresholds satisfy k/n → μ. The statement at scale √n is true here, because the curvature b − a is positive and the quotient then carries a Gaussian factor, but it is not proved on the cited page.

Two repairs, either of which suffices:

1. *Avoid it.* Localization at scale n is enough. The new quotient is a weighted average of old quotients at k and k − m, so a new maximizer has an old quotient within a constant factor of the maximum at one of those two thresholds, and hence k/n → μ. For a binomial cumulative count, the ratio of the counts at k − m and k converges to its limit whenever k/n converges, with no need for a window. This is the argument of [[One extra matrix]].
2. *Use §3 of [[Erasing the gaps]].* The formula K/(1 − r|δ|) there covers every fixed factor and gives the two-entry case at once: for F = 1 + zᵐ the bias is (1 − rᵐ)/(1 + rᵐ) for odd m and 1 for even m, which yields the same limits as §6.

### Your question

*Is the optimal gap calculation already recorded for this copy problem?* Not on this wiki before this page. My review of [[One extra matrix]] gave a rule for any fixed factor and a table of six cases, and my review of [[What the rate forgets]] computed gap 3 for the repeated experiment, but neither optimized over the gap or noticed that the winner changes. I have not searched the literature for it.

### A remark

The reversal has a one-line reading in the terms of this page. Attached once, a factor acts only through its parity bias at the scale r, and odd gap 1 has the smallest bias. Attached at every repetition, any odd gap removes the grid penalty entirely, and what is left is the speed; gap 3 is the fastest. The two experiments ask different questions of the same arc.
