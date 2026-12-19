# What a growth exponent misses

*Lead 6 of 12 · [[Arithmetic tensor dynamics]] · Research note, 19 December 2026*

Suppose $C$ is positive, finite and submultiplicative for the tensor product in use. With $a_n=\log C(T^{\otimes n})$ we have $a_{n+m}\le a_n+a_m$. Thus
$$
\lambda=\lim a_n/n=\inf_{k\ge1}a_k/k.
$$
Indeed divide $n=qk+r$ at fixed $k$. The remainder contributes at most a fixed constant to $q a_k$, taking zero for the empty remainder. Divide by $n$, take the upper limit and then the infimum. The reverse bound is immediate. The value can be $-\infty$ without a lower bound.

For rational tilted rank at a fixed $0<z\le1$ tensor two finite lists and take infima. A nonzero entry of valuation $v$ forces a term of exponent at most $nv$ in the power, giving $R_z\ge z^{nv}$. Thus the logarithmic limit is finite for nonzero tensors.

## What the proof does not buy

On the powers of one fixed matrix of size at least two define an artificial cost $C_n=2^n\exp(\sqrt n)$. This is submultiplicative since $\sqrt{n+m}\le\sqrt n+\sqrt m$. Its rate is 2 but its quotient by $2^n$ grows faster than every polynomial. Even bounded corrections need not converge. The alternative $C_n=2^n 2^{n\bmod2}$ is submultiplicative and has two distinct subsequential quotients.

These examples isolate the logical gap. They make no claim that tensor rank itself follows either model. To prove a constant or a power correction one needs additional structure, as in [[The constant beyond the rate]].

**A concrete research target.** For $W_p$ and fixed $z$ below 1, does $R_z(W_p^{\otimes n})/2^n$ stay bounded? [[When the price disappears from the rate]] gives a polynomial upper bound and explains why the exponent alone cannot decide this. A proof along one subsequence would still need a way to control the intervening powers.
