*Volume III · [[Properties of tensors and questions]] · [Paper VI, draft 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vi-probes.pdf) · 19 December 2026*

**Singular follow-up.** [[Paper VII Singular quartics and the cost of learning]] gives an exact cost when the congruence neighbourhoods are subgroups. Order and tangent cone alone do not determine the cost.


[Download the offline replay](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/learning.html) · [[Illustrated guide to the six papers]]

## Can geometry tell us the minimum cost of learning?

**Yes, under explicit observation rules.** Three objects enter the answer. Which tensors could we have started with? Which ones count as the same answer to our question? Which measurements are allowed to distinguish them?

For example, let a tensor have two binary entries $a,b$. If the observer can only inspect individual entries, learning $a$ costs one call and learning $a+b$ modulo two costs two. Each property takes just one bit to record. Allowing the input $(1,1)$ makes the second property cost one call. The relative position of the observation directions and the property matters.

## When counting the fibres is enough

The **profile** of a tensor lists the answers to every allowed query. A **fibre** consists of all tensors with that same profile. Think of the possible tensors as points. A question partitions the remaining points, and its answer determines which part we keep.

Suppose the starting set is a translate of an additive subgroup of coefficient arrays modulo a power of two. Each query is linear in those coefficients and returns a capped valuation. If there are $N$ arrays and every fibre has the same size $B$, the exact deterministic worst-case cost of learning the profile is

$$
D=\log_2(N/B).
$$

Indeed an answer imposes a linear congruence, so the remaining points still form a translate. Each informative query maps these points uniformly onto an ideal. Exactly half give the smallest possible valuation. Thus we can always at least halve the population, and the adversary can always retain half. A complete answer leaves precisely one fibre. The argument applies to a property when its equivalence classes coincide with these fibres.

**A price for prior knowledge.** In the normalized three-odd-entry family of [[Seventeen adaptive questions]], $N=2^{8(H-1)}$ and $B=4$. Given the parity pattern the price is $8H-10$ for $H\ge2$. At cap three this gives 14 queries. Without the promise the exact worst case is 17. In the unrestricted problem the fibres have different sizes and the counting formula above cannot simply be reused.

## When the geometry of zeros gives a price

At any prime suppose an unknown tensor varies in $r$ independent coefficient directions from a known residue class. Its readout can also depend on other unknown coefficients. We want only the $r$ target parameters, each with $H-1$ free digits. Suppose we can find $r$ paths of inputs such that

1. Each starts at a zero modulo the prime and varying the path parameter changes the value to first order.
2. The unwanted terms vanish along the whole path.
3. Evaluating the target directions at those starting points gives an invertible matrix modulo the prime.

The exact cost is then

$$
D=(p-1)r(H-1).
$$

On each path precisely one of the next $p$ digits lifts a root. Try at most $p-1$ possibilities and infer the last one if necessary. The lifted roots give a linear system for the target. This also gives a way to find useful questions without searching the entire grid.

**Why fewer calls cannot work.** Fix the unwanted coefficients. Answer with the smallest cost still possible. At each step the discarded possibilities are the surviving points of a single congruence class, possibly empty. At the end these classes cover the parameter group except for one point. Adding the surviving singleton and applying the [Lettl–Sun coset-cover theorem](https://arxiv.org/abs/math/0411144) forces the stated number of calls. The covering theorem is established literature. Its use here and the matching geometric construction are submitted for review.

## A family at every odd prime

Start with $tz(ty+xz)$, fix the coefficient of $t^2yz$ at one and vary the other eight coefficients within their known residue classes. Three roots on the first coordinate line, two on the second and three on the remaining curve detect all eight directions. The exact depth is $8(p-1)(H-1)$. [The script](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/learning.py) constructs inputs forcing every final digit choice. At cap six it recovered the arrays in 80, 160, 240 and 400 calls for primes 3, 5, 7 and 11.

This is a promised family. For unrestricted odd-prime forms it supplies a lower bound. A matching general upper bound remains open.

## Next investigations

- **Singular zeros.** When first derivatives vanish, which higher-order terms replace the invertible evaluation matrix?
- **Unequal fibres.** Can the way fibres intersect the available congruence classes predict the extra price beyond a counting bound?
- **Restricted information.** What happens when unwanted directions disappear only at the starting point and return under lifting?

See [[Why 108 fixed questions suffice]], [[Tensor Space workshop on adaptive observation]] and the [Lean scope](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/memory-review.md). These are draft arguments pending review.
