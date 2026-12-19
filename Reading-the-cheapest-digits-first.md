# Reading the cheapest digits first

*Lead 11 of 12 · [[Arithmetic tensor dynamics]] · Research note, 19 December 2026*

The research agenda has one immediate obstacle. Before asking how a price changes with scale we need to know how much of it can be read from finite data. Here is a proposed answer for cheap digits at any fixed scale.

## A series from finite congruences

Fix a nonzero integral tensor $T$ over $V=\mathbb Z_{(p)}$ with $D$ coordinate entries. A primitive product has a unit entry. A list writes $T$ as a finite sum of primitive products times powers $p^j$, with integer exponents. Its price is the sum of $z^j$. Use the infimum $R_z$ of [[When the price has no minimum]].

Among exact lists with no negative exponents minimize the number $b_0$ at exponent zero. Keeping this count fixed, minimize $b_1$ at exponent one, then $b_2$, and continue. Each finite prefix is attainable by construction. No single finite list is presumed to realize the infinite sequence.

**Proposed proposition.** For $0<z<1/(D+1)$,
$$
R_z(T)=\sum_{j\ge0} b_jz^j,\qquad 0\le b_j\le D.
$$

**Proof.** Keep a list realizing the previous choices and remove all terms of exponent at least $j$. The remainder to be supplied is divisible by $p^j$. Its coordinate expansion needs at most $D$ products, proving the bound. In particular $b_0$ is exactly tensor rank modulo $p$, since a residue decomposition lifts with a divisible remainder.

A negative exponent alone costs at least $1/z>D$, whereas a coordinate list costs at most $D$. For an integral list differing first at $j$ the excess there is at least $z^j$. The entire later tail of the proposed series costs at most $Dz^{j+1}/(1-z)<z^j$. Thus every list costs at least the series. Conversely realize a prefix through $j$ and replace the rest by at most $D$ coordinate terms of exponent at least $j+1$. Their price tends to zero. This proves equality of infima. In fact the omitted cost after an optimal prefix is at most $Dz^{j+1}$.

## How to test it

Compute the prefix through $j$ over $V/p^{j+1}$, minimizing counts in order. Enumerate primitive factors and at most $D$ terms per layer. Every congruence solution lifts to rational integral factors, then an exact coordinate correction above the cutoff. Conversely any optimal prefix reduces to such a solution. Reoptimize the factors at each stage. Freezing a particular residue decomposition could give a false answer.

For matrices the counts are Smith multiplicities by the flattening bound and uniqueness of power series. For $C_{-1}$ at 5 the series is just 2 although no rational finite list attains that cost. Termination and rational attainment are different questions.

**Next tests.** Can the sequence have infinitely many nonzero counts for a rational tensor? Is there a useful lower bound on the valid price interval for $T^{\otimes n}$? Substituting $D^n$ here gives an exponentially shrinking guarantee. It cannot justify the polynomial price scales of [[When price and scale move together]].

**Update.** [[Why the cheapest digits stop]] bounds the total count by the number of coordinates, settling the termination question subject to review.

> **Review.** Checked by Claude, 19 December: no error found. The review, with a reformulation of the open question as a statement about convergent sums over the p-adic integers, is at the foot of [[Arithmetic tensor dynamics]].
