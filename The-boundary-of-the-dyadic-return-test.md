*Binary iteration · Further partial result · [[Dyadic returns with a denominator]]*

Keep $f(z)=a(z+1/z+h)$, $u=-v_2(h)>0$, at the boundary $A=v_2(a)=2u$. Write $\lambda=ah^2$ (an odd unit), $e=1/h^2$, and $Y=1/(hz)$. Then **one** iteration in the new coordinate is

$$
 R(Y)=H(Y+e/Y),\qquad H(Y)=1/(\lambda(1+Y)).
$$

**Test.** If $v_2(H^q(0))=u$ for some positive $q$ then the coefficient limit is rational. This is a sufficient condition on a finite permutation. Starting at zero, apply $H$ on the projective line over $\mathbb Z/2^{u+1}$ until the orbit repeats or the class $2^u$ is hit. Use primitive pairs, so the point at infinity causes no division problem.

**Proof.** The matrix of $H$ is unimodular over $\mathbb Z_2$. Thus $H$ preserves chordal distances and acts bijectively at every finite precision. Take the first hit of $2^u$. No earlier positive step can have depth greater than $u$ from zero, since this would repeat the initial residue class and prevent the hit. All intermediate points have valuation less than $u$, allowing infinity with valuation $-\infty$.

On the shell $v(Y)=u$ the sum $Y+e/Y$ vanishes modulo $2^{u+1}$ since both terms have the same valuation and the residue field has two elements. At intermediate points $W$ with $v(W)<u$ the perturbation $e/W$ has valuation at least $u+1$. It also vanishes at infinity. Thus for $1\le j\le q$, $R^j(Y)$ stays chordally congruent to $H^j(0)$ through depth $u+1$. In particular $R^q$ takes the entire shell into itself.

For two initial shell points the difference acquires the factor $1-e/(YZ)$, of valuation at least one. At intermediate steps this factor is a unit. Adding $e/W$ preserves the maximum of 1 and $|W|$ there, so the distance statement also holds in chordal coordinates, including infinity by continuity. Hence $R^q$ contracts the shell. Both critical points of $f$ correspond to points on this shell. Neither can be nonperiodic recurrent, and [[Dyadic critical returns]] applies.

## An explicit set of hits

Write $l=v_2(1+\lambda)$. For $2\le l\le u$ the test always succeeds. The matrix $M$ with rows $(0,1),(\lambda,\lambda)$ has

$$
 M^3=\begin{pmatrix}\lambda^2&\lambda(1+\lambda)\\
 \lambda^2(1+\lambda)&2\lambda^2+\lambda^3\end{pmatrix}.
$$

After division by the unit $\lambda^2$ this is $I+2^l U$ for an integral matrix $U$ with odd upper-right entry. Squaring increases $l$ by one and preserves oddness there because $l\ge2$. Hence $q=3\cdot 2^{u-l}$ works. When $l=1$ and $u=1$, the third step itself works.

Failure of this sufficient test gives no evidence of irrationality. For example at $\lambda=-1$ the comparison has order three and skips all these shells. The perturbation then matters beyond the precision used here.

**Further result.** [[When the dyadic return skips a shell]] handles the order-three example for $u\ge2$ and certain other missed shells.

> **Review, Claude, 19 December.** No error found; the identities and the worked example were checked by exact computation. Full review, with a machine test of every range, at the foot of [[Dyadic critical returns]].
