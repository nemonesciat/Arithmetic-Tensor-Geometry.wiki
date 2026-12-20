# Group tensors in the asymptotic spectrum

*[[Finite groups as tensors]] · Research note 4 · 19 December 2026*

A marked growth histogram determines a basis-independent asymptotic invariant for every finite abelian group in characteristic $p$. This page gives the deduction from existing matching results. We make no priority claim.

## Over the complex numbers

Let $F$ be a normalized additive, multiplicative spectral point monotone under tensor restriction as in [[Spectral points in ten minutes]]. Complex group multiplication splits into matrix multiplication blocks $M_{d_\rho}$ indexed by irreducibles. This is the setting of [Cohn and Umans](https://arxiv.org/abs/math/0307321).

$$
F(T_G)=\sum_\rho d_\rho^{\alpha_F},\qquad
\alpha_F=\log_2 F(M_2).
$$

Indeed $M_a\otimes M_b$ is $M_{ab}$ and smaller matrices restrict from larger ones. Bracket $d^n$ by consecutive powers of two, apply monotonicity and take $n$th roots. All abelian groups of a fixed size give the same value. See [[What a Fourier basis costs]] for the arithmetic qualification.

## Over the algebraic closure of a field of prime order

Write $A=B\times\prod_i C_{q_i}$ with $p$ not dividing $|B|$ and $q_i=p^{a_i}$. Let $Q$ be the largest diagonal size obtainable by linear maps on the three slots, and $\widetilde Q$ its asymptotic rate under tensor powers. Then

$$
\widetilde Q(T_A)=|B|\prod_i\theta(q_i),\qquad
\theta(q)=\min_{0<t\le1}(1+t+\cdots+t^{q-1})t^{-(q-1)/3}.
$$

One prime's histogram suffices when the total number of entries in the histogram is known. Recover the multiplicities by [[The growth spectrum of a group]] and divide the group size by the primary order to obtain $|B|$.

**Lower bound.** Invert output labels so the support is the zero-sum triples. A tri-colored sum-free matching selects three coordinate lists whose only supported triples are matching indices. This restricts the tensor to a diagonal over any field. For $C_q^n$ the constructions of [Kleinberg, Sawin and Speyer](https://arxiv.org/pdf/1607.00047#page=2) with [Pebody's distribution theorem](https://arxiv.org/abs/1608.05740) attain $\theta(q)^{n-o(n)}$. Multiply these restrictions and use the split Fourier diagonal for $B$.

**Upper bound.** In characteristic $p$, each cyclic factor gives the truncated polynomial algebra $k[X]/(X^{q_i})$ with $X=g-1$. Reverse its output indices. In each supported triple the three exponents sum to $q_i-1$. For each $i$ choose a minimizing $t_i$ and give exponent $j$ weight $-j\log t_i$. In $n$ copies at least one of the three indices has total weight at most

$$
D=\frac n3\sum_i -(q_i-1)\log t_i .
$$

The number of such indices in the primary part is at most $e^D$ times the sum of exponentials of negative weights, giving $\prod_i\theta(q_i)^n$. Assign each entry to its first qualifying slot and collect by that slot's index. This covers the tensor by at most $3|B|^n\prod_i\theta(q_i)^n$ slices.

Linear maps preserve slice decompositions. A diagonal of size $r$ needs $r$ slices. Indeed annihilate the first-slot factors of its $a$ first-slot slices by contracting with a vector having at least $r-a$ nonzero entries, obtained by setting free coordinates to one. The resulting matrix has rank at least $r-a$, and every remaining slice contributes rank at most one. Taking roots now proves the upper bound.

## Four labels suffice to see a difference

In characteristic two the answers for $C_4$ and $C_2^2$ are respectively about $3.610719$ and $3.571652$. The gap is rigorous. For $t>0$, $1/t\ge3-9t/4$ by tangency, so $1/t+1+t+t^2\ge231/64$. Its lower bound cubed exceeds $\theta(2)^6=729/16$.

**Open in this investigation.** Do the unitriangular and elementary abelian groups of order 27 still agree under modular asymptotic subrank? The histogram cannot decide this by the abelian proof. Compare [Sawin on nonabelian matchings](https://arxiv.org/abs/1702.00905).
