# Are tensors or algebras more fundamental

*[[Finite groups as tensors]] · Draft for review*

**The answer depends on what a translation must preserve.** For a finite free module $A$, a bilinear multiplication is exactly a tensor in $A^*\otimes A^*\otimes A$. The word algebra can also require associativity, a unit or other laws. Those are additional data or equations. A tensor with unrelated input and output spaces has no intrinsic rule for feeding its output back.

## A precise equivalence

Compare two categories. On one side take modules with a specified bilinear product and linear maps preserving products. On the other take tensors with the same input and output module and maps $f$ satisfying $fT=T'(f\otimes f)$. Evaluation of a tensor and linear extension of a product are inverse translations, also on maps. This holds before any coordinates are chosen. Under this test neither description is prior.

If we insist instead that an arbitrary linear change of variables preserve a canonical multiplication on each module, the only bilinear choice over the integers is zero. Naturality under $-I$ requires $-T(x,y)=T(-x,-y)=T(x,y)$ and the module has no two-torsion. Thus the underlying module alone cannot supply a distinguished nonzero law.

## One associative multiplication, many projected laws

On $A\oplus(A\otimes A)$ use

$$
(x,s)(y,t)=(0,x\otimes y),\qquad P_T(x,s)=(x+T(s),0).
$$

Every triple product is zero, so this multiplication is associative. The projection is idempotent and projected multiplication on the first summand gives exactly $T$. A homomorphism $f$ lifts to $f\oplus(f\otimes f)$ and intertwines the projections. This is a functorial construction. The rank $r+r^2$ is optimal for a fixed universal encoding by the linear independence argument in [[How small can a group realization be]].

There is also a finite group realization for any arity $d\ge2$. In $(C_r)^d\rtimes C_d$ let one step cyclically shift the registers. Encode label $i$ by loading it in the first register and shifting once. An ordered product of $d$ labels has register vector $(i_1,\ldots,i_d)$ and zero net shift. The input tags all have shift one. Read each resulting tuple as the desired output and fix the input tags. The resulting retraction is a projection after re-encoding. [[Paper VIII Realizing operations and growth by deletion]] gives bounded-entry variants.

## What is actually supplied?

A tensor algebra generates words. Relations can impose commutativity to give polynomial algebras. A unit and additive inverses are part of the ring language in which the integers are initial. A finite multiplication table requires a distinguished basis or another way to identify its individual elements. These choices are mathematically substantive. The universal realization stores the law in the projection. It does not deduce it from the group alone.

Our proposed invariant is the cost of passing between descriptions under explicit constraints on operations, memory, observation and symmetry. [[Paper IX How many inputs reveal a group law]] shows that simply forgetting which answers belong to the same label can change this cost without bound.
