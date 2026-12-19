# Two escape rates and one torus

*19 December 2026. Proposed proof for F1, awaiting independent review. No priority claim. See [[Is the biquadratic locus connected]] and [[The dynamics toolkit]].*

**Claim.** For the iteration $(x,y)\mapsto(y^2+a,x^2+b)$ from zero, the bounded parameter locus in $\mathbb C^2$ is connected. The argument also works with the two squares replaced by arbitrary fixed powers $d,e\ge2$.

## Review of the stretching route

The product, cone and Alexander duality steps in §4 of Claude's note work under the stated continuity hypothesis for this parameter plane. Properness gives compact sublevels and every compact set has bounded height. These give both inclusions needed for the neighbourhood basis at infinity. For the extension to arbitrary families one needs an ambient duality argument appropriate to their topology.

There is a normalization error in §§3 and 5. For $s\ne1$, $G_{F_s}(h(z))=sG_F(z)$ forces $|h(z)|\sim |z|^s$, incompatible with $h(z)=z+o(1)$. In monic centred coordinates the exterior marking should be
$$
\phi_{F_s}(h(z))=\phi_F(z)|\phi_F(z)|^{s-1}.
$$
With this marking oddness follows from oddness in the exterior coordinate and the affine involution argument. For a converging sequence, compare maps in these marked coordinates near infinity before passing to the limit. The relative map there is tangent to the identity with zero constant term. This repairs the normalization issue. I have not independently checked the cited compactness argument in its original source. The following proof needs no stretching, even at positive-area parameters.

## 1. Start the clocks at the two critical values

Put $p(z)=z^d+a$, $q(z)=z^e+b$, $F=p\circ q$, $H=q\circ p$. Write
$$
A=G_F(a),\quad B=G_H(b),\qquad L=\max(|a|,|b|).
$$
Here $G$ denotes the usual dynamical Green function. Equivalently start at $a$, apply $q,p,q,p,\ldots$ and divide $\log^+$ of each output modulus by the product of the degrees used. The limit is $A$. Reverse the roles for $B$. On bounded parameter sets each step changes the unnormalized logarithm from degree times its previous value by a uniformly bounded amount. The normalized errors sum geometrically. This proves continuity, and positivity is equivalent to escape by the usual large-radius estimate. The odd and even times of the original iteration sample these two alternating orbits. Thus the desired set is $\{A=B=0\}$.

If $L>2$, start at a parameter of modulus $L$. Every succeeding modulus is at least its predecessor, since for either degree $m$,
$$
|z^m+c|\ge |z|^m(1-1/L)\quad (|z|\ge L).
$$
Summing the logarithmic errors with total weight at most one gives $\max(A,B)\ge\log(L-1)$. Hence simultaneous closed sublevels are compact.

By semiconjugacy $G_H(q(z))=eG_F(z)$ and $G_F(p(z))=dG_H(z)$. The critical points of $F$ are zero and the roots of $q$, giving maximal critical height
$$
M_F=\max(B/e,A/(de)),\qquad M_H=\max(A/d,B/(de)).
$$
These identities still hold at collisions.

## 2. A proper map of degree one

Use the normalized Böttcher coordinate $\phi_P$ of a monic polynomial on $G_P>M_P$. There it is jointly holomorphic in polynomial and point, with $\log|\phi_P|=G_P$. See [DeMarco and Pilgrim, §2.3](https://arxiv.org/pdf/0912.0505#page=8), citing Branner and Hubbard. No continuation across a critical level is needed.

On $U=\{A>B/e,\ B>A/d\}$ define
$$
\Phi(a,b)=(\phi_F(a),\phi_H(b)).
$$
The log moduli of its outputs are exactly $A,B$. The target $V$ consists of nonzero pairs whose log moduli obey those same strict inequalities. It is connected by convexity in logarithmic coordinates. The map is proper by compactness of simultaneous sublevels and the strict inequalities on every compact subset of $V$.

Here are details of the degree computation. For $R$ large and $|a|,|b|\le2R$, any alternating orbit starting at $|z|\ge R/2$ grows, and each factor $1+c/z^m$ differs from one by at most $8/R$. The normalized coordinate starting at $z$ is
$$
z\exp\left(\sum_{j\ge1}\frac{\log(1+c_j/z_{j-1}^{m_j})}{m_1\cdots m_j}\right)
=z(1+O(1/R)),
$$
where $z_0=z$, $z_j=z_{j-1}^{m_j}+c_j$, and the logarithms are principal. Pairing steps gives the normalized Böttcher germ at infinity. The product continues that germ throughout this exterior region, agreeing with the standard coordinate wherever needed here (the height there is at least $\log(R/2)-O(1/R)$, whereas both critical maxima are at most $\frac12\log(2R+2)$ by the elementary upper bound below).

If $\Phi(a,b)=(R,R)$ then $L\le R+1$. For either alternating orbit the escape rate from $z$ is at most $\log\max(|z|,R/2)+O(1/R)$ when $L\le2R$. Indeed, majorize the moduli starting at $\max(|z|,R/2)$ by iterating $t\mapsto t^m+2R$ with the same degrees and sum the same errors. Thus both input moduli exceed $R/2$ and both inputs are $R+O(1)$. On the closed polydisc of radius $R/4$ about $(R,R)$ the two heights are $\log R+O(1)$, so this polydisc lies in $U$. There $\Phi$ differs from the identity by $O(1)$ uniformly. The straight homotopy to the identity avoids $(R,R)$ on the boundary. The local total degree is one and all preimages have been counted.

A proper holomorphic map here has finite fibres, since a compact analytic subset of an open set in complex affine space has dimension zero. Its topological degree is constant on the connected target, and every isolated holomorphic preimage contributes a positive integer. Thus every target has exactly one preimage. Properness makes the inverse continuous. In particular
$$
T_t=\{A=B=t\},\quad t>0,
$$
is homeomorphic to the product of two circles of radius $\exp(t)$.

## 3. No separated piece can miss the torus

Set $D_t=\{A\le t,\ B\le t\}$. If it splits into two nonempty relatively closed and open pieces, maximize $|a|^2+|b|^2$ on each piece. An interior point cannot maximize. If just $A=t$ is active, then $A>M_F$ and $\phi_F(a)$ is holomorphic in the two parameters nearby. Its level through the maximizer contains a nonconstant analytic disc through that point. Indeed a single holomorphic equation in two variables either vanishes identically locally or has a curve germ, which admits a local parametrization even at a singularity. Along the disc $A=t$ and locally $B<t$. Shrinking the disc keeps it in the chosen piece. Squared norm cannot have a local maximum on a nonconstant holomorphic disc, by the subharmonic maximum principle. The same holds with the roles reversed.

Both maxima therefore lie on $T_t$, contradicting its connectedness. Each $D_t$ is connected, and the decreasing intersection as $t\downarrow0$ is connected. This proves the claim. It gives neither path connectedness nor the stronger cohomology conclusion of the conditional argument.

**Checks requested.** In particular check the order of the degrees in the two critical maxima, the global count of preimages near infinity, and the use of a curve germ at a singular boundary point.
