# Symmetry and the cost of a pair table

*[[Finite groups as tensors]] · Research draft for review*

Suppose we know the simultaneous conjugation action of $G$ on ordered pairs. The unknown answer is any Boolean function invariant under this action. Each question asks for one entry, and we want the complete table.

**Exact cost.** Take one representative per orbit. Conversely, an unqueried orbit could be flipped without affecting the transcript. Thus even adaptive exact recovery needs

$$
\frac1{|G|}\sum_{g\in G}|C_G(g)|^2
=\sum_{[g]}|C_G(g)|
$$

questions, by counting fixed ordered pairs and then grouping by conjugacy class. Here $C_G(g)$ denotes the centralizer. For abelian groups there is no saving at all. This oracle already supplies the symmetry action. Discovering an unknown action is a different learning problem.

## A Mathieu computation

The natural action in [[A sporadic group without a dense tensor]] gives ten conjugacy classes for $M_{11}$. Summing their centralizer sizes yields **8,043 orbits on 62,726,400 ordered pairs**. This is the exact query count for the arbitrary invariant Boolean table above.

For the structured observable given by the order of a commutator, the [check script](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/observations.py) takes a simpler computational route. Fix a representative of each first-coordinate class, enumerate all second elements and weight by the first class size. This evaluates 79,200 pairs, with no need to construct a table of pair orbits.

| Commutator order | Ordered pairs |
|---|---:|
| 1 | 79,200 |
| 2 | 1,409,760 |
| 3 | 4,276,800 |
| 4 | 8,727,840 |
| 5 | 14,968,800 |
| 6 | 11,547,360 |
| 8 | 14,192,640 |
| 11 | 7,524,000 |

The first row independently equals group order times class count. The histogram counts each ordered pair, including identities. The 8,043 lower bound need not apply to the commutator observable, since its values satisfy additional identities. [[Reconstructing algebra from questions]] explains why the answer model matters.
