For $k\ge3$ primes, label the first world's vertices by even subsets of $k$ indices and the second's by odd subsets. At prime $p_i$, impose a common residue on all vertices containing index $i$. Each world has $2^{k-1}$ vertices.

Toggle one omitted index. This exchanges even and odd vertices while preserving every visible membership. Thus every proper collection of these primes can be matched with a single labeling. When all primes must agree there is no match. Separate partial matches must not be joined using shared vertex labels, since that would change the experiment.

**Why this size?** Let $f(u)$ be the difference of the counts of each membership word. Forgetting bit $i$ forces the two counts with that bit flipped to cancel in the difference. It follows that $f$ is an integer multiple of the parity sign. A nonzero difference requires at least $2^{k-1}$ vertices on each side. This minimum concerns the one-block-per-prime model.

The alternating pattern is related to [trades in design theory](https://arxiv.org/abs/1810.02296). The use here is to build congruence orders with a precise hierarchy of shared labels. See [[Paper XXIII Can internal observers tell two worlds apart]], Theorem 4.
