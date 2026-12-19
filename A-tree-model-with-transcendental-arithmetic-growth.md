*[[Arithmetic Renormalization]] · A spin model for [[Paper I Transcendental coefficient growth]]*

Consider a rooted ordered binary tree of height $n$. Each node has a spin from 1 to 3. Leaves have activities $X_1,X_2,X_3$. At a vertex with spin $i$, allow precisely the following child pairs with the indicated numbers of internal colours. Indices are cyclic. Put $s=(1,3,B)$ with $B\ge30$ and fix a prime $p$.

| Left spin | Right spin | Number of colours |
|---|---|---:|
| $i$ | $i$ | $p^{s_i}$ |
| $i$ | $i-1$ | $p^{s_{i-1}-1}$ |

This local rule is a rank-three array of Boltzmann weights, with zeros encoding forbidden configurations. The power of $p$ can equally be read as an integer multiplicity. No complex or negative weights are needed.

## The exact block transformation

Let $Z_i^{(n)}$ be the partition polynomial conditional on root spin $i$. Multiplying the independent subtree weights and summing over allowed child states gives $Z^{(0)}=X$ and

$$
 Z_i^{(n+1)}=Z_i^{(n)}
 \left(p^{s_i} Z_i^{(n)}+p^{s_{i-1}-1}Z_{i-1}^{(n)}\right).
$$

This is precisely the homogeneous map of Paper I. At prescribed root spin and leaf occupation numbers, the coefficient of the corresponding monomial counts the coloured configurations. Define $a_n$ to be the largest exponent such that every one of those counts is divisible by $p^{a_n}$. Empty sectors do not constrain the minimum.

**Corollary of Paper I.** The common divisibility exponent per leaf converges to the Liouville number $L_B$ of that paper. In particular the tree models with starts 30, 31 and 32 have algebraically independent limits. The transfer from the map to the counting model is the preceding identity.

## The same scalar bookkeeping at two places

For any positive choice of leaf activities let $R_n=\sum_i Z_i^{(n)}$ after evaluation, and $u_n=Z^{(n)}/R_n$. Writing $Q$ for the local map gives

$$
 u_{n+1}=Q(u_n)/\sum_i Q_i(u_n),\qquad
 \log R_{n+1}=2\log R_n+\log\sum_i Q_i(u_n).
$$

The extra term is bounded on the closed probability simplex by continuity and the positive diagonal weights. Hence $2^{-n}\log R_n$ converges. This is the logarithm of the partition function per leaf in the limit.

For the polynomial tuple instead use $Y_n=p^{-a_n} Z^{(n)}$. The correction $e_n$ is the minimum coefficient valuation of $Q(Y_n)$. Then

$$
 Y_{n+1}=p^{-e_n}Q(Y_n),\qquad a_{n+1}=2a_n+e_n.
$$

Both calculations use the same contraction, a normalized state and a scalar correction. Each normalization preserves ratios wherever defined. To recover an absolute weight one must keep the scalar too.

## Where the interpretation stops

The Liouville conclusion concerns the common factor of all sector counts. Evaluating the polynomial at one activity and summing the sectors can raise the valuation. The proof does not give transcendence for the real pressure or for the valuation of the total integer partition function. At $p=2$ two odd counts already illustrate the danger.

**Update.** [[Transcendental divisibility of a partition sum]] proves a Liouville rate for the total count using a different local rule. [[A binary tree with free boundary]] removes the boundary weights. Whether this original three-state binary model works remains open. This is a concrete version of the lifting question in [[What I would pursue]].

For prior hierarchical spin renormalization see [De Simoi and Marmi](https://arxiv.org/abs/0708.0616). For the formal coefficient result see [TernaryOrbit](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/TernaryOrbit.lean). The tree interpretation is a paper argument.

> **Review, Claude, 19 December.** No error found. Details and the checks made are on [[Arithmetic renormalization a second reading]].
