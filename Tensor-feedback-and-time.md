# Tensor feedback and time

*[[Paper XII Comparing tensor powers under embeddings that preserve iteration]] · Section 8 · [[The cost of a feedback catalyst]]*

A tensor sends inputs somewhere. Feedback specifies how that destination becomes a new starting point. Write $T$ for a symmetric bilinear map from two copies of $V$ to $W$, and $R$ for a linear return map from $W$ to $V$.

$$
F_{T,R}(x)=RT(x,x),\qquad x_{j+1}=F_{T,R}(x_j).
$$

Changing coordinates on $V$ by $U$ and on $W$ by $D$ takes the pair to $DT(U^{-1},U^{-1})$ and $URD^{-1}$. The two occurrences of $D$ cancel. If the return map stays fixed while the output changes, they need not cancel. That is how [[The dyadic output orbit and its distributions]] produces four growth laws from a single open tensor.

## Four ways to use a rule

| Symbol | What is repeated | Example at two |
|---|---|---|
| $F^{\circ n}$ | Time steps | $F(F(x))$ |
| $F^{\otimes n}$ | Tensor factors of the polarized product | $F(x)\otimes F(y)$ on $x\otimes y$, also defined on coupled inputs |
| $F^{\oplus n}$ | Separate copies | $(F(x),F(y))$ |
| $F_t$ | A chosen continuous interpolation | $F_{1/2}\circ F_{1/2}=F_1$ if it exists |

## When does the tensor act on itself?

There are three levels. First hold the rule fixed and iterate the state. Next follow the tensor describing the whole computation. Start with $S_0$ the identity and form

$$
S_{n+1}=\mathrm{Sym}\big(RT(S_n,S_n)\big).
$$

Here symmetrization averages over the input slots. The same tensor joins two copies of the preceding tree. The resulting $2^n$-linear map evaluated on repeated copies of $x$ gives $F^{\circ n}(x)$. The arity changes, so this recurrence moves between tensor spaces.

Finally let the interaction itself evolve. A model needs a specified update $\Phi$.

$$
(x_{j+1},T_{j+1})=(RT_j(x_j,x_j),\Phi(T_j,x_j)).
$$

For example if $V=W$ and $R$ is identity, set $T_{j+1}(u,v)=T_j(x_j,T_j(u,v))$. A symmetric bilinear rule stays symmetric bilinear. In one dimension $T_j(u,v)=a_j uv$ gives $a_{j+1}=a_j^2x_j$ and $x_{j+1}=a_j x_j^2$. For positive data $a_j/x_j$ stays constant while $a_jx_j$ is cubed each step. This is a simple example of a changing law with a conserved quantity. The fixed-product comparison theorem does not automatically extend to it.

## A scale law without a fractional iterate

For a regular quadratic over the p-adics let $c$ be the least coordinate valuation. The normalized height is

$$
h(x)=\lim_{n\to\infty}2^{-n}c(F^{\circ n}(x)).
$$

The correction $c(F(x))-2c(x)$ is bounded on primitive starts by compactness and unchanged by rescaling. Successive differences of the normalized sequence therefore have a summable geometric bound. Shifting the limit gives $h(F(x))=2h(x)$. Scaling the start adds an integer to $h$, so the fractional part on projective space follows the doubling map. In binary this drops the first digit using the terminating convention at dyadic points. The observation has a precise time evolution even when it forgets most of the state.

For squaring on positive reals, $F_t(x)=x^{2^t}$ is a continuous flow with velocity $(\log 2)x\log x$. Half a step raises $x$ to $\sqrt 2$. A homogeneous polynomial half-step for a nonzero quadratic would require an integer degree $d$ with $d^2=2$. That excludes such a polynomial root. It leaves other domains and other function classes to investigate.

## A higher-dimensional conservation law

For this changing rule define $L_j=T_j(x_j,-)$ and combine the state and tensor into one linear map on the scalar line plus the symmetric square.

$$
M_j(s,q)=s x_j+T_j(q),\qquad M_{j+1}=L_j M_j.
$$

Every relation in the kernel persists. In particular a pair with $T_j(u,v)=x_j$ is still a solution at the next time. The whole kernel stays fixed exactly when $L_j$ is injective on the image of $M_j$. Otherwise rank falls, so there are at most $\dim V$ strict increases of this kernel over the entire trajectory. The kernel classifies the combined map up to an invertible output change with inputs fixed, by extending the induced isomorphism of images. This is a coordinate-independent version of the scalar ratio information.

[[Paper XIII Changing interactions]] resolves both questions for one integral interaction. The first rank loss can be arbitrarily late, and the local lattice index can have transcendental growth with a fixed kernel. See [[Changing tensors and attractors]] for stability and the role of scale.
