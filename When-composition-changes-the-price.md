On a cycle of size $n\ge3$, observe only whether the state is zero. The reflection $A(x)=-x$ preserves that bit. The reflection $B(x)=1-x$ needs just one more bit marking state one. But $BA$ advances by one. The time until the first zero identifies every nonzero state. We need $n-1$ different labels among them. Reusing one at zero attains the bound.

Thus no function of the two separate alphabet costs alone bounds composition for arbitrary sensors. A label that works for **both** steps automatically works for every word. The two independently chosen labels need not work together.

With all linear readers, the picture changes. Intersect the largest scalar subspaces of the two actions. Codimensions add at most, giving

$$
C(BA)\le C(\{A,B\})\le C(A)+C(B).
$$

Over $\mathbb F_3^4$ negate the first coordinate and then the second. The costs are one symbol each, two together. Repeat the same reflection twice and the composite costs zero. See [[The intrinsic cost of consistency]] and [[Paper XXIV The cost of making a diagram commute]], pp. 8–10.
