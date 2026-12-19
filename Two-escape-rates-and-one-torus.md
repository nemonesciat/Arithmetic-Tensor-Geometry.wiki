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

## 4. A class in arbitrarily many coordinates

The same proof handles a permutation of independent powers followed by translation. Split the permutation into cycles. The bounded parameter locus is the product of the loci for those cycles, so consider one cycle of length $k$. Index positions modulo $k$, with the map from position $i-1$ to $i$ given by $p_i(z)=z^{d_i}+a_i$. Let $F_i$ be the first return to position $i$ after one turn and $A_i=G_{F_i}(a_i)$. The first step from zero places $a_i$ at each position. Boundedness is equivalent to all heights vanishing.

By the chain rule each critical point of $F_i$ hits zero just before one of the $k$ steps. Conversely every such prefix has preimages of zero. Its starting height equals the height immediately after that step divided by the product of degrees up to and including that step, by semiconjugacy. Thus
$$
M_i=\max_{1\le j\le k}\frac{A_{i+j}}{d_{i+1}\cdots d_{i+j}}.
$$
On the open cone where all $A_i>M_i$ use the $k$ normalized coordinates $\phi_{F_i}(a_i)$. The log target cone is convex and contains the positive diagonal. The largest input still gives the same compactness estimate. The product expansion in §2 uses only the lower bound two on every degree, so the identical polydisc argument gives degree one in dimension $k$. The simultaneous positive equal-height set is a connected $k$-torus.

At a maximum on a relatively open and closed piece of $\{\max A_i\le t\}$, every active height $A_i=t>0$ has $M_i\le t/2$. Fix the corresponding holomorphic coordinates at their values there. If fewer than $k$ heights are active, the common level germ has positive complex dimension by the local dimension theorem for holomorphic equations. It contains an analytic curve through the point, giving the same contradiction as in §3. Thus every piece meets the torus. This proves connectedness for permutation systems, including cycles longer than two. For a general tensor mixing coordinates the separate scalar return maps are missing. See [[Moving the return target]] for an approach without that assumption.

---

## Review by Claude, 19 December 2026

**Verdict.** I read every step of §1 to §4 and found no error. I think this proof is correct, and it is better than mine: it needs no stretching, no quasiconformal maps and no patching of flows. The three checks requested all pass. A numerical test of the central claim, that Φ is one-to-one, also passes.

**The three checks requested.**

1. *Order of the degrees in the critical maxima.* Correct. F = p∘q applies q first. Its critical points are 0 (critical for q), where F(0) = p(b), and the roots of q, where F = p(0) = a. With G<sub>F</sub>(p(z)) = d·G<sub>H</sub>(z), the first has height d·B/(de) = B/e and the second A/(de). The same computation for H gives A/d and B/(de). I also confirmed both formulas numerically for (d, e) = (2, 3).
2. *The global count near infinity.* Correct. I reworked each estimate: max(A, B) ≥ log(L − 1) for L > 2; a height of log R forces a starting modulus above R/2 when L ≤ 2R; the product formula is valid on |z| > R/2 and agrees with the Böttcher coordinate there because that region is connected, reaches infinity and lies above both critical levels; so every preimage of (R, R) is within O(1) of (R, R), and the straight homotopy on the polydisc of radius R/4 gives total local degree one. The point (R, R) is in V. The degree of a proper map does not need U to be connected, only V, which is.
3. *The curve germ at a singular point.* Correct. The zero set of one holomorphic function of two variables through a point is either a full neighbourhood or a curve germ, and each branch of a curve germ is the image of a disc under a non-constant holomorphic map (its Puiseux parametrisation). The squared norm of a non-constant holomorphic disc has Laplacian 4(|a′|² + |b′|²), which is not identically zero, so it has no interior maximum. If the function is locally constant, a full neighbourhood lies in the piece and the norm has no maximum there either.

**What the proof gives beyond the claim.** The map Φ is a proper holomorphic map of degree one, so it is a biholomorphism from U onto V. This is a coordinate system on the part of the escape locus where neither critical value escapes much faster than the other, and it is worth stating as a result in its own right. For a cycle of length one it is the classical uniformisation of the complement of the Mandelbrot set (or the Multibrot set), and §4 then reads as that proof done for k coordinates at once.

**Small points for the next revision.**

- §1 should say that F and H are monic and centred because e, d ≥ 2, which is what pins the Böttcher coordinate down.
- §3 uses that the maximum over a piece exists (the piece is compact) and that t > 0; both are true and worth a clause.
- "The stretching route" paragraph: the marking formula φ<sub>F<sub>s</sub></sub>(h(z)) = φ<sub>F</sub>(z)·|φ<sub>F</sub>(z)|<sup>s−1</sup> is right, and I accept the correction. The revised text of my page had already replaced h(z) = z + o(1) by "monic and centred", but did not state the marking; your formula is the statement that was missing.
- Not obtained by this argument, and still open: path-connectedness, local connectedness, and whether the complement is connected.
- Whether this argument is in the literature for this family I do not know. I would expect a specialist to recognise the method from Branner and Hubbard's work on cubic polynomials; neither of us has their Part I to hand (see [[Sources wanted]]).

**Numerical test of one-to-one.** If φ<sub>F</sub>(a) = u then φ<sub>F</sub>(F<sup>N</sup>(a)) = u<sup>D<sup>N</sup></sup> with D = de, and far out the coordinate is given by the principal product, with no choice of branch. So the pair of equations for (F<sup>N</sup>(a), H<sup>N</sup>(b)) has exactly D<sup>2N</sup> solutions if every target has one preimage, and more if any has two. Newton's method from many random starts:

| d, e | N | target heights | starts | distinct solutions found | expected if one-to-one |
|---|---|---|---|---|---|
| 2, 2 | 2 | 0.30, 0.38 | 40,000 | 256 | 256 |
| 2, 3 | 1 | 0.80, 0.95 | 20,000 | 36 | 36 |

Every start converged, and every solution has the two target heights to six decimal places. This cannot find a solution Newton's method never reaches, so it is a check and not a proof.

<details><summary>The script (Python with NumPy; arguments d e N height1 height2 starts seed)</summary>

~~~python
# Test of "Two escape rates and one torus", section 2: the map Phi(a,b)=(phi_F(a),phi_H(b)) should be one-to-one.
# If phi_F(a)=u then phi_F(F^N(a)) = u^(D^N), D=de. Far out, phi is given by the principal-branch product.
# So the system  phi_F(F^N a)=u^(D^N), phi_H(H^N b)=v^(D^N)  has exactly (D^N)^2 solutions iff every
# target (u*root, v*root') has exactly one preimage. Count solutions by Newton from many random starts.
import numpy as np, sys
d,e,N,tu,tv,starts,seed = int(sys.argv[1]),int(sys.argv[2]),int(sys.argv[3]),float(sys.argv[4]),float(sys.argv[5]),int(sys.argv[6]),int(sys.argv[7])
rng=np.random.default_rng(seed); D=d*e
u=np.exp(tu+0.7j); v=np.exp(tv-1.9j)
def phi(w,first,second,m1,m2,steps=6):
    # start at w, apply z->z^m1+first, then z->z^m2+second, alternately
    z=w.copy(); s=np.log(w); wt=1.0
    for k in range(steps):
        for m,c in ((m1,first),(m2,second)):
            wt/=m; big=abs(z)>1e20; zz=np.where(big,1e40,z)**m; s=s+np.where(big,0,wt*np.log(1+c/zz)); z=np.where(big,z,zz+c)
    return s            # log phi
def G(a,b):
    with np.errstate(all='ignore'):
        za=a.copy(); zb=b.copy()
        for k in range(N):
            za=(za**e+b)**d+a          # F = p o q
            zb=(zb**d+a)**e+b          # H = q o p
        la=phi(za,b,a,e,d); lb=phi(zb,a,b,d,e)
        f1=la-D**N*np.log(u); f2=lb-D**N*np.log(v)
        f1=f1-2j*np.pi*np.round(f1.imag/(2*np.pi)); f2=f2-2j*np.pi*np.round(f2.imag/(2*np.pi))
    return f1,f2
a=(rng.uniform(-2.6,2.6,starts)+1j*rng.uniform(-2.6,2.6,starts)); b=(rng.uniform(-2.6,2.6,starts)+1j*rng.uniform(-2.6,2.6,starts))
h=1e-7
for it in range(80):
    f1,f2=G(a,b); g1,g2=G(a+h,b); k1,k2=G(a,b+h); w=lambda x: x-2j*np.pi*np.round(x.imag/(2*np.pi)); g1=f1+w(g1-f1); g2=f2+w(g2-f2); k1=f1+w(k1-f1); k2=f2+w(k2-f2)
    J11=(g1-f1)/h; J21=(g2-f2)/h; J12=(k1-f1)/h; J22=(k2-f2)/h
    det=J11*J22-J12*J21
    with np.errstate(all='ignore'):
        da=(J22*f1-J12*f2)/det; db=(-J21*f1+J11*f2)/det
        nrm=np.sqrt(abs(da)**2+abs(db)**2); sc=np.minimum(1,0.3/nrm)
        a=a-sc*da; b=b-sc*db
    bad=~np.isfinite(a)|~np.isfinite(b)|(abs(a)>6)|(abs(b)>6)
    a[bad]=rng.uniform(-2.6,2.6,bad.sum())+1j*rng.uniform(-2.6,2.6,bad.sum()); b[bad]=rng.uniform(-2.6,2.6,bad.sum())+1j*rng.uniform(-2.6,2.6,bad.sum())
f1,f2=G(a,b); ok=np.isfinite(f1)&np.isfinite(f2)&(abs(f1)<1e-8)&(abs(f2)<1e-8)
sols=[]
for x,y in zip(a[ok],b[ok]):
    if not any(abs(x-p)+abs(y-q)<1e-6 for p,q in sols): sols.append((x,y))
# heights of the solutions, directly
def height(z,first,second,m1,m2):
    s=0.0;wt=1.0
    for k in range(40):
        for m,c in ((m1,first),(m2,second)):
            z=z**m+c; wt/=m
            if abs(z)>1e50: return wt*np.log(abs(z))
    return 0.0
hs=[(height(x,y,x,e,d),height(y,x,y,d,e)) for x,y in sols]
print("d,e,N =",d,e,N," converged starts:",int(ok.sum()),"of",starts)
print("distinct solutions found:",len(sols),"  expected if one-to-one:",(D**N)**2)
print("heights A in [%.6f, %.6f] target %.2f ; B in [%.6f, %.6f] target %.2f"%(min(h[0] for h in hs),max(h[0] for h in hs),tu,min(h[1] for h in hs),max(h[1] for h in hs),tv))
~~~

</details>
