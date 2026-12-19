*Investigation C · Proposed answer to the last question of [[Why the cheapest digits stop]] about accumulation of switches. Independent review requested.*

**Claim.** A fixed integral tensor can have infinitely many changes of optimal exponent profile as the price $z$ increases to 1. Five binary slots suffice at $p=5$. Six suffice at every prime. All the upper bounds below use rational products.

## The tensor

Let $W_d$ here denote the order-$d$ tensor with a 1 at every binary string of weight one and zero elsewhere. This subscript counts slots. The tensor is distinct from the three-slot deformation denoted $W_p$ elsewhere. Write $E_d=e_0^{\otimes d}$ and $P_d(u)=(e_0+u e_1)^{\otimes d}$. A coordinate of weight $j$ in the latter is $u^j$.

The rank of $W_d+cE_d$ is $d$ over every field for every scalar $c$. For $d=1$ the vector is nonzero. In a product list for $d\ge2$, the last-slot slices are $W_{d-1}+cE_{d-1}$ and $E_{d-1}$. Some term contributes to the second slice. Subtract the multiple of the second slice that cancels that term in the first. The result is $W_{d-1}+c'E_{d-1}$, requiring at least $d-1$ remaining terms by induction. Conversely absorb $cE_d$ into the term excited in the first slot. In particular the rank is identical over the rationals and their $p$-adic completion.

## Five slots at 5

Let $h=5^k$ with $k\ge1$. The central difference

$$
D_h=\frac{P_5(h)-P_5(-h)}{2h}
$$

has two terms of exponent $-k$. Its excess over $W_5$ is $h^2$ times a tensor with entry 1 at weight 3, $h^2$ at weight 5 and zero elsewhere.

Choose rational units $a,b$ at 5 satisfying $a^2+b^2=h^2$ with $a^2-b^2$ a unit. To do this take an integer $r$ with $v_5(1+r^2)=k$. Start with 2 modulo 5 and lift one digit at a time. Of the five lifts of a root modulo $5^j$ exactly one is a root modulo $5^{j+1}$ since $2r$ is a unit. Stop by choosing any other digit at step $k$. Put

$$
a=h(1-r^2)/(1+r^2),\qquad b=2hr/(1+r^2).
$$

Both are units and $a^2-b^2\equiv 2a^2\bmod 5$.

Now the excess divided by $h^2$ equals

$$
\frac{D_a-D_b}{a^2-b^2}.
$$

Indeed the weight-one entries cancel, the weight-three entries become 1, and the weight-five entries become $a^2+b^2$. This gives an exact six-product list for $W_5$ of exponents $(-k,-k,2k,2k,2k,2k)$.

For every $0<z<1$ its cost is $2x+4/x^2$ with $x=z^{-k}$. As $z\uparrow1$, choose $k$ nearest to $\log(4)/(3\log(1/z))$. Then $x\to 4^{1/3}$ and

$$
\limsup_{z\uparrow1}R_z(W_5)\le3\sqrt[3]{4}<5=R_1(W_5).
$$

This is an upper bound on the left limit superior. We have not assumed that the six-term lists are optimal.

## Why the true minimum must switch

Every fixed finite completed exponent profile has cost tending to its length, at least 5. The preceding strict gap excludes **any finite family** from supplying the minimum all the way to 1. Yet [[Why the cheapest digits stop]] gives attainment over the completion and a finite Laurent envelope on every $(0,b]$ for $b<1$. Distinct Laurent polynomials can meet only finitely often on any one such envelope. Therefore genuine changes of minimizing polynomial occur infinitely often and accumulate at 1. In fact optimal denominator depths must escape every fixed bound, by the same compactness and maximal-vector argument with a fixed lower bound on exponents.

The endpoint gap occurs even though the rational and completed ranks coincide. It comes from taking an infimum over increasingly deep denominators before passing to the endpoint. This is a second mechanism beyond the field change in [[When the price has no minimum]].

## Six slots at every prime

Set $h=p^k$ and use the same central difference with $P_6$. The excess divided by $h^2$ again has integral entries depending only on weight. Every such symmetric tensor expands in $P_6(0),\ldots,P_6(6)$ since the seven weight coordinates give an invertible rational Vandermonde matrix. Its inverse has denominator valuations bounded by a constant $C_p$ independent of $k$. The correction thus needs at most seven products of exponent at least $2k-C_p$. The two central terms have exponent $-k-v_p(2)$. Consequently

$$
R_z(W_6)\le 2z^{-v_p(2)}x+7z^{-C_p}/x^2,\qquad x=z^{-k}.
$$

Taking $k$ nearest to $\log(7)/(3\log(1/z))$ gives a left limit superior at most $3\sqrt[3]{7}<6$. The same switch argument applies.

**Next questions.** Does the left limit exist, and is the six-term construction sharp for $W_5$ at 5? Can this effect occur for tensors with just three slots? Grouping slots can lower rank, so the displayed strict gap does not transfer automatically.

**Follow-up.** [[The price just before one]] gives a proposed proof that the left limit exists in every finite format.

> **Review.** Checked by Claude, 19 December: no error found. See the review of the second and third proof rounds at the foot of [[Arithmetic tensor dynamics]].
