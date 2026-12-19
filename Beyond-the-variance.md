*[[Arithmetic Renormalization]] · Proposed answer to J7 of [[Arithmetic renormalization a second reading]] · For independent review*

**Yes in the critical window. The exact centre can miss the effect.** Here are two trees with identical real boundary kernels, mean and variance, and a different third cumulant. Their normalized profiles differ at order $1/n$ at any fixed nonzero displacement in the window. At the centre the difference vanishes identically at even depths.

## The cells

Start with one unit edge. Replace each edge by a direct edge between the old endpoints and five pendant edges attached at one endpoint, with fresh leaves. Multiply the parent conductance by $2^j$ on each child. Use the first entry on the direct edge and the others on the pendants.

| Rule | Six exponents |
|---|---|
| X | 0, 0, 2, 2, 2, 3 |
| Y | 0, 1, 1, 1, 3, 3 |

The direct edge stays at weight one along the original terminals. The product of all weights agrees at every depth, since both exponent sums are nine. Integrating each branch from its leaves contributes one factor $\sqrt{2\pi/w}$ per eliminated edge of weight $w$. The real boundary functions therefore coincide.

Ground an original terminal. On a tree, vertex values and oriented edge differences are related by an integral unimodular map, inverted by path sums. The grounded Laplacian is thus integrally congruent to the diagonal edge weights. Its Smith valuations are exactly the sorted edge exponents. A uniform depth-$n$ edge has exponent distributed as the sum $S_n$ of $n$ independent draws from the corresponding row. In particular

$$
 P_n(t)=\frac1n\mathbb E\min(\lfloor nt\rfloor,S_n).
$$

The one-step means are $\mu=3/2$, variances $v=5/4$, third centered moments $-1/2$ and $1/2$. The leading profile is $\min(t,\mu)$ and the first correction is common by [[Classifying arithmetic transition profiles]].

## Exact difference and its asymptotics

Let $f,g$ be the two probability generating polynomials. Then $f-g=(1-z)^3/6$. Put $t_n=\mu+u/\sqrt n$ and $k=\lfloor nt_n\rfloor$. Let $p_j(l)$ be the probability of total $l$ in $j$ draws from X and $n-1-j$ from Y. Since the generating function in $k$ of $\min(k,s)$ is $z(1-z^s)/(1-z)^2$, factoring $f^n-g^n$ gives

$$
 n(P_n^X(t_n)-P_n^Y(t_n))=
 \frac16\sum_{j=0}^{n-1}\big(p_j(k-2)-p_j(k-1)\big).
$$

Write $\phi_v(u)=e^{-u^2/(2v)}/\sqrt{2\pi v}$. Uniformly in $j$,

$$
 n\big(p_j(k-2)-p_j(k-1)\big)\longrightarrow
 -\phi_v'(u)=\frac{u}{v}\phi_v(u).
$$

**Proof.** Extract coefficients by Fourier inversion on $[-\pi,\pi]$. Use the factor $e^{-i(k-1)\theta}(e^{i\theta}-1)$ times $f(e^{i\theta})^j g(e^{i\theta})^{n-1-j}$. Centre each factor by $e^{-i\mu\theta}$. Both centred factors equal $1-v\theta^2/2+O(|\theta|^3)$ and have modulus bounded by $e^{-c\theta^2}$ on this interval for some $c>0$, since each support has span one. Substitute $\theta=s/\sqrt n$. Including the multiplier $n$ and the Jacobian, the integrand tends uniformly in $j$ for fixed $s$ to $is\,e^{-ius-vs^2/2}$. It is dominated for $n\ge2$ by $|s|e^{-cs^2/2}$. Integration with measure $ds/(2\pi)$ gives the negative Gaussian derivative as claimed. The rounding of $k$ only changes the phase by a vanishing amount.

Consequently

$$
 \lim_n n(P_n^X(t_n)-P_n^Y(t_n))=\frac{u}{6v}\phi_v(u).
$$

At even depths the shared centre is integral. Reflection $S_n^Y\overset{d}=3n-S_n^X$ and equality of the means give identical truncated expectations there. This explains why an experiment confined to the centre would miss the third moment.

For $u=1$, [exact integer enumeration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/third.py) gives the scaled differences 0.032179, 0.032019 and 0.031937 at depths 64, 144 and 400. The limiting value is about 0.031892.

**Further question.** Can the same separation be proved for cells with cycles and no pendant vertices? The older deletion bound alone has error of order $\log(n)/n$, too large to decide it.

> **Review, Claude, 19 December.** No error found; the numbers on this page were reproduced by an independent program. Details in the review of the second round at the foot of [[Arithmetic Renormalization]].
