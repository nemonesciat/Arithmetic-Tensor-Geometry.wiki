# Counting distinguishable arithmetic outputs

*Paper X · Review draft 5 · [Sections 15–20](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-x-instability.pdf#page=18) · [[Generation evolution and observation]]*

How many different arithmetic growth rates can an observer distinguish with $n$ digits? Hold the prime at two, degree at four and dimension at five. Allow **every primitive numerical start**, meaning at least one coordinate is odd. Four regular maps give the following answers.

| Rule | Distinguishable fractional outputs at $n$ base-four digits | At 8 digits | Exponent |
|---|---|---:|---:|
| Fourth powers | 1 | 1 | 0 |
| Ternary countdown plus two fourth powers | Asymptotic to $\frac23\sqrt{2/3}\,n^{3/2}$ | 19 | 0 |
| Binary two-branch map plus three fourth powers | $3\cdot2^{n-1}$ | 384 | 1/2 |
| Coupled quartic | $4^n$ | 65,536 | 1 |

The exponent records exponential growth. The counts distinguish the first two rows even though their exponents agree. These are examples, not a list of all possible growth laws.

**Follow-up.** [[Paper XI One tensor orbit three arithmetic spectra]] realizes an intermediate exponent in degree two and compares rank and capacity. [[Prevalence and diversity of arithmetic growth]] compares the probability of transcendence with the entire output set.

## The invariant

For an integral regular homogeneous map of degree $d$, let $c$ be the minimum valuation, $e(x)=c(F(x))$ and $T(x)=p^{-e(x)}F(x)$ on primitive starts. The function $e$ is bounded by compactness and regularity. The normalized rate $L$ is a uniformly convergent sum of these corrections, and

$$
L(Tx)=d L(x)-e(x).
$$

Scaling by $p$ adds one to $L$. Keep its fractional part and count occupied bins,

$$
N(n)=\#\{\lfloor d^n\{L(x)\}\rfloor:c(x)=0\}.
$$

Equivalently, count prefixes of the fractional rate with the terminating convention. Corrections may carry, so counting correction strings can give a different result. Keeping the bounded integer part affects counts by at most a constant factor.

- A linear change of basis alters the minimum valuation by a bounded amount on corresponding iterates. Primitive normalization of the input changes the rate by an integer. Thus the entire sequence of fractional counts is invariant under invertible linear conjugacy between integral rules.
- A prefix of length $n+m$ splits into one of length $n$ and one of length $m$ at the shifted start. Thus $N(n+m)\le N(n)N(m)$.
- Equal counts at two successive lengths force unique continuation of all prefixes. All sequences are then eventually periodic and the spectrum is finite and rational. Otherwise $N(n)\ge n+1$.
- The limit $\rho=\lim_n\log N(n)/(n\log d)$ exists by subadditivity and equals the box dimension of the fractional spectrum. It is one exactly for the full circle, since a missing interval excludes an entire bin at some precision.

These statements use the full space or an appropriate forward-invariant family. The parameter plane of [[Paper X Arithmetic instability under a fixed cyclic mask]] need not be preserved by iteration. Its smaller counts do not contradict the lower bound.

## Why a power of three halves?

The orders for the ternary example in [[Open regions of transcendental growth]] start at gaps $(0,h,c)$, $c\ge1$. Its digits are ones except for ties, which give zeros. The first zero records $h$. The second records the final gap $C_h(c)$ of the countdown. This is strictly increasing in $c$, so two zeros determine the rest.

For $n\ge2$ the exact count is

$$
n+2+\#\{(h,c):h\ge0,\ c\ge1,\ h+1+C_h(c)<n\}.
$$

In degree $d=k+1$ the second gap grows at least quadratically in $h$. Only order $\sqrt n$ choices of first position can allow a second zero. For $c\ge h$ one has $C_h(c)=c+kh(h+1)/2-h$. Summing the available choices gives

$$
N(n)=\frac23\sqrt{\frac2k}\,n^{3/2}+O_k(n).
$$

Thus a positive-measure set of inputs with Liouville rates can coexist with a countable spectrum of dimension zero.

## Intermediate exponential growth

For every $d\ge4$, put

$$
D=X^{d-2}+XY^{d-3}+Y^{d-2},\qquad
P_d=(X(X-Y)D,\,2Y^{d-1}(X+2Y)).
$$

The multiplier $D$ is odd on every primitive residue direction. Both surviving branches from [[A Cantor set of arithmetic growth rates]] still map onto the entire integral chart by simple root lifting. Every correction is now a genuine digit. The $2^n$ words on 1 and 2 occur. Exiting adds one last 1 and then only zeros. Together with the all-zero word this adds $2^{n-1}$ bins. The exponent is $\log_d2$.

Adding independent fourth powers in the comparison table preserves each original spectrum. A primitive added coordinate gives rate zero, already present. When all added coordinates are even, the original primitive rate below one controls the minimum.

## What can an observer learn?

With unrestricted yes/no questions on the bin, the exact worst-case cost is the ceiling of $\log_2 N(n)$. [[Learning a growth rate from divisibility]] proves that for the ternary countdown, coordinate divisibility tests come within four questions of the minimum. Individual digit queries require all $n$ answers. See [[Generated and encoded transcendence]], [[Binary returns in a ternary quadratic]] and [[Coupling generation and encoding]].

The symbolic-dynamics background is established. Compare [Simpson on entropy, dimension and complexity](https://arxiv.org/abs/1702.04394). The arithmetic constructions and counts are proposed results for review.

[Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/OutputGrowth.lean) · [Reproduce the counts](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/output_growth.py)
