# The geometry of a projection

*[[Finite groups as tensors]] · Draft for review*

Let $P^2=P$ on an associative algebra, $A$ its image and $K$ its kernel. For $u,v\in A$ use $u*v=P(uv)$. Write $D(u,v)=(1-P)(uv)$ for the discarded component.

## The exact associativity test

$$
(u*v)*w-u*(v*w)=P\big(uD(v,w)-D(u,v)w\big).
$$

Expand both inner projections and cancel the ambient triple product. Consequently associativity holds exactly when these two discarded contributions have equal visible parts for every triple. In particular a subalgebra image gives $D=0$ and an ideal kernel kills both visible contributions. Each is sufficient.

An example shows why these hypotheses are stronger than necessary. In the coordinatewise algebra $\mathbb Q^2$, project $(a,b)$ to $(a+b,2a+2b)/3$. The image line spanned by $(1,2)$ is not closed under squares, and the kernel line spanned by $(1,-1)$ is not an ideal. Nevertheless every one-dimensional bilinear product is associative.

## A symmetry obstruction

An integral projection commuting with every left translation of a finite group has the form $x\mapsto xP(1)$. Its trace equals group order times the identity coefficient of $P(1)$, hence is a multiple of group order. Since the trace equals the rank, the projection is zero or identity. The pure mask in [[Paper VIII Realizing operations and growth by deletion]] preserves a smaller symmetry, multiplication by elements of a subgroup of units.

## Arithmetic consequence

For an associative product the repeated square of the initial vector is ordinary powering. Work on the cyclic span of its positive powers, where the initial vector is cyclic for left multiplication. The valuation slope is the minimum valuation of a nonzero eigenvalue, or infinity for nilpotence, by the matrix argument in [[The growth spectrum of a group]]. For polynomial inputs use the Gauss valuation. Nonassociativity is therefore necessary in this model for transcendental growth. It is insufficient on its own. The same projected product on the 171 retained coordinates exhibits both rational and transcendental behavior as the input family changes.
