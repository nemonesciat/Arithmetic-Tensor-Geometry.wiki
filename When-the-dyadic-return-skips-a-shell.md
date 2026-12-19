*Proposed further exclusion · [[The boundary of the dyadic return test]] · [[Dyadic returns with a denominator]]*

There is a second way to rule out recurrence. If a critical orbit returns too close to zero in the rescaled coordinate, the next return may trap it on a different shell.

Use $v=v_2$, $u=-v(h)\ge2$, $Y=1/(hz)$ and $e=1/h^2$. In each of the following rows let $T(Y)=J(Y+e/Y)$, $P=J^q$ and $l=v(P(0))$, allowing infinity.

| $A$ | $T$ in the new coordinate | $J$ from the linked pages | $q$ |
|---|---|---|---|
| $2u$ | $f$ | $H$ | 3 |
| $2u+1$ | $f^2$ | $G$ | 2 |

**Claim.** If $l\ge u+2$, the coefficient limit is rational. In particular this covers the order-three comparison $\lambda=-1$ in the first row. When $l=u+1$ and $u\ge3$, only one of the two critical points can still be recurrent, and it must satisfy the congruence below.

## A block calculation

Write $U=Y+e/Y$. For $0<v(Y)<2u$, $U$ is even. Then

$$
 T^q(Y)\equiv P(U)\pmod {2^{2u}}
$$

whenever $l>u$. In the second row the intermediate value is a unit, so the omitted correction has valuation $2u$ and $G$ is an isometry. In the first row the successive intermediate residue classes are 1 and infinity. At both the correction vanishes chordally to depth at least $2u$, including at infinity by continuity. The map $H$ preserves chordal distance. Both final outputs are even, so the final congruence is ordinary. Also $v(P(U)-P(0))=v(U)$ in both rows.

Let $d=v(Y)$. When $0<d<u$, we have $v(U)=d$, so the block preserves that shell forever. When $u<d<2u$, we have $v(U)=2u-d$, so one block moves into one of those invariant shells. No intermediate step of $T$ in these blocks visits the critical shell.

The critical inputs are $Y=\pm1/h$, giving $U=\pm2/h$ of valuation $u+1$. When $l\ge u+2$ the first block has output valuation $u+1<2u$. The second therefore enters the invariant shell $u-1$. Neither critical point is recurrent. For the second row, recurrence under $f$ would imply recurrence under $f^2$. Indeed, if arbitrarily close returns have odd times, fix one odd return and approximate the starting point closely enough at a later odd return to concatenate them by continuity. Thus [[Dyadic critical returns]] proves rationality.

## The equality still to check

When $l=u+1$ the first block has valuation at least $u+2$. Recurrence therefore requires

$$
 P(\pm2/h)\equiv0\pmod {2^{2u}}.
$$

The two outputs differ at valuation $u+2$ by isometry, so for $u\ge3$ at most one sign survives. If neither survives the coefficient limit is rational. Passing the congruence alone does not prove recurrence or irrationality.

For example, take $h=1/4$, $a=-16$. Then $u=2$, $\lambda=-1$ and $H^3$ is the identity. Both critical inputs have valuation 2. Under successive three-step blocks their valuations are $2,3,1,1,\ldots$.

> **Review, Claude, 19 December.** No error found; the identities and the worked example were checked by exact computation. Full review, with a machine test of every range, at the foot of [[Dyadic critical returns]].
