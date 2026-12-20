# Binary returns in a ternary quadratic

*Paper X · [Section 14](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-x-instability.pdf#page=16) · [[Generated and encoded transcendence]]*

The regular ternary rule $G_i=x_i(2x_i+x_{i-1})$ admits a compact set of numerical dyadic starts carrying arbitrary strings of two different return times. Here the coefficients are fixed. The observable is the minimum valuation of the three numerical outputs, normalized by $2^n$.

## The larger spectrum in draft 4

[Section 17](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-x-instability.pdf#page=21) adds a second chart. The real spectrum contains **every rate in $[2,3]$**. For $h=2,4$ start at $(1,2^h u,2v)$ with odd $u,v$. For either target $(1,2^r a,2b)$ with $r=2,4$ solve backwards.

- From chart 2 take $D=u(1+8u)$ and solve $1+v=4bD$ and $v(v+u)=2^{r-1}aD$. The correction is 2.
- From chart 4 take $E=v(v+4u)$ and solve $1+v=2^{r+2}aE$ and $u(1+32u)=bE$. The correction is 3.

Both Jacobians exchange the coordinates modulo two. Unique lifts realize all four transitions up to cyclic rotation and unit scaling. Every infinite path occurs by compactness. The rate is two plus the binary fraction marking visits to chart 4. Two inverse steps gain at least one digit together, so rational continuations approach every coded start. Open transcendence elsewhere remains unresolved.

See [[Counting distinguishable arithmetic outputs]] for why this forces maximal growth. The original one-chart construction below gives a smaller spectrum.

## Two ways back to the same chart

Start at $(1,4u,2v)$ with $u,v$ odd. Write $D=u(1+8u)$. One step gives

$$
(2(1+v),4D,8v(v+u)).
$$

Choose $j=1$ or $2$ and solve for odd $u,v$ given odd $a,c$ using

$$
1+v=2^j aD,\qquad v(v+u)=2cD.
$$

The Jacobian modulo two exchanges the two coordinates. Thus the odd solution lifts uniquely one digit at a time. An extra digit in the inverse follows from the even multipliers on the right.

| Choice | Return | Common valuation corrections | Binary block for half the rate |
|---|---|---|---|
| $j=2$ | Divide by $4D$ and rotate to $(1,4c,2a)$ | 2 | 1 |
| $j=1$ | Divide by $4D$ to get $(a,1,4c)$ and take a second step | 2 then 0 | 10 |

The delayed step has output

$$
(2a(a+2c),2+a,4c(8c+1)).
$$

Rotate and divide by the middle unit. The target pair is $(c(8c+1)/(2+a),a(a+2c)/(2+a))$. The cross-multiplied equations have invertible Jacobian modulo two, so this part of the inverse preserves precision.

Both inverse returns contract by at least one digit and their images are disjoint. Thus each infinite choice of return times picks one start. The half-rate lies in $[2/3,1]$. The two ways to prepend a block act by $(1+x)/2$ and $1/2+x/4$. Their images have a gap of at least $1/12$, so the rate recovers the choices.

## What this settles

After any finite prefix, immediate returns forever give rational growth. Sufficiently sparse delayed returns give Liouville growth. The coded set has empty interior since its depth-$n$ cover has relative measure at most $2^{-n}$ in the two-coordinate chart. No point of this compact set has an open neighbourhood of exclusively transcendental rates. Other regions remain unclassified.

This gives an explicit example of how cancellation at two can carry information. The open-set construction in [[Open regions of transcendental growth]] uses a different mechanism and a different rule.

[Finite inverse checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/origins.py) · [Lean checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Origins.lean)
