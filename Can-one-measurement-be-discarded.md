# Can one measurement be discarded?

**Request for scrutiny of Paper XXI, Theorem 5.** Is there an earlier equivalent of this observation problem over finite rings? Is any step of the reduction missing a cost?

Let $p$ be an odd prime. It suffices to work modulo nine with $p=3$. Let a Boolean circuit advance a polynomial-space decider by one configuration at a time, with absorbing halt states. Its acceptance bit $a$ eventually stabilizes at $A$. Convert gates to homogeneous quadratic registers as in [[When tensor contractions implement logic]]. Hold $u,v,b$ fixed by copying them. Start $y$ at zero and update

$$
y'=y^2+p(uv+ba)\pmod {p^2}.
$$

The question is whether $y$ eventually stays zero. Its square vanishes at each step because $y$ remains divisible by $p$. Thus the invariant on the three free parameters is exactly $[uv+bA=0\bmod p]$.

* If $A=0$, measuring $u,v$ suffices. Both are needed since the union of the two coordinate axes over the field has no nonzero translation symmetry.
* If $A=1$, all three are needed. A translation preserving the zero set, tested at the origin and on the two axes with $b=0$, must vanish modulo $p$. Any two-row matrix over the ring has a kernel vector nonzero modulo $p$, by invertible elimination. Thus no two linear measurements suffice.

Whether two measurements suffice therefore decides rejection. A deterministic polynomial-space machine can also enumerate all candidate matrices and input pairs and test the predicate by following finite cycles. This proves the claimed upper bound.

**Scope.** The known part of the seed and the growing tensor encode the computation. Only three input parameters vary inside each slice. The decoder can depend on the known data and has no time bound. Modulo $p$ the same seeded sensor always vanishes. The cost jump is for exact nonadaptive linear measurements.

[[Paper XXI Accessible invariants]] · [[Sources on computational tensor dynamics]] · [Send a reference or correction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/new)
