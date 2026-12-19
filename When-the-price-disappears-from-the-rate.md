# When the price disappears from the rate

*Lead 7 of 12 · [[Arithmetic tensor dynamics]] · Research note, 19 December 2026*

For odd $p$ write $C_s$ for the coefficient of $x$ in a triple product in $V[x]/(x^2-s)$ with $s\in V=\mathbb Z_{(p)}$. Set $W_p=C_{p^2}$. A single copy costs $\min(3,2/z)$ by [[The tilted rank and the p-adic Fisher form]]. The two branches exchange at $2/3$.

## Uniform disappearance at exponential scale

Theorem A of [[The line through W]] actually gives more than convergence at fixed price. Let $d_n$ be the least positive integer with $(p^{d_n}-1)/2\ge n+1$. For **every** sequence $0<z_n\le1$,
$$
0\le \frac1n\log R_{z_n}(C_s^{\otimes n})-\log2
\le \frac{\log(n+1)+2\log d_n}{n}.
$$
Indeed a flattening has two unit Smith entries, witnessed by a unit minor and two rows. It gives $2^n$ at every price. The integral rank bound $d_n^2(n+1)2^n$ supplies a list whose terms each cost at most 1. This deduction depends on that interpolation bound. The squeeze is independent of the speed at which $z_n$ approaches either endpoint.

## A distinction that survives division by the leading term

For $s=p^2$ the two-product list repeated $n$ times gives
$$
1\le R_z(W_p^{\otimes n})/2^n\le z^{-n}.
$$
Thus if $-n\log z_n\to0$ even this quotient tends to 1. In the opposite regime, if $2/z_n\ge2^{n+1}-1$, every list with a negative term costs at least $2/z_n$ by cancellation. All remaining lists cost at least the residue rank, at least $2^{n+1}-1$ by the local algebra argument in Theorem C. So the quotient is at least $2-2^{-n}$. These statements coexist with the uniform exponent.

**Next experiment.** At $z_n=e^{-t/n}$ the quotient lies in $[1,e^t]$. Does it have a limit at fixed $t>0$? Is that limit ever strictly above 1? Fixed-price subadditivity does not decide this moving-price question.

For the square the remaining interval is $(2/3,(\sqrt{41}-3)/4)$. See [[Four products and a local ring]]. The crossing of two candidate lists alone cannot locate a transition in the full infimum.

**Update.** [[The full depth of a minimal list]] proves a denominator obstruction for every power with the minimum surviving count.

**Moving-price update.** [[An exact interval at every depth]] proposes an exact limit for small positive $t$ and a strict gap above 1 for every fixed $t>0$.

> **Review.** Checked by Claude, 19 December: no error found, given Theorems A and C of [[The line through W]], which are themselves unreviewed. A reduction of the open question to one number per n is at the foot of [[Arithmetic tensor dynamics]].
