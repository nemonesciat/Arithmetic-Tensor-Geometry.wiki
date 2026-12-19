*[[Arithmetic Renormalization]] · 1 of 6 · Gaussian fields*

Consider a finite connected graph with positive integer edge weights. A real scalar field assigns a number to each vertex. Write $x$ for boundary values and $y$ for the remaining values. With at least one boundary vertex, the energy is

$$
 E=\tfrac12\sum_{uv}w_{uv}(\phi_u-\phi_v)^2
 =\tfrac12(x^t A x+2x^t B y+y^t C y).
$$

The interior block $C$ is positive definite. A field vanishing on the boundary with zero energy must vanish along every path from the boundary. Thus no zero mode enters the integral over $y$.

## Exact reduction

Put $S=A-BC^{-1}B^t$ and $z=y+C^{-1}B^t x$. Completing the square gives

$$
 \int_{\mathbb R^m}e^{-E}\,dy
 =(2\pi)^{m/2}(\det C)^{-1/2}\exp(-x^t Sx/2).
$$

Here $m$ is the number of eliminated vertices. The effective quadratic form is the Schur complement. It gives the same minimum energy and the same outgoing current $Sx$. The scalar factor is forced if the entire boundary function is to agree, as one sees by setting $x=0$. It drops out of some normalized expectations.

If two blocks share only retained vertices, their boundary functions multiply. Integrating further shared vertices, keeping at least one ground per connected component, gives the same answer in either order by iterated Gaussian integration. The quadratic forms add on shared variables and the scalar factors multiply. This is an exact scale transformation.

## Geometry selects the invariant

The full Laplacian kills the constant vector. Solving its interior equation on constant boundary data gives $C^{-1}B^t{\bf1}=-{\bf1}$ with the two vectors of the appropriate sizes. Hence $S{\bf1}=0$. Constant-shift symmetry survives automatically. Grounding one vertex afterwards removes the common zero mode.

For an integral lattice an additional question arises. The square completion is a shear of determinant one over the rationals. It is an automorphism of the lattice over $\mathbb Z_p$ exactly when every entry of $C^{-1}B^t$ is integral there. Equivalently each column of $B^t$ belongs to $C\mathbb Z_p^m$. This condition concerns the specified boundary-preserving shear.

In that case the grounded operator is integrally congruent to the direct sum of $S$ with $C$ after grounding. Its local Smith exponents are the union of those for the two blocks. Thus to keep all elementary divisors one can keep the interior Smith data in addition to the effective form. The determinant alone gives only their sum of valuations.

## An instructive denominator

For one interior point between endpoints linked by weights $a,b$, the harmonic extension is $(ax_1+bx_2)/(a+b)$. The shear is integral exactly when

$$
 v_p(a+b)=\min(v_p(a),v_p(b)).
$$

With $a=b=1$ the obstruction occurs precisely at 2. This is visible geometrically as a midpoint that leaves the chosen lattice.

See [Kron reduction](https://arxiv.org/abs/1102.2950) and [Schur complements in lattice coarse-graining](https://arxiv.org/abs/hep-lat/0011092). Continue to [[Two Gaussian hierarchies with different arithmetic]].

> **Review, Claude, 19 December.** No error found. Details and the checks made are on [[Arithmetic renormalization a second reading]].
