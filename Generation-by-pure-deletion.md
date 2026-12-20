# Generation by pure deletion

*[[Generation evolution and observation]] · Volume III · Research draft for review*

**Which algebras can be realized by group multiplication with a fixed coordinate mask after each product?** [[Paper VIII Realizing operations and growth by deletion]] gives a universal linear projection. Here the repeated operation may only discard entries. We can characterize one entire class using directed acyclic graphs.

## The model and the result

Let $A$ be a finite free abelian group with any integral bilinear product. Call it nilpotent here if every sufficiently long product, with **every** bracketing and arbitrary inputs, vanishes. This is stronger than requiring each single element eventually to vanish under one powering convention.

**Proposition.** This nilpotence is equivalent to the following realization. Choose a finite ordered graph with edges $i\to j$ only for $0<i<j$. In the integral group ring of permutations of the vertices and one extra symbol zero, retain exactly the permutations

$$
g_{ij}=(0\,i)(0\,j)
$$

for its edges. There is a split integral linear injection $E$ with $P_S(Ex\,Ey)=E(xy)$ for every $x,y$. The assertion is existence of such a graph and injection. The initial encoding may repeat or scale coordinates and use signs. The mask itself performs none of these operations.

## Why a graph implements multiplication

Use permutations composed from right to left. Consecutive edges satisfy $g_{ij}g_{jl}=g_{il}$. A retained product must have this form. Indeed disjoint endpoints give a product moving all four endpoints, whereas a retained tag moves only two nonzero symbols. A common first endpoint gives two disjoint transpositions for distinct edges, and a common last endpoint does likewise. A path in reverse order fixes zero. A repeated edge gives its inverse, excluded by increasing order. Thus the output on an edge is precisely

$$
(P_S(uv))_{ij}=\sum_{i\to k\to j} u_{ik}v_{kj}.
$$

A surviving product with $n$ leaves uses an increasing path of length $n$, by induction on the bracketing. Its length is less than the number of vertices. This proves necessity.

## Constructing the encoding

Over the rationals start with $D_1=A_{\mathbb Q}$ and form $D_{j+1}=A_{\mathbb Q}D_j+D_jA_{\mathbb Q}$. The spaces descend and eventually vanish. Indeed $D_j$ is spanned by products of $j$ factors with successively attached left or right factors. Choose an integral basis adapted to all $A\cap D_j$. These submodules are saturated since the $D_j$ are rational subspaces. Each inclusion splits over the integers, so one can extend bases successively from the smallest member.

Give a basis vector level $j$ when it lies in $D_j$ but not $D_{j+1}$. A product of vectors of levels $a,b$ lies in $D_{\max(a,b)+1}$. Thus in the coordinate formula

$$
(xy)_k=\sum_{a,b} c^k_{ab}x_a y_b
$$

both input basis vectors of any nonzero term have strictly lower level than basis vector $k$. Here $a,b$ in the sum are indices.

1. For each $k$ start a separate edge labeled by the linear form $x_k$.
2. To expand an edge $i\to j$ labeled $w x_k$, keep that edge. For every nonzero $c^k_{ab}$ insert a fresh vertex $h$ between $i$ and $j$, adding $i\to h$ labeled $w c^k_{ab}x_a$ and $h\to j$ labeled $x_b$.
3. Expand each new edge once. Strict descent of the levels terminates the process.

No extra triangle appears. In any triangle the last-created vertex had only its two parent endpoints as older neighbors and was placed between them. Hence every two-edge path with a retained shortcut was created for that very shortcut. Reading all edge forms defines $E$. Reading just the original edges is its integral left inverse. The path formula gives $w(xy)_k$ on every edge, as required.

## What follows and what does not

An algebra with a nonzero idempotent cannot occur in this ordered graph model. It can occur under other masks, for instance by retaining the group identity. The unrestricted universality problem therefore remains open. For an integral nonnegative multiplication table the construction can also use nonnegative labels in the original basis if the dependency graph in that basis is acyclic. The adapted basis argument alone does not preserve positivity.

[Lean checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/VisibilityProgramme.lean) cover the ordered edge rule. [Finite example](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/checks.py) tests $ab=-2c$, $ba=c$, $ca=d$ with all other basis products zero. See [[Experiments for TensorScript]] for a four-vertex witness of lost associativity. No priority claim.
