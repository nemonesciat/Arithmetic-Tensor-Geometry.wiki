# Coupling generation and encoding

*Paper X · Review draft 4 · [Section 18](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-x-instability.pdf#page=22) · [[Generated and encoded transcendence]]*

Can one tensor produce the same Liouville rate from a whole open ball and from an infinite address, without splitting as a direct sum? Here is a proposed affirmative result.

## The coupled quartic

Use the regular ternary quartic $H_i=x_i(2x_i^3+x_{i-1}^3)$ and the binary quadratic $P(X,Y)=(X(X-Y),2Y(X+2Y))$. Put $B=P^{\circ2}$ and $K=2^{10}$. On five coordinates define

$$
A_i=H_i(x)+Kx_i^3(z_0+z_1),
$$

$$
A_{3+j}=B_j(z)+Kz_j^3(x_0+x_1+x_2).
$$

Both blocks influence each other. The coordinate subspaces are still invariant. An invariant subspace need not give a quotient on which dynamics is well defined.

**No proper nonzero linear quotient.** The kernel of a quotient compatible with iteration would be invariant under every derivative and hence under each coefficient matrix of the derivative. The monomials $x_i^2 z_j$ and $z_j^2 x_i$ isolate individual diagonal matrix units. Thus the kernel is a coordinate subspace. Cross derivatives in both directions force a nonzero such kernel to contain every axis.

**Regularity.** Normalize over the algebraic closure at two. In a primitive ternary block cancellation to order above six in every row would force preceding valuations $1/3,2/3,1$ starting from a unit and returning to it. In a primitive binary block one step has minimum at most two, hence two steps at most six. The mixed terms have order at least ten.

## Two origins for the same value

For the open example start at orders $(1,2,2)$ for $x$ and require $z$ divisible by $2^{11}$. Put $m=\min v(x_i)$ and let $s$ be the sum of gaps above $m$. If the binary block has minimum at least $m+g$ with $g\ge\max(10,s)$, every ternary mixed term lies above the self term. The ternary orders therefore follow the exact uncoupled update.

The binary gap remains at least $3g+9$ at the next step. The new sum of ternary gaps is at most $5s/2+3$. Thus the inequality persists. This proves that every continuation has the same Liouville rate $\alpha=1+R_4(1,2,2)$.

At $x=0$ the second block iterates $P$ twice per step. This preserves its rate, so it gives all of $[1,2]$, including $\alpha$. A point coding $\alpha$ has entire intervals of rates in every neighbourhood. See [[A Cantor set of arithmetic growth rates]].

## A quadratic realization

Use the five-dimensional input space and the fifteen-dimensional space of symmetric matrices. The first quadratic stage sends $w$ to $ww^t$. The second pairs entries to recover the quartic. The freedom to add a quadratic relation vanishing on rank-one matrices allows a nondegenerate polar form in the first output. Section 18 proves that the resulting twenty-dimensional commutative algebra has no nonzero proper ideal.

This quadratic realization can have nontrivial zeros. Neither simplicity nor absence of linear quotients excludes invariant subspaces or nonlinear factors. A next question is whether both mechanisms can be realized without using any proper invariant linear subspace for the coding example.

[[Counting distinguishable arithmetic outputs]] · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/output_growth.py)
