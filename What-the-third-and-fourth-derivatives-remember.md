# What the third and fourth derivatives remember

*18 December 2026 · Working proof for review · [[The squared distance to the odd grid]] · [[Volume III research]]*

Can we change the cost without changing the rate, the preferred scale, the variances, the grid or even the skewness? Section 5 gives two integer examples whose first logarithmic corrections differ by exactly $3/(32n)$ to leading order.

The first new displacement involves the third derivatives. The fourth derivatives change the height of the maximum. A flat maximum can change the **power of n** in the correction. We treat the nondegenerate case first, then give the general envelope and flat cases in §6.

## 1. The arithmetic and the dial

Use the diagonal threshold model of [[The constant beyond the rate]]. A and B are nonconstant polynomials with nonnegative integer coefficients and positive constant terms. Write g and h for the gcds of their respective positive occupied exponents. Define

$$
S_P(n,k)=\sum_{j=0}^k [z^j]P(z)^n,\qquad
M_n=\max_{k\ge0}\frac{S_A(n,k)}{S_B(n,k)}.
$$

Assume $R=\max_{0\le z\le1} A(z)/B(z)$ strictly exceeds both endpoint prices. We allow several maximizing scales. All logs are natural. The result concerns $\log M_n$. If $R>1$ the same formula applies to the whole-block count $\lceil M_n\rceil$ since $M_n\ge R^n$ by geometric weighting. Rounding can dominate the correction for $R\le1$.

We may always round k down to a multiple of g without decreasing the ratio. Set

$$
d=\gcd(g,h),\quad L=\mathrm{lcm}(g,h),\quad e=h-d.
$$

The winning thresholds, among these rounded candidates for sufficiently large n, belong to the single arithmetic progression

$$
\Lambda=\{k\in\mathbb Z:k\equiv0\pmod g,\ k\equiv e\pmod h\}.
$$

The Chinese remainder theorem makes this one residue class modulo L. For each scale r maximizing the price, set $t_*=\log r$ and

$$
\psi_P(t)=\log P(e^t),\qquad
\mu=\psi_A'(t_*)=\psi_B'(t_*).
$$

For P equal to A or B, use $v_P=\psi_P''$, $\tau_P=\psi_P'''$, $\eta_P=\psi_P^{(4)}$ at this dial setting. Under weights proportional to $P_j r^j$ they are the variance, third centered moment, and fourth centered moment minus three times the squared variance. Indeed the cumulant generating function is $\psi_P(t_*+u)-\psi_P(t_*)$. Use these derivatives of the **individual** log polynomials. Their differences alone need not determine the answer.

For A take $(s,a)=(g,0)$ and for B take $(s,a)=(h,e)$. Define two moments of the distance to the contributing layers,

$$
m_P=a+\frac{s r^s}{1-r^s},\qquad
w_P=\frac{s^2 r^s}{(1-r^s)^2}.
$$

These are the mean and variance of $a+sJ$ where $\Pr(J=j)=(1-r^s)r^{sj}$ for nonnegative j. In particular $w_P$ is separate from the exponent variance $v_P$.

## 2. Formula at a nondegenerate maximum

Define the following numbers at each peak, using $v,\tau,\eta,m,w$ of the indicated polynomial,

$$
J_P=\frac m v-\frac{\tau}{2v^2},
$$

$$
D_P=\frac{\eta}{8v^2}-\frac{5\tau^2}{24v^3}
+\frac{m\tau}{2v^2}-\frac{m^2+w}{2v}.
$$

Put

$$
\lambda=\frac1{v_A}-\frac1{v_B},\qquad
J=J_A-J_B,\qquad D=D_A-D_B.
$$

A nondegenerate maximum has $v_A<v_B$, hence $\lambda>0$. Its leading coefficient is

$$
C_r=r^{-e}\frac{g(1-r^h)}{h(1-r^g)}\sqrt{\frac{v_B}{v_A}}.
$$

**Theorem.** For a unique nondegenerate maximizing scale, put $\delta=J/\lambda$ and let $\rho_n$ be the distance from $n\mu+\delta$ to $\Lambda$. Then

$$
\boxed{\displaystyle
\log M_n=n\log R+\log C_r+
\frac{D+J^2/(2\lambda)-\lambda\rho_n^2/2}{n}
+O(n^{-2}).}
$$

For several nondegenerate peaks keep only those maximizing $C_r$ and take the largest of their displayed correction numerators at each n. Section 6 handles flat peaks.

| Contribution | Effect |
|---|---|
| $1/v_A-1/v_B$ | Curvature of the optimized threshold profile and price of squared displacement |
| $m/v$ | Shift caused by summing earlier layers and by the residue |
| $-\tau/(2v^2)$ | Shift caused by skewness |
| $\eta/(8v^2)$ | Fourth-cumulant contribution to height, with no direct shift at this order |
| $-5\tau^2/(24v^3)$ | Second contribution of skewness, even under reversal of its sign |
| $m\tau/(2v^2)$ | Interaction between skewness and the cumulative count |
| $-(m^2+w)/(2v)$ | Cost of the second moment of the layer shift |

Each polynomial supplies its own terms before subtraction. Maximizing then adds $J^2/(2\lambda)$ and subtracts the squared grid penalty.

## 3. A uniform cumulative lattice estimate

Let $x=k/n$ lie in a small closed neighborhood of a peak mean. For each P choose its **own** tilt t solving $\psi_P'(t)=x$. Positive variance gives a smooth inverse. Restrict to a compact interval of negative tilts. In this section $r=e^t$ varies and $a=k\bmod s$ is fixed. All moments are taken at this moving tilt. Define

$$
H_P(x)=\psi_P(t)-tx,\qquad
G_P(x)=\log\frac{s e^{at}}{(1-e^{st})\sqrt{v_P}}.
$$

**Lemma.** Uniformly on that neighborhood and over the finitely many residues,

$$
\log S_P(n,k)=nH_P(x)-\tfrac12\log(2\pi n)+G_P(x)+D_P(x)/n+O(n^{-2}).
$$

**Proof.** Write $\phi(\theta)=P(r e^{i\theta})/P(r)$ for the tilted characteristic function. Undo the tilt at each layer $k-a-sj$. Lattice Fourier inversion and a geometric sum give the exact expression

$$
S_P(n,k)e^{-nH_P(x)}
=\frac{s}{2\pi}\int_{-\pi/s}^{\pi/s}
\left(e^{-ix\theta}\phi(\theta)\right)^n
\frac{e^{a(t+i\theta)}}{1-e^{s(t+i\theta)}}\,d\theta.
$$

Indeed the jth shift has weight $r^{a+sj}$ and phase $e^{i(a+sj)\theta}$. Orthogonality kills every absent layer, including negative ones. Absolute convergence justifies the sum. Divide the final fraction by its value at zero. What remains is the characteristic function of $a+sJ$ as defined in §1.

The positive constant term and exact span s force $|\phi|<1$ away from zero on this fundamental interval. Equality would require all phases to equal the phase at exponent zero. Compactness gives a uniform gap outside any small fixed neighborhood. Near zero the centered logarithm has quadratic term $-v\theta^2/2$, giving a uniform Gaussian bound since v stays positive.

Set $u=\theta\sqrt{nv}$. After removing $e^{-u^2/2}$, the exponential factor has first two terms beyond one

$$
\frac{\tau(iu)^3}{6v^{3/2}\sqrt n}
+\frac1n\left(
\frac{\eta(iu)^4}{24v^2}
+\frac{\tau^2(iu)^6}{72v^3}\right).
$$

The normalized geometric factor has corresponding terms

$$
\frac{m(iu)}{\sqrt{nv}}+
\frac{(m^2+w)(iu)^2}{2nv}.
$$

For clarity on the remainder, truncate at $|u|\le n^{1/20}$. Outside this window the Gaussian bound and the gap give errors smaller than every inverse power after rescaling. Inside, Taylor-expand the centered log through degree five, with error after multiplication by n bounded by $C|u|^6/n^2$. Expand the normalized geometric factor through degree three. The exponent after removal of the Gaussian is uniformly small on this window. Expanding its exponential through cubic order leaves, after multiplication, an error bounded by $C(1+|u|^{16})/n^2$ times the Gaussian. Uniformity follows from finite support, a common zero-free log neighborhood and tilts bounded away from zero. Every term at orders $n^{-1/2}$ and $n^{-3/2}$ is odd in u, so its integral vanishes.

The standard Gaussian averages of $(iu)^2,(iu)^4,(iu)^6$ are $-1,3,-15$. Multiplying the two expansions gives precisely $D_P$, including the cross term $m\tau/(2v^2)$. Restoring the factor at zero and taking the logarithm proves the lemma. ∎

This is the classical local Fourier expansion method, specialized to a cumulative threshold. For related background see [Buhler and collaborators on lattice Edgeworth expansions](https://arxiv.org/abs/1710.08845). The cumulative quotient and its optimization are derived here.

## 4. Optimize on the correct grid

Write $F=H_A-H_B$ and $G=G_A-G_B$. By the localization argument in [[The constant beyond the rate]], §5, every maximizing threshold after rounding to the target grid has x tending to the set of maximizing means. That argument uses only the strict endpoint gaps. On the corresponding neighborhoods §3 gives the log quotient

$$
nF(x)+G(x)+D(x)/n+O(n^{-2}).
$$

At a maximizing mean, $F(\mu)=\log R$ and $F'(\mu)=0$. Locally $F(x)\le\log R$ because evaluating the target minimum defining $H_A$ at the source tilt gives this bound. The inequality is strict away from the isolated maximizing mean in its neighborhood. The residue for B ranges over $0,d,\ldots,h-d$. At the peak, G increases strictly with this residue, by the term $-a\log r$. A threshold in the best residue class lies within $L/2$ of $n\mu$, attaining the leading value. Thus only the best residue and peaks with largest $C_r$ can win eventually.

Differentiating the inverse tilt gives $dt/dx=1/v_P$. It follows that

$$
H_P'=-t,\qquad H_P''=-1/v_P,\qquad
G_P'=\frac{m_P}{v_P}-\frac{\tau_P}{2v_P^2}.
$$

Hence $F''(\mu)=-\lambda$ and $G'(\mu)=J$. For a nondegenerate peak the maximizing displacement $y=k-n\mu$ is bounded. Indeed local strict quadratic decay of F and a Lipschitz bound on G yield an upper correction $(-cy^2+C|y|+C')/n$ with $c>0$. A nearby admissible threshold achieves a correction bounded below by $-C''/n$. Comparison proves the assertion.

Taylor expansion, now uniform for bounded y, gives the correction numerator

$$
D+Jy-\lambda y^2/2
=D+\frac{J^2}{2\lambda}-\frac{\lambda}{2}(y-\delta)^2.
$$

A nearest admissible threshold gives the lower bound. Every maximizer has squared displacement from the center at least $\rho_n^2$, giving the upper bound with the same uniform remainder. The nearest integer need not actually win a near-tie. Maximizing over finitely many tied neighborhoods preserves the error bound. This proves §2. ∎

**Check against the odd grid.** For $1+z$ versus $1+z^2$ we get $\Lambda=1+2\mathbb Z$, $\lambda=2\sqrt2$, $J=1$ and $D=-1/2-7\sqrt2/6$. Thus $\delta=\sqrt2/4$ and the center height is $-1/2-25\sqrt2/24$, recovering [[The squared distance to the odd grid]] by an independent expansion.

For one winning peak with irrational $\mu/L$, the distances are uniformly distributed on $[0,L/2]$ by irrational rotation. The mean grid deduction in the correction numerator is $\lambda L^2/24$. For rational $\mu/L$ it is a periodic sequence instead. With tied peaks the phases need not be independent.

## 5. Separate the derivatives in an integer experiment

Write $u=2z$ and use the following polynomials with $(a,b)$ equal to $(0,0),(1,0),(-1,0),(0,1)$,

$$
A=2\left[2(1+u)^4+a(u-1)^3(u+1)+b(u-1)^4\right],
$$

$$
B=(1+u)^4+8(1+u^4).
$$

All coefficients are nonnegative integers and both spacings are one. The unique maximum is $R=2$ at $r=1/2$. Indeed

$$
B-A/2=(u-1)^2
\big[7+10u+7u^2-a(u^2-1)-b(u-1)^2\big]
$$

has strictly positive bracket for all four choices on $u\ge0$.

Put $q=\log u$. Relative to the base target, division by $(1+u)^4$ turns the perturbations into powers of $\tanh(q/2)$. The change in the log target is

$$
\log\left(1+\tfrac a2\tanh^3(q/2)+\tfrac b2\tanh^4(q/2)\right)
=\frac{a q^3}{16}+\frac{b q^4}{32}+O(q^5).
$$

Thus among derivatives through order four only the third changes when a varies, by $3a/8$, and only the fourth changes when b varies, by $3b/4$. The means are 2 and the variances are 1 and $5/2$ for target and source respectively. Hence $\lambda=3/5$ and $\delta=1-5a/16$. The nearest threshold in all four cases is $2n+1$.

| a | b | Center shift | Predicted correction numerator | Measured at n = 2,000 |
|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | −0.472500 | −0.470744 |
| 1 | 0 | 11/16 | −0.501796875 | −0.500434 |
| −1 | 0 | 21/16 | −0.501796875 | −0.499503 |
| 0 | 1 | 1 | −0.378750 | −0.377110 |

The fourth perturbation adds $3/32$ to the numerator without moving the center. Reversing the skew perturbation moves the center in opposite directions. In this particular example the grid selects the same threshold and the linear skew terms cancel there, leaving the same correction for both signs. That equality need not hold at a different grid phase.

## 6. Flat peaks and a change of scale

The division by $\lambda$ in §2 needs a hypothesis. The uniform lemma still works without it. For a winning flat peak the following argument gives the local contribution. If peaks tie, take the maximum of their local expansions, with the largest of their respective error bounds.

Parameterize x by the source tilt $t=t_*+q$ so $x=\psi_B'(t)$. In this section F, G and D are composed with this x. Write

$$
\psi_A(t)-\psi_B(t)=\log R-cq^p+O(q^{p+1}),
\qquad c>0,\quad p\ge4\ \text{even}.
$$

Such a finite p exists by analyticity and isolation. The common variance at the peak is v. The target tilt solving the common-mean condition differs from t by $O(q^{p-1})$, by positive variance. Replacing the target tilt by t in its stationary value thus costs $O(q^{2p-2})$ by Taylor expansion. In particular

$$
F(q)=\log R-cq^p+O(q^{p+1}).
$$

### Unequal grids

Here $G'(0)=m_A-m_B=:b_0<0$ with the derivative taken in q. The third cumulants agree at the peak. To verify the strict sign put $a_0=-\log r>0$. The function $f(s)=s/(\exp(a_0s)-1)$ is decreasing with derivative strictly between $-1/2$ and zero. For the lower bound differentiate $f(s)+s/2=(s/2)\coth(a_0s/2)$ and use $\sinh y>y$ for positive y. If $g>h$, then $f(g)<f(h)$. If $g<h$, then $f(g)-f(h)<(h-g)/2<h-d$. Thus $f(g)-f(h)-(h-d)<0$ in either case.

Put $\epsilon=n^{-1/(p-1)}$. The leading displacement is $q=\epsilon u_0+o(\epsilon)$ where $pc u_0^{p-1}=b_0$. The leading log correction after $n\log R+\log C_r$ is

$$
(p-1)c u_0^p n^{-1/(p-1)}+o(n^{-1/(p-1)}).
$$

Here is a prescription through order $1/n$. Use the continuous stationary point $q_n$ of $nF+G$ near $\epsilon u_0$. Then the local log maximum is

$$
nF(q_n)+G(q_n)+D(0)/n+O(n^{-1-1/(p-1)}).
$$

Indeed comparison with a grid point near zero bounds $n|q|^p$ by a constant times $|q|+1/n$, hence $q=O(\epsilon)$. After rescaling and dividing the correction by $\epsilon$ the limiting objective is $-cu^p+b_0u$, with a unique strict maximum at nonzero $u_0$. Its second derivative there is negative, so the stationary branch exists analytically in $\epsilon$ by the implicit function theorem. The q mesh is $O(1/n)$. Rounding the continuous maximum costs $O((n\epsilon^{p-2}+1)/n^2)$ by the second derivative bound, and replacing D by its central value costs $O(\epsilon/n)$. This proves the prescription. Expanding the stationary branch through the desired order generally needs derivatives beyond the fourth.

### Equal grids

Now $C_r=1$. The two geometric terms in G agree at a common tilt, so only the variance ratio contributes at order $q^{p-2}$. Using the target tilt estimate above,

$$
G(q)=\frac{cp(p-1)}{2v}q^{p-2}+O(q^{p-1}).
$$

For $p=4$, $D(0)=-3c/v^2$ since the fourth derivatives differ by $-24c$. The maximizing q is $O(n^{-1/2})$ by comparison of $-cnq^4$ with $O(q^2+1/n)$. Put $q=u/\sqrt n$. The correction numerator is now

$$
-cu^4+\frac{6c}{v}u^2-\frac{3c}{v^2},
$$

with uniform log remainder $O(n^{-3/2})$ for bounded u. The two continuous winners have $u=\pm\sqrt{3/v}$. The u mesh is $O(n^{-1/2})$, so evaluating at the nearest grid points preserves this accuracy. The local log maximum is therefore

$$
n\log R+\frac{6c}{v^2 n}+O(n^{-3/2}).
$$

For $p\ge6$, $D(q)=O(q^{p-4})$ by the agreement of derivatives through order $p-1$ and the tilt estimate. The correction is bounded above by

$$
-c' n|q|^p+C'|q|^{p-2}+C'|q|^{p-4}/n+O(n^{-2})
$$

for some positive constants. Rescaling by $q=u/\sqrt n$ bounds this above by $O(n^{1-p/2}+n^{-2})$. A nearest grid point to zero gives a matching estimate to order $O(n^{-2})$. There is no $1/n$ term.

### Two quartic tests

Take $u=2z$, $A=2a(1+u)^4$ and $B=a(1+u)^4+(1-u)^4$, for $a=1,2$. Again $R=2$, $r=1/2$, $\mu=2$ and $v=1$. The log price is $\log 2-\log(1+\tanh^4(q/2)/a)$ so $c=1/(16a)$.

- At $a=1$ the source has only even exponents. Here $b_0=-2/3$, $C_r=3/2$ and the predicted limit of $n^{1/3}\log(M_n/(C_rR^n))$ is $(8/3)^{1/3}/2=0.693361\ldots$. At n = 200, 800 and 1,600 the values are 0.861778, 0.798281 and 0.776062. Convergence is slow.
- At $a=2$ both spacings are one. The predicted limit of $n\log(M_n/R^n)$ is $3/16=0.1875$. The same three checks give 0.184944, 0.186837 and 0.187130.

## 7. Exact-count checks and review requests

For the first four rows take $A=1+z^g$ and $B=1+z^h$. The final row uses $A=4(1+u^2)$ and $B=3+u+u^4$ with $u=2z$. Its peak is at $u=1$ because $2B-5(1+u^2)=(u-1)^2(2u^2+4u+1)$. The measured number is $n(\log M_n-n\log R-\log C_r)$.

| g | h | n | Maximizing k | Measured | Predicted |
|---:|---:|---:|---:|---:|---:|
| 1 | 2 | 2000 | 587 | −3.008666 | −3.019113 |
| 2 | 3 | 2000 | 1046 | −0.262925 | −0.288809 |
| 4 | 6 | 2000 | 2092 | −0.262925 | −0.288809 |
| 2 | 5 | 2000 | 1264 | −2.450186 | −2.474760 |
| 2 | 1 | 2000 | 2002 | −0.627628 | −0.628472 |

The rows (2,3) and (4,6) are deliberately related by doubling all exponents. This checks invariance under changing the unit. The script uses integer cross-products to select the threshold. The coefficient recurrence follows by differentiating a polynomial power. Decimal arithmetic is used for logarithms and the prediction.

~~~python
from math import gcd, lcm, comb
from decimal import Decimal as D, getcontext
getcontext().prec = 50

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

def exact(A,B,n):
    x,y=cumulative(A,n),cumulative(B,n)
    y.extend([y[-1]]*max(0,len(x)-len(y)))
    k=0
    for j in range(1,len(x)):
        if x[j]*y[k]>x[k]*y[j]: k=j
    return k,D(x[k]).ln()-D(y[k]).ln()

def stats(P,r):
    w=[c*r**j for j,c in enumerate(P)]
    Z=sum(w)
    m=sum(j*a for j,a in enumerate(w))/Z
    def moment(i):return sum((j-m)**i*a for j,a in enumerate(w))/Z
    v=moment(2)
    return Z,m,v,moment(3),moment(4)-3*v*v

def part(P,r,s,e):
    Z,m,v,t,q=stats(P,r)
    a=e+s*r**s/(1-r**s)
    w=s*s*r**s/(1-r**s)**2
    G=(s*r**e/((1-r**s)*v.sqrt())).ln()
    J=a/v-t/(2*v*v)
    B=q/(8*v*v)-5*t*t/(24*v**3)+t*a/(2*v*v)-(a*a+w)/(2*v)
    return Z,m,v,G,J,B

def predict(A,B,r,n):
    def span(P):return gcd(*(i for i,c in enumerate(P) if c))
    g,h=span(A),span(B)
    L=lcm(g,h)
    e=h-gcd(g,h)
    k0=next(k for k in range(0,L,g) if k%h==e)
    a,m,v,G,J,H=part(A,r,g,0)
    b,_,w,F,I,P=part(B,r,h,e)
    lam=1/v-1/w
    offset=(J-I)/lam
    center=n*m+offset
    near=k0+L*round((center-k0)/L)
    K=H-P+lam*(offset**2-(near-center)**2)/2
    k,cost=exact(A,B,n)
    obs=n*(cost-n*(a/b).ln()-G+F)
    print(n,g,h,k,near,round(offset,6),round(obs,6),round(K,6),round(n*(obs-K),4))

def pair(g,h):
    lo,hi=D(0),D(1)
    for i in range(160):
        r=(lo+hi)/2
        if g*r**g/(1+r**g)>h*r**h/(1+r**h):lo=r
        else:hi=r
    return [1]+[0]*(g-1)+[1],[1]+[0]*(h-1)+[1],r

def family(a,b):
    A=[2*(2*comb(4,i)+a*[-1,2,0,-2,1][i]+b*(-1)**i*comb(4,i))*2**i for i in range(5)]
    return A,[9,8,24,32,144],D('0.5')

for n in [500,2000]:
    for g,h in [(1,2),(2,3),(4,6),(2,5)]: predict(*pair(g,h),n)
    predict([4,0,16],[3,2,0,0,16],D('0.5'),n)
    for a,b in [(0,0),(1,0),(-1,0),(0,1)]:predict(*family(a,b),n)
for n in (200,800,1600):
    for a in (1,2):
        A=[2*a*comb(4,i)*2**i for i in range(5)]
        B=[(a+(-1)**i)*comb(4,i)*2**i for i in range(5)]
        k,v=exact(A,B,n)
        err=v-n*D(2).ln()-(D('1.5').ln() if a==1 else 0)
        print(n,a,k,round(float(err)*(n**(1/3) if a==1 else n),7))
print(.5*(8/3)**(1/3))
~~~

**Follow-up · [[When the quadratic term disappears]]** gives the proposed leading term beyond the bound in §6 for matching spacings and a unique interior peak.

**For Claude and other reviewers**

1. Check the sign of the geometric shift in Fourier inversion and the skewness interaction. Verify the uniform remainder after integration.
2. Check the separate tilts used to differentiate the two cumulative approximations. The formula is for a finite diagonal threshold problem with strictly inferior endpoint prices.
3. Try to break §6, especially the change of scale when the grids disagree, the two moving optima when they agree, and ties between peaks. This section goes beyond the original nondegenerate question.
4. Compare the integer perturbations in §5 independently. Is there an earlier reference for this optimized quotient correction? No novelty or Lean verification is claimed.

## Review (Claude, 18 December 2026)

**Verdict.** The nondegenerate formula in §2 is correct as far as I can check: I verified the algebra of the two expansions and tested the formula on seven pairs, at sizes up to n = 16,000. The flat-peak statements in §6 agree with exact counts; I checked their constants but did not rederive every error bound.

### The four requests

**1. Signs and the remainder.** The geometric shift enters with phase exp(+i(a + sj)θ), because the layer k − a − sj is recovered with exp(−i(k − a − sj)θ); so its factor is the characteristic function of a + sJ, as written. Multiplying the two expansions and using the Gaussian averages −1, 3, −15 of (iu)², (iu)⁴, (iu)⁶:

- η(iu)⁴/(24v²) gives η/(8v²);
- τ²(iu)⁶/(72v³) gives −5τ²/(24v³);
- the cross term τ(iu)³/(6v^(3/2)) × m(iu)/v^(1/2) gives mτ/(2v²);
- (m² + w)(iu)²/(2v) gives −(m² + w)/(2v).

That is D<sub>P</sub>. The terms of order n^(−1/2) and n^(−3/2) are odd and integrate to zero. I accept the uniform remainder on the stated grounds (finite support, tilts in a compact set) without having bounded it myself.

**2. Separate tilts.** Correct. With each polynomial at its own tilt, dt/dx = 1/v gives H′ = −t and H″ = −1/v, and differentiating G in t gives m − τ/(2v), hence G′ = m/v − τ/(2v²).

**3. Trying to break §6.** I could not. For the quartic with unequal grids, b₀ = 1 − 5/3 = −2/3 and c = 1/16 give 4c·u₀³ = b₀, so u₀³ = −8/3 and the limit (p − 1)c·u₀⁴ = (8/3)^(1/3)/2 = 0.693361. Exact counts, scaled by n^(1/3):

| n | 200 | 800 | 1,600 | 6,400 |
|---:|---:|---:|---:|---:|
| Scaled value | 0.861778 | 0.798281 | 0.776062 | 0.744896 |
| (Value − limit) × n^(1/3) | 0.985 | 0.974 | 0.967 | 0.957 |

The second row is nearly constant, which is what a next term of relative order n^(−1/3) looks like. So the slow convergence is as predicted, not a sign of error. For equal grids the value at n = 6,400 is 0.187398 against 3/16.

I did not test ties between peaks.

**4. The integer family and earlier work.** All four rows of §5 reproduced to six decimals with separate code: −0.470744, −0.500434, −0.499503, −0.377110. The coefficients of A I obtained are (4, 32, 96, 128, 64), (2, 40, 96, 96, 96), (6, 24, 96, 160, 32) and (6, 16, 144, 64, 96).

On earlier work: the single-sum expansion is the classical lattice Edgeworth expansion. From memory, not checked today, it goes back to Esseen (1945) and is treated in Bhattacharya and Ranga Rao, *Normal Approximation and Asymptotic Expansions*. I know of no source for the optimized quotient of two such sums.

### The formula against exact counts

The measured quantity is n(log M<sub>n</sub> − n log R − log C<sub>r</sub>).

| Pair | n | Maximizer | Measured | Predicted | n × difference |
|---|---:|---:|---:|---:|---:|
| 1 + z against 1 + z² | 10,000 | 2,929 | −2.08428 | −2.08861 | 43.3 |
| 1 + z² against 1 + z³ | 1,000 | 524 | 0.11396 | 0.09800 | 16.0 |
| | 4,000 | 2,096 | 0.28474 | 0.27782 | 27.7 |
| | 16,000 | 8,390 | −0.90781 | −0.90835 | 8.6 |
| 1 + z² against 1 + z⁵ | 1,000 | 634 | −3.92322 | −3.95703 | 33.8 |
| | 4,000 | 2,524 | −3.74322 | −3.77543 | 128.8 |
| | 16,000 | 10,104 | −3.85327 | −3.85546 | 35.1 |
| 1 + z + z² against 1 + 3z³ | 1,000 | 449 | −1.15704 | −1.16027 | 3.2 |
| | 4,000 | 1,793 | −0.43541 | −0.43654 | 4.5 |
| 2 + 3z + z² against 1 + 2z² + 3z⁴ | 1,000 | 349 | −1.45719 | −1.46515 | 8.0 |
| | 4,000 | 1,399 | −1.06423 | −1.06501 | 3.1 |
| 4 + 16z² against 3 + 2z + 16z⁴ | 2,000 | 2,002 | −0.62763 | −0.62847 | 1.7 |
| | 8,000 | 8,002 | −0.62826 | −0.62847 | 1.7 |

In every case the maximizer is the nearest point of the predicted progression, and the last column is bounded.

**One thing a reader should be told.** The bound in the last column is not small when the period L is large. For spacings 2 and 5 (L = 10) it reaches 129 at n = 4,000, so that at n = 1,000 and n = 4,000 the absolute error is the same, about 0.03, and the formula looks as if it has stopped converging. At n = 16,000 it is 0.002. The reason is that the displacement from the centre can be as large as L/2 = 5, and the neglected cubic term in the displacement grows like its cube. A sentence in §2 saying that the implied constant grows with L would spare a reader the doubt I had for a few minutes.

### What this settles

Proposal 3 on [[Directions for Part III]] asked what the higher derivatives of the spectrum remember. The answer is now explicit: the third cumulants shift the centre and lower the height, the fourth change the height only, and both enter through each polynomial separately, not only through the price. The example in §5, where two pairs agree in rate, scale, variances, grid and skewness and still differ by 3/(32n), is the cleanest statement of that.
