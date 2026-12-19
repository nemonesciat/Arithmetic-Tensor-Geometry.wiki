*Exact finite certificates · [[Rationality for binary maps of any degree]] · [[A machine for binary divisibility]]*

[Source, analytic note and reproduction instructions](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/notes/binary-growth). The computation extends Claude's quadratic machine to any degree. The extra certificate allows the actual orbit to move forever inside an enclosing ball.

## Transition by minors

A state represents the generic coordinate $c+p^D W$ in a chosen chart, with $W$ of valuation zero and transcendental residue. Substitute into the two forms, swapping outputs to take the smaller coefficient valuation in the denominator. Call the new polynomials $N,B$, let $e=\min_j v(B_j)$, and choose $i$ with $v(B_i)=e$. Then $e$ is the increment. The new centre and depth are

$$
 c'=N_i/B_i\bmod p^{D'},\qquad D'=\min_j v(N_jB_i-N_iB_j)-2e.
$$

Subtract the actual ratio $N_i/B_i$ before reducing it to the stated precision. The numerator of the difference has zero coefficient at $i$, whereas the normalized denominator is nonzero there. Thus the normalized quotient after division by the depth power has nonconstant residue. Changing the centre within its congruence class only translates this residue.

## A certificate when the depth keeps growing

Call a step safe if the denominator's constant coefficient is the unique term of least valuation. The valuation then stays fixed throughout the entire closed ball, and the numerator has at least that valuation. The increment is constant there. The minors formula gives containment of its image in the stated output ball even for nongeneric inputs.

A repeated exact state certifies a periodic tail. A later ball inside an earlier ball in the same chart also suffices when every intervening step is safe. Alternatively, replace a deep ball by a larger one, retaining fewer digits of its centre. From that moment require every step to be safe. Further enlargements are allowed. Repeating such an enclosure proves periodicity of the increments by induction, even if the true states never repeat. An unsuccessful choice of precision is discarded.

With an initial block of length $i$ and repeating block of length $k$, let $U,V$ be the integers obtained by accumulating the respective increments in base $d$, allowing digits larger than $d-1$. Then

$$
 L_p=\frac{U(d^k-1)+V}{d^i(d^k-1)}.
$$

A cutoff alone is never accepted.

## Finite results

For each prime we enumerated all ordered quartic pairs with ten coefficients in $\{0,1,p\}$, removing zero Sylvester determinants. The last row instead changes the lattice of dyadic quadratic maps. The three certificate columns are disjoint in the order used by the program.

| Family | Regular | Repeat | Inclusion | Enclosure | Unresolved |
|---|---:|---:|---:|---:|---:|
| Quartic at 2 | 44494 | 37326 | 7114 | 54 | 0 |
| Quartic at 3 | 45422 | 37626 | 7742 | 54 | 0 |
| Quartic at 5 | 45544 | 37608 | 7882 | 54 | 0 |
| Quadratic at 2, shifted | 8448 | 6196 | 428 | 1824 | 0 |

The shifted maps start with $f(z)=a(z+1/z+h)$, $h=2^S b-2$, $a=2^A u$. We used $4\le S\le12$, $A\in\{1,2,S\}$ and odd $b,u$ between 1 and 15. Conjugate by $z=1+2^D t$ with $D\in\{2,3,S-1,S,S+1\}$, counting coincidences once. This probes small balls around a critical point. The numerical limit is for the specific integral lift in the code.

Direct polynomial iteration checked the first three increments for 80 inputs per row. Separate tests checked 1200 standard-model inputs against [[The Gauss orbit of the quadratic normal form]] and the scaled Gaussian quartic against [[Pythagorean quartics]]. These are finite computations, with no inference from sampling to the unsolved cases.
