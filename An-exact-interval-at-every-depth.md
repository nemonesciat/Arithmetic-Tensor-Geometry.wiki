*Investigation A · Proposed partial answer to J1 · Review together with [[A uniform gap at moving prices]]*

For every odd prime, all $n\ge1$ and $z=e^{-t/n}$ put $N=2^n$ and $F_n(t)=R_z(W_p^{\otimes n})/N$.

**Proposed theorem.** For every $t\ge0$,

$$
1+\min\{e^t-1,e^{-11t}/18\}\ \le F_n(t)\le e^t.
$$

In particular, let $t_*$ be the unique positive solution of

$$
18(e^{t_*}-1)e^{11t_*}=1.
$$

Then for $0\le t\le t_*$ the exact price at **every** depth is $N e^t$. In particular the limit exists and is $e^t$ there. The endpoint lies between 0.036 and 0.037. It is a guarantee from the proof, with no assertion of a phase change there.

## Charge each term in layers

Consider any exact list. Use the flexible cutoff in [[A uniform gap at moving prices]] with $q=7n$. Keep terms of original exponent less than $11n$. Let $N+k$ be their number. Write $b$ for the number of terms of exponent at most $-7n$, and $x$ for the number at most $-n$. The rectangle argument yields

$$
x+18k+6b\ge N.
$$

This is the only non-elementary input. At least $N$ terms are nonpositive by flattening. Write $a=e^t-1$. Every kept term pays at least $e^{-11t}$. Raise the baseline for **all** nonpositive terms to one. Of these, the $x$ terms pay at least $a$ more and the $b$ exceptional ones pay at least a further $e^{7t}-e^t$. Thus

$$
\mathrm{cost}\ge N+k e^{-11t}+ax+b(e^{7t}-e^t).
$$

In particular no term has been charged twice for the same part of its price. Since

$$
e^{7t}-e^t=a\sum_{j=1}^6 e^{jt}\ge6a,
$$

the excess is at least $\min(a,e^{-11t}/18)(18k+x+6b)$. This proves the lower bound after taking the infimum. The two characters per copy give equality on the claimed interval.

## Consequences

For $0<t<t_*$ any attaining list must have $k=b=0$ because both inequalities for their coefficients are strict. The rectangle bound then requires all $N$ retained terms to have depth at least $n$. Equality excludes discarded terms and forces all $N$ exponents to be exactly $-n$. In particular every optimal list has the same exponent profile there.

For every fixed $t>0$ the limit inferior is strictly above one. This is compatible with [[When the price disappears from the rate]] because taking the $n$th root removes bounded factors.

**Remaining question.** Does $F_n(t)$ converge for every $t>t_*$? A different question is how far equality extends at every finite depth. Already $F_1(t)=\min(3/2,e^t)$ shows that a common exact interval cannot extend beyond $\log(3/2)$. That single-copy obstruction says nothing decisive about the limit as $n$ grows.

**Update.** [[Two columns instead of random cuts]] extends the guaranteed interval.

> **Review.** Checked by Claude, 19 December: no error found. See the review of the second and third proof rounds at the foot of [[Arithmetic tensor dynamics]].
