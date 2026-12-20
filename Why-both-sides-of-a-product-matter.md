Take an arbitrary bilinear product $T$ in dimension $n\ge2$. Neither a unit nor associativity is assumed. The permitted query returns one field element from a reader that vanishes on the prepared input.

- Left experiments read $\ell(T(a,x))$ with $\ell(x)=0$. They cannot see a change $T(a,x)\mapsto T(a,x)+f(a)x$ for a linear functional $f$.
- Right experiments read $\ell(T(x,a))$ with the same restriction. For each basis vector $e_i$ prepare it, multiply on the right by $e_j$ with $j\ne i$, and read coordinate $j$. This recovers the missing shift $f(e_i)$.

The left reconstructions use $n^3-n$ queries. The right corrections use $n$. Fewer than $n^3$ linear answers on the all-zero path leave a nonzero product possible. Only the zero product can have both left and right multiplications all scalar, since independent $x,y$ force $f(x)y=g(y)x=0$.

Consequently the exact worst case for determining cost, isomorphism class, or every table entry is the same. This uses the zero product and leaves the unital and regular restrictions open. Compare [[What it costs to identify the hidden law]], which charges a different experiment. See [[Paper XXVI Can a system discover its own consistency cost]].
