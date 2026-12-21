[[Applied arithmetic tensor geometry]] · [[Experiments for TensorScript]] · [[Volume III research]]

# Arithmetic homotopy and the cost of a proof

**Can two ways of computing the same tensor be continuously interchangeable for an observer with limited arithmetic precision?**

Start with two commuting operations. Drawing a square proves that doing one first or the other first gives the same answer. Now ask whether the observer can still distinguish two channels at every intermediate step. A square that works over the integers can cease to be usable under that observation rule.

This page defines a discrete model, proves a result inside it and proposes a TensorScript experiment. [Run the reference checker](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/fa7eee8cae5ec6b8a51da8d2e3d3283370454de9/notes/applied-atg/path_cost.py). The model uses a graph of local rewrites. Its components are defined by those rewrites. Equivalence with a particular continuous path space would require a separate theorem.

## Why an equality can look like a surface

Imagine two paths from X to Y. Draw the first along the bottom of a square, the second along the top. Keep the left side at X and the right side at Y. A filling tells us where each point of the first path moves as it becomes the second one.

In the geometric interpretation of homotopy type theory, a path can witness equality. A path between two such witnesses has a second parameter, hence the square. A comparison of two fillings with the same boundary has a third parameter. Some types have only trivial higher distinctions. In particular, for a set in the sense of HoTT, any two proofs of the same equality are equal.

| Dimension | Geometric picture | Proposed TensorScript object |
|---|---|---|
| 0 | Point | Typed tensor state with its coefficient domain |
| 1 | Path | A recorded execution between states |
| 2 | Surface with fixed boundary | A sequence of checked local replacements between executions |
| 3 | Volume between surfaces | A witness that two replacement sequences agree under a coherence rule |

There is a crucial choice here. Equality paths in HoTT have inverses up to higher paths. Executions can discard information. We use **directed** executions, and give the reversible exchange of independent adjacent steps its own witness. No inverse execution is inferred. A compiler can carry an equality proof about two functions alongside the two execution records.

## Three different prices

Fix operations, observations and permitted elementary rewrites. A trace is a sequence of composable operations. A rewrite replaces one subtrace with another of the same type and denotation. The declared rules have to justify that equality.

* **Traversal cost** belongs to one trace. Work may add along the trace while peak memory takes a maximum.
* **Area** counts the elementary rewrites in a comparison. A weighted version sums their declared costs.
* **Height** is the largest resource charge of any trace visited during that comparison, including the endpoints.

For a trace charge $c$ and rewrite sequences $H$ between $P$ and $Q$, set

$$
h(P,Q)=\inf_{H:P\leadsto Q}\ \max_{R\in H}c(R).
$$

If no sequence exists, set the value to infinity. At budget $b$ retain traces of cost at most $b$ and edges between them. In a finite graph with reversible rewrites, height is the first budget at which the two traces lie in the same component. Concatenating comparisons gives

$$
h(P,R)\le\max\{h(P,Q),h(Q,R)\}.
$$

The diagonal value is $c(P)$, so calling this an ordinary distance would be misleading. It is a threshold for connecting two executions. A minimum-area comparison need not minimize height in an arbitrary rewrite system.

## The laboratory · A modular observer

Start at the two-by-two identity. Apply each of the following operations exactly $n$ times, in any order.

$$
A(T)=\mathrm{diag}(2,1)T,\qquad B(T)=T\,\mathrm{diag}(1,2).
$$

They act on different legs and commute on every input. At a prefix containing $i$ letters A and $j$ letters B the state from the identity is $\mathrm{diag}(2^i,2^j)$. A schedule draws a northeast lattice path. Swapping neighboring AB and BA crosses one unit square.

An observer sees the two diagonal entries modulo an odd integer $m>1$. Charge **one collision** at each nonempty proper prefix where these readings coincide. We exempt the endpoints because the entries coincide there by design. The cost of a trace is the number of such prefixes. A collision is a loss of this one distinction. It need not erase the observer's earlier memory.

Write $d$ for the multiplicative order of 2 modulo $m$. A collision occurs exactly when $i-j$ is divisible by $d$. This places forbidden diagonals on the grid at budget zero.

## Proposition for review

For $n\ge2$ and the adjacent-swap rules above, the following statements hold.

1. Modulo 3 there are no collision-free schedules. At every other odd modulus greater than one there are exactly two connected components of collision-free schedules.
2. At any of those other moduli, consider the schedules $P=A(AB)^{n-1}B$ and $Q=B(BA)^{n-1}A$. Their minimum comparison height is $\min(2,n-1)$.
3. The minimum area is $3n-2$ swaps. One comparison attains both minima.

**Components.** Write the running difference $i-j$ as a walk with steps up and down. Modulo 3 the order is two, so the second prefix always collides. Otherwise $d\ge3$, since only 3 among the allowed moduli divides $2^2-1$. A clean walk has all its interior heights in either $1,\ldots,d-1$ or their negatives. Switching the sign of the first step by a swap would require a return to zero at step two.

On the positive side lower any peak of height at least three by two, swapping AB to BA. This stays in the strip and decreases the sum of heights. When no such peak remains the heights alternate 1 and 2, ending at 1 before the final step. This is P. Reflection gives Q on the other side.

**Height lower bound.** A swap changes one prefix height by two. To change the height at an odd time from positive to negative one must pass from 1 to minus 1. The two neighboring heights must then both be zero. At time three both neighbors are interior when $n\ge3$. For $n=2$ changing the first step forces the single interior even time to be zero.

**Construction.** The odd interior heights of P are all 1 and the even ones are all 2. Sweep the odd positions from left to right. Before flipping an odd height to minus 1, lower its right neighbor from 2 to zero if it is interior. The left neighbor is already zero. Flip the odd height by a swap. Then lower the left neighbor to minus 2 if interior. Both of its neighbors are now minus 1. At most two interior zeros coexist. Every nonzero interior height has magnitude one or two, so no further collisions occur.

**Area.** Each odd position needs at least one change and each interior even position at least two. The sweep uses exactly $n+2(n-1)=3n-2$. This proves optimality under the declared local rules. A primitive that exchanged whole blocks could change the answer.

## Replay the surface

For $n=3$ modulo 5 a shortest witness is

| Trace | Colliding prefix lengths |
|---|---|
| AABABB | none |
| ABAABB | 2 |
| BAAABB | 2 |
| BAABAB | 2, 4 |
| BABAAB | 2, 4 |
| BBAAAB | 4 |
| BBAABA | 4 |
| BBABAA | none |

The two ends agree, but a budget of one cannot connect them. Modulo 3 there is no clean endpoint. Raise precision from one ternary digit to two, using modulus 9, and the two clean components reappear. Increasing precision changes which comparisons are accessible even with the operations fixed.

The [Python checker](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/fa7eee8cae5ec6b8a51da8d2e3d3283370454de9/notes/applied-atg/path_cost.py) calculates residues directly, enumerates the schedule graph and searches at increasing collision budgets. It checks 36 cases with $2\le n\le7$ and moduli 3, 5, 7, 9, 11 and 25. The proof above supplies the general argument. Neither the proof nor its translation into a higher type theory has been checked in Lean.

## From squares to cubes

For three pairwise independent operations, the exchanges

```
ABC → BAC → BCA → CBA
ABC → ACB → CAB → CBA
```

are two surfaces with the same boundary. In a cubical model containing a cell for their joint independence they are the two halves of the boundary of that cube. A certificate for the cube should say why the three operations can coexist and why the two derivations agree. Pairwise denotational equality alone does not install that higher rule. How much extra precision or workspace does checking the cube require?

## Literature and open work

* [The HoTT Book, Chapter 2](https://homotopytypetheory.org/book/) develops paths and higher identities. [Riehl and Shulman](https://arxiv.org/abs/1705.07442) give a directed type-theoretic setting. [AnTT](https://github.com/anthropics/rattle/blob/main/antt/README.md) is an implementation reference for cubical proofs.
* [Lawvere](https://tac.mta.ca/tac/reprints/articles/1/tr1abs.html) connects categories and generalized distances. [Grandis](https://arxiv.org/abs/math/0604506) already equips paths with weights. [Directed topology in concurrency](https://www.sciencedirect.com/science/article/pii/S030439750600274X) studies permitted executions geometrically.
* [Chambers, de Mesmay and Ophelders](https://arxiv.org/abs/1711.00788) study optimal homotopies. Our charge counts colliding prefixes instead of the geometric length of an intermediate curve. [Guiraud and Malbos](https://arxiv.org/abs/1011.0558) develop higher-dimensional rewriting and coherence.
* [Calf](https://arxiv.org/abs/2107.04663) and [Decalf](https://arxiv.org/abs/2307.05938) provide precedents for reasoning about cost alongside behavior.

Weighted paths, higher rewriting and minimax comparisons have established literatures. The proposed contribution to investigate is the arithmetic filtration of execution spaces and its behavior under tensor operations. No priority claim is made for the strip-walk calculation.

**Next investigations.** Determine the components when the two legs have different multipliers. Compare the minimum height for a pair of tensor computations with that for each separately. Find a case where minimizing area forces a larger height. Test whether a change of integral basis preserves the result when the observation is transported along with it. For each conjecture, specify which summaries a compiler may erase.

[[Experiments for TensorScript]] · [[The intrinsic cost of consistency]] · [[From internal observation to arithmetic]]
