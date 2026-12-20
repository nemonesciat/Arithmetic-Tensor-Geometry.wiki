# Generated and encoded transcendence

*Paper X · Review draft 4 · [Sections 11–14](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-x-instability.pdf#page=13) · [[Generation evolution and observation]]*

**Can one tell how a transcendental rate arises from the tensor and the number alone?** No. The very same integral quadratic tensor reaches the very same Liouville number at two starting points with different local behaviour. Keeping track of the allowed inputs, the starting point and the observable gives an invariant answer to a more precise question.

## How much variation can the starting point carry?

Let $L$ be a continuous real rate on a compact metric input space. Look at the set of rates inside each neighbourhood of the chosen start.

| Behaviour | Test | Example |
|---|---|---|
| Locally constant | One neighbourhood forces the exact value | [[Open regions of transcendental growth]] |
| Countably many nearby values | Every neighbourhood has infinitely many values, some only countably many | The exceptional line in the parameter plane of [[Paper X Arithmetic instability under a fixed cyclic mask]] |
| Binary coding possible | Every neighbourhood can continuously represent all infinite binary strings by distinct rates | [[A Cantor set of arithmetic growth rates]] and [[Binary returns in a ternary quadratic]] |

This tests the capacity of the experiment. It cannot recover how someone chose a particular starting value. Even in the third case an individual sequence can have a short description.

**Proof.** A finite set of nearby values shrinks to one by continuity. On an open set with countable image, Baire category applied to level sets gives locally constant points in every open subset. If every neighbourhood has uncountable image, choose a compact subset inside it with uncountable image. All but countably many image values have uncountably many neighbours in every interval, by a countable base. Split about two such values using disjoint closed intervals. On each side keep a compact piece of small input diameter with uncountable image. Iterate with diameters tending to zero. Each binary address picks a unique input and different addresses have different rates. This uses the classical Cantor construction.

Homeomorphisms of the input and invertible affine changes of output preserve the three cases. For a linear conjugacy the valuation of corresponding iterates differs by at most a constant, which disappears after normalization. The input family must also be transported. Imposing new restrictions on the allowed starts can change the answer.

## The same Liouville number twice

Take the nine-coordinate quadratic $Q$ of the open example and the two-coordinate quadratic $P$ of the Cantor example. Their direct sum $W$ takes the smaller rate. Let $q=(1,2,2,0,\ldots,0)$ in the first block and $\alpha=1+R_Q(q)$. The second block can encode $\alpha$ since it lies in $[1,2]$.

- At $(2q,4(1,1))$ doubling adds one to the first rate. The other rate is at least two locally. A finite number of dyadic digits fixes $\alpha$ for every continuation.
- At $(8q,(z,1))$ choose the survivor $z$ with rate $\alpha$. The first block is locally at least three. Every neighbourhood contains a whole interval of rates from the second block.

This example uses independent blocks. Section 18 gives a stronger example in [[Coupling generation and encoding]] with no proper nonzero linear quotient.

## A way to measure the difference

[[Counting distinguishable arithmetic outputs]] develops the invariant for the full space of primitive inputs.

Count the distinct integers obtained by taking the floor of $2^n L$.

- A constant ball gives one.
- In the mask plane the answer is exactly $1+q_n$, where $q_n$ counts unique-minimum steps before depth $n$. Each such step allows one more distinct truncation.
- A surviving binary cylinder with $k$ prescribed symbols gives $2^{n-k}+1$ when $n\ge k$, counting both endpoints.

These counts use the displayed output scale. Their contrast explains why sensitivity to initial conditions alone cannot distinguish the mechanisms.

[Lean identities](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Origins.lean) · [Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/origins.py) · [[Review queue]]
