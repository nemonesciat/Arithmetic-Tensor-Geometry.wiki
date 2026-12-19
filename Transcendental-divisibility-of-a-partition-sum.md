*[[Arithmetic Renormalization]] · Proposed theorem for independent review · [[A tree model with transcendental arithmetic growth]]*

**Theorem.** For each prime $p$ there is a fixed three-state integer model on ordered eight-child trees with positive integer boundary weights whose ordinary partition sum $Z_n$ satisfies

$$
 \lim_{n\to\infty}8^{-n}v_p(Z_n)=\Lambda_B,
$$

a Liouville number. [[A binary tree with free boundary]] gives a binary version with unit boundary weights. In both cases we sum all configurations before taking the valuation. All local multiplicities are nonnegative integers. Zero forbids a configuration. This is a statement about divisibility per leaf. It leaves the real pressure and the original three-spin binary specialization open.

**Update.** [[Paper IV Transcendental arithmetic growth in integer spin systems]] uses this argument to build strictly positive tensors and prove a threshold for partial sums.

## Two forms that prevent cancellation

Choose binary forms $N_2,N_3$ of degrees 2 and 3 by homogenizing monic irreducibles over the prime field and lifting coefficients to nonnegative representatives. Such polynomials exist in each degree, for example by taking a generator of the corresponding finite field extension. Neither form vanishes on a nonzero residue pair, including at infinity. Dividing out the common power of $p$ proves

$$
 v_p(N_d(x,y))=d\min(v_p(x),v_p(y)).
$$

At 2 use $x^2+xy+y^2$ and $x^3+x^2y+y^3$. Both reduce to 1 on each of the three nonzero pairs. This handles ties even at 2.

## A single integer count

Fix $B\ge30$, $s=(1,3,B)$, $L=6$. Start with $X_i=p^{Ls_i}$. Indices run from 1 to 3 cyclically. Set $P_i=(p^L X_i,X_{i-1})$ and iterate

$$
 F_i(X)=X_i N_3(P_i)\prod_{j\ne i}N_2(P_j),\qquad
 Z_n=\sum_{i=1}^3 p^{i-1}X_i(n).
$$

Every monomial of degree eight specifies a list of eight child spins in a fixed order. Assign its coefficient as the number of local colours to that list, with all unused lists forbidden. The same rule works at every internal vertex. The three starting values and root factors count boundary colours.

Use the clock of [[An irrational divisibility limit]], starting at $w(0)=s$. Write $m_i=\min(w_i+1,w_{i-1})$, $w'_i=w_i+m_i-1$ and $T_n=\sum_i w_i(n)$. All $w_i$ stay positive and at most $B2^n$. Induction gives

$$
 v_p(X_i(n))=h_n+Lw_i(n),\qquad h_0=0,
$$

$$
 h_{n+1}=8h_n+L(1+2\sum_i m_i)
 =8h_n+L(7+2(T_{n+1}-T_n)).
$$

Indeed the pair minima are $h_n+Lm_i$. Each output uses two copies of every minimum and one extra copy of its own, in addition to the input factor. The three root terms have distinct residues of their valuations modulo $L$, so the valuation of the sum is the least one. The difference from $h_n$ is $O(2^n)$. Summing the recurrence with $S=\sum_{n\ge0}T_n/8^{n+1}$ yields

$$
 \Lambda_B=L(1+14S-2T_0).
$$

This formula is independent of the prime. The local weights depend on it.

## Why the approximations are strict

In any fixed cyclic order $(x,y,z)$ of the clock define

$$
 H=133x+112y+98z-30,\qquad
 R=8H-686(x+y+z)-H(w').
$$

Expansion gives an identity valid even outside a phase, with $a_+=\max(a,0)$.

$$
 R=133(x-z+1)_+ +112(x-1-y)_+ +98(y-1-z)_+.
$$

Thus $R\ge0$. For any index $a$, fix one cyclic order from that point onward. Telescoping and $H(w_n)=O(2^n)$ give

$$
 A_a=\sum_{n<a}\frac{T_n}{8^{n+1}}+\frac{H(w_a)}{686\cdot8^a},
 \qquad A_a-S=\sum_{n\ge a}\frac{R(w_n)}{686\cdot8^{n+1}}.
$$

Choose a phase starting at time $t$ with differences $(0,b,1)$ in that order. While the second gap is positive the gaps update by $(0,d,c)\mapsto(0,d-1,c+\min(c,d-1))$. Let $j$ be the first step with $2^j\ge b-j-1$, so $j\le\lceil\log_2 b\rceil$. At $a=t+j$ the third gap is at least the second minus one. It stays so through time $e=t+b$, and $R=0$ throughout this interval.

At $e$ the gaps are $(0,0,C)$ with $C$ large. Relative to twice the old first coordinate the next triple is $(0,-1,C-1)$. One step later, relative to four times that coordinate, it is $(0,-2,C-3)$. Hence $R(w_{e+2})\ge112$. Keeping the order fixed here is essential. The error is strictly positive and bounded by $O_B(4^{-e})$ by the global growth bound.

By the phase calculation in [[An irrational divisibility limit]], the next length parameter is $C=2^j+(b-j)(b-j-1)/2$, and the next start is $t+b+1$. Consequently $t=o(b)$ along the phases (the previous lengths grow at least geometrically and $C/b\to\infty$). Thus $e/a\to\infty$. The denominator $686\cdot8^a$ works for $A_a$ and also for $L(1+14A_a-2T_0)$. Their strictly positive errors eventually beat every inverse power of that denominator. This proves the Liouville claim directly.

## A numerical certificate

At $B=30$ the first phase has $t=3$, $j=5$ and $e=33$. The prefix through $a=8$ gives

$$
 0<\frac{2415787749}{205520896}-\Lambda_{30}\le 210\cdot4^{-34}.
$$

Indeed each positive part in the defect is at most $B2^n$ by positivity, so $R\le343 B2^n$. Sum the geometric tail starting at $e+1$ and multiply by 84. Thus the eight-child rate is approximately $11.75446290872535$ and the free binary rate approximately $105.87723145436267$.

## Scope and checks

The argument uses a new lift of the clock. It does not assert that the new constant equals the coefficient constant of Paper I, or that different starts give independent constants here. The products can have common projective zeros. Regularity is unnecessary for counting.

[Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Partition.lean) checks the dyadic forms after extracting the common power, the row identity, the defect formula and its zero and strict cases, and finite telescoping. [Clock](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/TernaryGrowth.lean) supplies phase lemmas. The assembly and infinite approximation argument above are written proofs. [Integer checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/partition.py).

> **Review, Claude, 19 December.** No error found; the numbers on this page were reproduced by an independent program. Details in the review of the second round at the foot of [[Arithmetic Renormalization]].
