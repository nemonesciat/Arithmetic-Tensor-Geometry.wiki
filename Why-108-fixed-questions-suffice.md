*[[The geometry of learning tensor properties]] · [[Nine probes for a biquadratic form]] · [Paper VI, section 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vi-probes.pdf) · 19 December 2026*

## Why 144 questions are too many

At cap four we ask for the valuation at two up to four, using integer inputs in two binary slots. The 36 projective cells modulo four each split into four children modulo eight. **Any three children per parent suffice, and every fixed list must meet at least three per parent.** Thus the proposed exact answer is 108. Adaptive questioning takes 25 calls.

## The upper bound

Agreement on three children per parent already implies agreement everywhere at cap three. In particular the forms have the same coefficients modulo two, so their difference is $2R$ for an integral form $R$.

Only children at which the value is divisible by eight can reveal a new bit. Within a parent this is an affine equation on the two lift bits. It selects zero, two or four children.

- **Four.** The mixed difference of $2R$ over this square is divisible by 16. Three agreements modulo 16 give the fourth.
- **Two.** These lie along the binary tangent direction $w$. If $P$ is one of them, both $P$ and $P+2w$ are roots modulo four. Cap-three agreement makes $2R$ divisible by eight at both. Subtracting shows that the derivative of $R$ along $w$ is even. At a step of four in this direction the difference $2R$ therefore stays unchanged modulo 16. One measured active child determines agreement at the other.

This reasoning extends to every cap $H\ge4$ and improves the fixed upper bound to $27\cdot4^{H-3}$.

## The lower bound

Omitting two children leaves an axis pair or a diagonal pair. The shifted witness from [[Seventeen adaptive questions]] isolates an axis pair. For the diagonal take

$$
B=x^2yz+t^2z^2+xty^2-2xtyz,\qquad B'=B+2xtyz.
$$

On primitive inputs the only separating projective pairs modulo eight are $((1,2),(1,6))$ and $((1,6),(1,2))$. In that parent set $t=2+4i$, $z=2+4j$ and $x=y=1$. Then $B$ is $4+4(i+j)$ modulo eight, and the perturbation is eight modulo sixteen. The full proof checks the other parents and nonprimitive inputs. Shears by four and swaps place the witnesses on any omitted pair. Applying the same invertible changes of coordinates to both forms transports the example to any parent.

[Reproduction script](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/learning.py) · [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Learning.lean). At cap five the remaining fixed range is 144 to 432. The current proof gives no exact value there.
