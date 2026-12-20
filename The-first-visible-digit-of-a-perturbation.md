# The first visible digit of a perturbation

*[[Generation evolution and observation]] · Volume III · Research draft for review*

**When can an observation first distinguish a rational rate from a transcendental one?** Here is an exact example with an arbitrarily long common prefix. The observer sees only the minimum dyadic coefficient valuation at a chosen depth, optionally capped. The observer cannot read individual variables or input labels.

## A promise problem

Use the 171 retained labels, the class indices and the maps $F=2J$ and $K$ of [[Which refinements preserve transcendence]]. Fix integers $b\ge4$ and $0\le m<b$. Compare two polynomial initial states.

- The baseline has class values $(X,2^bY,2Z)$.
- In the perturbed state replace the first class at position $j$ by $X+2^m U_{j\bmod 19}$ with nineteen new independent variables. Leave the other two classes unchanged.

For the baseline the normalized $F$-rate is Liouville by the countdown in [[Which numbers can one smooth cubic produce]]. Indeed its initial differences are $(0,b,1)$ and the phase parameter grows from $b\ge4$. For the perturbed state the rate is **exactly $2-2^{-m}$**.

Write $a_n$ for the uncapped content of the depth-$n$ state.

| Depth | Baseline | Perturbed |
|---|---|---|
| $0\le n\le m$ | $2^{n+1}-2$ | $2^{n+1}-2$ |
| $n=m+1$ | $2^{m+2}-2$ | $2^{m+2}-3$ |

Hence the first separating depth is $m+1$. For a cap returning $\min(h,a_n)$, the least usable cap at **any** depth is $2^{m+2}-2$. With a smaller cap both records saturate together from the separating depth onward, since content cannot decrease here. With that cap one suitably placed query suffices. This measures precision in valuation units, not the number of bits to encode the answer.

## Proof of the common prefix

Work first with $J$ and put $W_n=2^n-1$. The baseline recurrence gives minimum $W_n$ through depth $b$. Indeed its gaps $(0,b,1)$ count down with the first coordinate minimal until the second reaches zero. At every depth less than $b$ the other two class minima exceed $W_n$.

Through depth $m$ the difference between the two $J$ states is divisible by $2^{W_n+m-n}$. At depth zero this is the input condition. In a difference of quadratic products, one factor is a difference and the other has content at least $W_n$. The next bound is $2W_n+m-n=W_{n+1}+m-(n+1)$. This proves the lower bound for the perturbed minimum. Setting the new variables to zero gives the reverse bound.

## Proof that the difference persists

For an upper bound on content specialize $X=1$, $Y=Z=0$. Then only $K$ acts. Normalize its depth-$n$ state by dividing by $2^{W_n}$ for $n\le m$. The baseline becomes the constant vector one. Write the perturbed normalized vector as $1+2^{m-n}V_n$ with $V_0=U$. Expanding exactly for $n<m$ gives

$$
V_{n+1}=LV_n+2^{m-n}K(V_n),\qquad
(Lu)_j=u_{j+28}+u_{j+52}+u_{j+34}+u_{j+43}.
$$

Thus $V_m=L^m U$ modulo two. Choose a primitive nineteenth root $\zeta$ over the binary field and substitute $U_j=T\zeta^j$ with $T$ still an indeterminate. The multiplier of $L$ is

$$
\lambda=\zeta^{28}+\zeta^{52}+\zeta^{34}+\zeta^{43}.
$$

This is nonzero. After dividing by $\zeta^{28}$ the polynomial is $1+t^6+t^{15}+t^5$ at $t=\zeta$. Its degree is below 18, the degree of a primitive nineteenth root over the binary field, since two has order 18 modulo 19.

At depth $m$ the normalized state reduces to $1+T\lambda^m\zeta^j$. In every subsequent $K$ iterate the top power of $T$ survives by the geometric progression calculation on the companion page. Hence the $J$-content at depth $m+k$ is exactly $2^k W_m$. The lower bound follows by homogeneity from depth $m$ and the specialization proves the upper bound. Restoring the scalar gives

$$
a_{m+k}=2^{m+k}-1+2^k(2^m-1).
$$

This proves both the limit and the first discrepancy. It includes $m=0$.

**Extension through switches.** [[Paper X Arithmetic instability under a fixed cyclic mask]] fixes $b$ once and for all. Count one digit at each unique minimum and pause at ties. The next unique minimum after the perturbation has consumed its available digits gives the first discrepancy.

[Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/checks.py) · [[The geometry of learning tensor properties]] · [[A language for observations]]
