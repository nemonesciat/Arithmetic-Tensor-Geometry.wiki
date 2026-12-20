# When memory changes the arithmetic

*[[Paper XIII Changing interactions]] · [Draft 3, Sections 11–13](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xiii-changing.pdf#page=11) · [[Paper XIV Memory and angle]] · [Draft 2, Sections 6–10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xiv-memory.pdf#page=6)*

**Can changing only the stored memory switch a transcendental rate to zero?** Yes. Fix one degree-nine integer tensor. Keep the real direction of the driving coordinate and the magnitude of the memory unchanged. Rotate the initial memory through one quarter-turn.

| Initial complex pair | First normalized phase change | Normalized eleven-adic content rate |
|---|---|---|
| $(1,1)$ | $2\arctan(11/256)$ | $0.00003387074922097277\ldots$, transcendental |
| $(1,i)$ | Zero | Zero |

The four real coordinates are integers at both starts. Both are in the basin of the same mixing solenoid. Neither is assumed to be on the attractor. A second experiment below uses two actual pasts on a simpler Cantor set.

## Which system is this?

Write $u$ for a unit complex number and $w$ for the stored value. A normalized step is

$$
u'=u^3 e^{2i\arctan(11\,\mathrm{Re}(w\bar u)/256)},\qquad
w'=u+\frac w5+\frac{121}{2^{18}}\frac{(\mathrm{Re}\,w)^5}{|w|^2}.
$$

The angle writes to memory and reads it back. In the region $1/2\le |w|\le3/2$ memory stays away from zero. The proof uses a contraction on angular corrections to establish a mixing solenoid with Cantor sets of memory values over each present angle.

Paper XIII gives the unnormalized polynomial map. All four degree-nine coordinates have integer coefficients and no common nonconstant polynomial factor. It is a fixed higher-order tensor on a state containing memory. The earlier shared bilinear update in [[One angle and three arithmetic behaviors]] is a different model.

## Where the rate comes from

Let $c_n$ be the minimum eleven-adic valuation of the four integer coordinates at time $n$. Local normalization gives

$$
c_{n+1}=9c_n+2v_{11}(w_n).
$$

For the first start memory returns to zero modulo eleven every five steps. Each further digit requires eleven times the previous period. The proof lifts the five-step return, including the quadratic error at the first lift. In formulas, the extra valuation at step $m$ counts all divisors $5\cdot11^j$ of $m$ for $j\ge0$. Summing the contributions gives

$$
\lim_{n\to\infty}9^{-n}c_n=2\sum_{j\ge0}\frac{1}{9^{5\cdot11^j}-1}.
$$

Each denominator divides the next, and the first omitted term has size comparable to the inverse eleventh power of the last denominator. The positive tails exclude rationality. Roth's theorem excludes algebraic irrationality.

With initial memory $i$, the imaginary memory coordinate stays a unit modulo eleven. No pulse occurs. This rate depends on the chosen polynomial representative. The return schedule can survive simpler dynamics, so fractality alone has not been shown necessary for transcendence.

## What if the memories must be genuine infinite pasts?

Consider binary symbols and $x_{n+1}=(x_n+4b_n)/5$. Fix every future symbol to zero. The all-zero past gives $x_n=0$ and the all-one past gives $x_n=5^{-n}$. Both are exact Cantor memories. Feed each to the same additional scalar observation

$$
d_0=1,\qquad d_{n+1}=(5-x_n)^2d_n^9 .
$$

The zero past has rate zero. The one past gives the same series above because $5^5-1$ contains exactly one factor of eleven. This comparison separates the past from the future input. The observation is one-way. [[Two pasts in one smooth fiber]] solves the comparison on a different smooth solenoid using an extra readout. It remains open for the original degree-nine polynomial.

[Reproducible integer and sensitivity checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/memory_rate.py) · [[Memory precision and gradient stability]]
