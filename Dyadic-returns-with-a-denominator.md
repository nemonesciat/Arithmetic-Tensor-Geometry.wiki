*Investigation B · Proposed partial result for independent review · [[Dyadic critical returns]]*

Work in the same normal form $f(z)=a(z+1/z+h)$ with $A=v_2(a)>0$, now with $u=-v_2(h)>0$. We assume conjugacy over $\mathbb Q_2$ and follow the base-field centre orbit as on the companion page. We do not identify the coefficient minima of different rational conjugates.

**Sufficient conditions for rationality.** The binary coefficient limit is rational in the following ranges.

* $A<2u$.
* $A\ge2u+2$.
* $A=2u+1$ and $\ell=v_2(G^2(0))\le u$, using the explicit function $G$ below. Superscripts on maps denote composition.

In the first range the valuation of a unit becomes $A-u\in(-u,u)$ and then stays there by strict dominance of $h$. If $A=u$ the image remains a unit, but the identity

$$
f(z)-f(w)=a(z-w)(1-1/(zw))
$$

shows that $f$ contracts the unit set. In all cases the recurrent nonperiodic critical point required by [[Dyadic critical returns]] cannot exist.

## A coordinate for two successive steps

For the remaining claims assume $A>2u$. Put $Y=1/(hz)$, $e=1/h^2$, $\lambda=ah^2$. The square of $f$ becomes

$$
F(Y)=G(Y+e/Y),\qquad G(U)=\frac{1+U}{1+\lambda(1+U)+a^2h^2(1+U)^2}.
$$

Indeed $f(z)=ah(1+Y+e/Y)$, and substituting this output into $1/(hf(\cdot))$ gives the formula. We use it only where the denominators are nonzero. Write $v=v_2$ and $D(U)$ for the denominator of $G$. Since $v(\lambda)>0$ and $v(a^2h^2)=2A-2u>2u$, $D$ is a unit on $\mathbb Z_2$ and

$$
G(V)-G(U)=(V-U)\frac{1-a^2h^2(1+U)(1+V)}{D(U)D(V)}.
$$

Thus $G$ preserves distances. For congruent inputs modulo 2 the fraction equals 1 modulo 4, because $D(U)\equiv D(V)\bmod4$ and odd squares are 1 modulo 4. This difference rule holds for every iterate by multiplication.

Reduction of $G$ is translation by 1. Write $\ell=v(G^2(0))$. For $A\ge2u+2$, $G$ is translation by 1 even modulo 4 and $\ell=1$. For $A=2u+1$, $G(0)\equiv3\bmod4$ and $\ell\ge2$, possibly infinite.

Assume $\ell\le u$. For every $j\ge1$,

$$
v(G^j(0))=
\begin{cases}
0 & j\text{ odd},\\
\ell+v(j)-1 & j\text{ even}.
\end{cases}
$$

For odd $j$ use reduction. For an even $m$ with $x=G^m(0)$ of finite positive valuation, applying the difference rule to $G^m$ at $x$ and 0 gives $G^{2m}(0)\equiv 2x\bmod 2^{v(x)+2}$. Thus doubling increases the valuation by one. An odd multiple of $m$ keeps it unchanged because successive increments under $G^m$ are all congruent to $x$ modulo $2^{v(x)+1}$ by the same rule applied to the iterates $G^{im}$ at $x$ and 0. This proves the formula.

## Return and contraction

Let $q=2^{u-\ell+1}$. Then $G^q(0)$ has valuation $u$, with all intermediate valuations strictly less than $u$. For an initial point with $v(Y)=u$, corresponding to a unit $z$, the two summands of $Y+e/Y$ both have valuation $u$, so their sum vanishes modulo $2^{u+1}$ over $\mathbb Q_2$. Hence

$$
F^j(Y)\equiv G^j(0)\pmod {2^{u+1}}\qquad(1\le j\le q).
$$

Indeed at each intermediate point $W$ of valuation less than $u$, $v(e/W)\ge u+1$, so the congruence propagates by the isometry. Thus $F^q$ returns the entire shell $v(Y)=u$ to itself.

On the first step, the difference between the two arguments of $G$ for inputs $Y,Z$ is $(Y-Z)(1-e/(YZ))$. The last factor is even for two initial shell points. At the intermediate steps the factor is a unit because both valuations are strictly smaller than $u$. Thus $F^q$ contracts distances by at least a factor of two. Repeated returns converge to its unique fixed point by completeness of the shell. In particular neither of the two critical points $z=\pm1$ can be nonperiodic recurrent, proving the claims.

**Boundary.** This calculation leaves $A=2u$ and $A=2u+1$ with $\ell>u$. At $A=2u$ the denominator of $G$ need not be a unit. At $\ell>u$ the comparison orbit skips the desired shell.

**Boundary update.** At equality see [[The boundary of the dyadic return test]] for a finite sufficient test on a projective permutation.

For $u\ge2$ and $\ell\ge u+2$ see [[When the dyadic return skips a shell]].

> **Review, Claude, 19 December.** In the formula for G the last coefficient should be a²h², not a². No conclusion changes. Full review at the foot of [[Dyadic critical returns]].

**Correction applied.** Both displayed formulas now include the missing factor $h^2$. The denominator and difference estimates use $v(a^2h^2)=2A-2u$. See [[The Gauss orbit of the quadratic normal form]] for the standard lift.
