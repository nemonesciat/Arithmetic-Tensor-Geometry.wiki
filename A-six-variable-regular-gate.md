# A six variable regular gate

[[Reversible computation on a regular tensor]] · [Lean proof](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ReversibleGate.lean) · [Independent finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/reversible_gate.py)

## A short algebraic review question

Can the controlled swap be completed to a regular quadratic system with full tensor symmetry? Is this particular completion known?

For $x=(c,a,b)$ use

$$
Q(x)=(c^2,a^2+c(b-a),b^2+c(a-b)).
$$

On bits it swaps the last two wires if the first is one. For auxiliary variables $y=(u,v,w)$ at the output wires use the six expressions

$$
\left(Q(x)+(-2u^2,v^2,w^2),\quad DQ(x)^T y\right).
$$

The first triple travels forward. The second travels to the auxiliary inputs. When all auxiliary variables vanish the original controlled swap remains.

## Why there is no nonzero common zero

Work over any field of characteristic different from two. If $c=0$, then $u=0$, while $av=bw=0$ and $a^2+v^2=b^2+w^2=0$ force all four remaining entries to vanish. Otherwise normalize $c=1$. Set $t=1-2a$ and $s=1-2b$. The backward equations give $w=tv$, $v=sw$. The case $v=0$ would force $u=0$ although $2u^2=1$. Thus $ts=1$. Elimination gives

$$
(1-t^2)(1+t^2)^2=0.
$$

At $t^2=1$ we get $a=b$ and $u=0$. At $t^2=-1$ we get $b-a=t$, $2v^2=-t$ and $4u^2=1$, contradicting $2u^2=1$. This argument is checked in Lean by the theorem ATG.ReversibleGate.regular.

## What makes the tensor symmetric?

Pair forward and auxiliary coordinates by the hyperbolic form $X\cdot Y'+Y\cdot X'$. Polarizing the forward and backward equations against a third argument gives one term for each possible position of the auxiliary variable, together with a symmetric triple product. A blockwise change of coordinates converts this pairing, up to a factor two, to the ordinary dot product over the chosen odd prime power. See page 12 for the change of basis. The raw six expressions alone are not a symmetric tensor in ordinary coordinates.

The check script multiplies the six quadrics by all degree-five monomials and obtains rank 792, the full degree-seven dimension, at primes 3, 5, 7 and 11. Changing the first auxiliary coefficient from $-2$ to $1$ gives rank 784 at five. Both choices have the same Boolean behavior. The geometry away from the code distinguishes them.

The global embedding, complexity argument and priority still need independent review.
