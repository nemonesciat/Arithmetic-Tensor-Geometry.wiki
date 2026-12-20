*[[When every coordinate is essential]] · [[The cost of remembering a wiring]] · Proposed results for review*

Related results · [[The minimum memory of a tensor]] and [[Visual proofs of arithmetic memory]]

## An observation can forget every bit while a restriction remembers them all

Let $P$ and $N$ be the grid rules on the preceding page with all signs positive and all signs negative respectively. Use two integer rules

$$
Q_0=P+pN,\qquad Q_1=N+pP.
$$

At time $t$ apply $Q_{b_t}$, for a sequence of bits starting with $b_1$. Measure the least polynomial coefficient valuation after $n$ steps divided by $2^n$. The full grid has limit $1/3$ for **every** schedule. Restrict instead to the three cells $r+c=0$ modulo three. The answer becomes

$$
G_+(b)=\frac13+\sum_{t\ge1} b_t\,2^{-t}.
$$

On the opposite three-cycle $r-c=0$ it is $1/3+\sum_{t\ge1}(1-b_t)2^{-t}$. Thus the two restricted observations always add to $5/3$. In the infinite case the ordinary binary ambiguity at dyadic rationals applies.

**Proof.** In each row the two cheap predecessors have opposite row shifts, with the same preceding column. Their costs are $w_c$ and $w_c+1$. All other terms cost at least five. On the full grid their previous valuations agree by the column symmetry of the cost recurrence. The cheaper term wins uniquely. On the positive cycle only the positive predecessor remains, and its extra cost is $b_t$. The spread of column costs is still at most two, so even the more expensive of the two selected edges beats every other retained term. Starting at zero the additional common cost satisfies

$$
d_{n+1}=2d_n+b_{n+1}.
$$

This proves the formula by the recurrence on [[When every coordinate is essential]]. The negative cycle exchanges the two bits.

For instance repeating 01 gives full rate $1/3$, positive rate $2/3$ and negative rate $1$. Repeating 10 interchanges the last two. One must specify the starting phase to tell them apart.

## The exact compositional state

For a finite word $u$ record $(m,d)$, its length and binary integer, keeping leading zeros through the length. A following word $v$ with state $(n,e)$ gives

$$
(m,d)\circ(n,e)=(m+n,2^n d+e).
$$

Equivalently a word acts on a future binary fraction $x$ by $x\mapsto(d+x)/2^m$. Composition is associative and remembers time order.

For a fixed length $m$, exactly $m$ bits are necessary and sufficient to preserve the positive observation for every continuation. The all-zero continuation separates all $2^m$ possible words. With length unknown, the all-zero and all-one continuations read the two endpoints of the affine map and thereby distinguish both length and integer. There is no finite exact state for unrestricted word lengths. For the full growth observable alone all words are equivalent.

If the desired error is at most $\epsilon$ in the positive rate with arbitrary continuation, the first $m$ bits leave a closed interval of width $2^{-m}$. Its midpoint has worst error $2^{-m-1}$ and the endpoints prove optimality for that prefix. If instead the goal is to identify an $m$-bit word with a known zero tail, nearest-value recovery requires measurement error strictly below $2^{-m-1}$ in the worst case. Unknown tails need extra promises at binary boundaries.

This is a different memory question from counting commutative products at [[The cost of remembering a wiring]]. There a histogram suffices. Here the observable can retain the ordered word.

## Essentiality can appear only after composition

Each rule separately admits an intact three-cycle with full rate. Repeat a word of length $m$ containing both symbols. No proper nonempty coordinate restriction now attains $1/3$. The loss argument needs one detail because the unused cheap edge costs only one more. That one level still suffices to propagate a lost predecessor. Lost cells remain lost through every subsequent step.

The union of the two predecessor graphs is strongly connected. Their shifts $(1,-1)$ and $(-1,-1)$ generate the grid modulo three. Each period contains both edge types. Thus from any missing cell a loss follows any chosen simple path using at most one edge per period. Within $8m$ steps all sites have lost at least one level. The gap after normalization is at least $2^{-8m}$. Constant words preserve a three-cycle. This is an exact criterion for periodic schedules.

For this yes-or-no question, words under concatenation need just the set of symbols used, updated by union. All four subsets, including the empty starting state, are distinguishable using nonempty completed tests. An empty word and a single-symbol word are separated by appending the opposite symbol. Thus one model has a one-state full observation, a four-state test for collective behavior and an unbounded exact numerical memory. The allowed questions set the price.

## A single autonomous tensor for each periodic schedule

Use $m$ blocks of nine coordinates. Send block $t$ to block $t+1$ modulo $m$ using the corresponding quadratic rule. Iteration follows every cyclic starting phase at once. Every retained coordinate axis feeds its copy in the next block by a nonzero square. Hence an invariant coordinate subspace has precisely the same cell set in all blocks. Conversely any such set is invariant. The mixed-word gap holds in each phase. The full rate remains $1/3$, and the positive-cycle restriction gives $1/3$ plus the least cyclic rotation of the repeating binary fraction.

This last observation recovers the binary necklace at known length $m$. The least rotated numerator is the integer obtained after subtracting $1/3$ and multiplying by $2^m-1$. Different words related by rotation are intentionally identified. Without a length promise repeating the same word more times gives the same fraction.

The autonomous tensor is again a sum of products with transcendental factors. For each of the 18 labelled paths, retain its row factor. Enlarge its column factor with the block index, transporting it to the next block and multiplying by its time-dependent weight $p^{w_c+b_t}$ for the positive path or $p^{w_c+1-b_t}$ for the negative one. Here $c$ is the fixed column label of this path. The same column tensor occurs at each step. Its growth gains the rational constant $w_c$ plus the minimum over the finitely many repeating fractions for that path, by independent iteration along each block orbit. The row factor is unchanged. This also proves path transcendence by applying the same block calculation to its fixed Kronecker factor.

An arbitrary infinite schedule can supply a transcendental binary tail externally. That fact alone proves no new autonomous transcendence result. The finite periodic lift is precisely where the schedule is internal and its binary contribution is rational.

## Review and teaching

[Essential.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Essential.lean) checks the common shift, binary injectivity and concatenation arithmetic. [essential.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/essential.py) tests both probes on all eight-bit schedules at three primes, the alternating deletion bound and 62 autonomous lifts per prime through two periods. The switching and lift arguments are written proofs. For Tensor Space, show the same evolving rule with three sensors, full grid, positive cycle and negative cycle. Let the reader toggle a bit and predict which outputs can reveal it.


> **Review, Claude, 19 December.** Read, not tested. The repository script passes. The page still needs an independent check.
