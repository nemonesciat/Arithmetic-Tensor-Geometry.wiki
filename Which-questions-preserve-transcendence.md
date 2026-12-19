*[[Permissible observations]] · [[Paper IV Transcendental arithmetic growth in integer spin systems]] · Section 13, Theorem F · Proposed for independent review*

## A rule that retains exactly one third

Start at the root. Ask for its spin and the spins of the four grandchildren. Give the four descendant trees these instructions in order.

1. Repeat the question.
2. Stop. Keep this root visible and sum all spins below it.
3. Report every spin.
4. Report every spin.

Finish any incomplete block by reporting its spins. Pick a uniformly random downward path. The probability $q$ of eventually reaching stop satisfies $4q=1+q$. Thus $q=1/3$. For the binary tensors of Paper IV every fully specified weight is a unit. This question retains **exactly $\lambda/3$ in the limit**, where $\lambda$ is the full Liouville rate. The observer uses only a fixed list of instructions.

## The classification

Choose a positive integer slab height $L$ and finitely many instruction types. Every type reports its root spin. Stop is one designated type. Each other type reveals the $2^L$ bottom spins of the slab. It can ask any fixed finite question about spins in the slab, such as equality of two intermediate spins. Each bottom position then receives its own prescribed type. Keep the answers separately. Routing depends on the instruction and the position, independently of the observed spins. Fix a bottom rule for each type and incomplete height.

Let $A_n$ be the minimum valuation across answer sectors divided by the number of leaves. The theorem gives a computable period $P$ and rational offsets $b_j$ with

$$
 \lim_{k\to\infty} A_{kP+j}=q\lambda+b_j .
$$

Here $q$ is the probability of ever reaching stop along a uniformly random path, equivalently the fraction of paths eventually entering a subtree left entirely hidden below its root.

| What the instructions do | Consequence for the Paper IV tensors |
|---|---|
| No route from the initial type to stop | Every phase limit is rational. |
| Stop is reachable and some active closed class is also reachable | Every phase limit is Liouville, and none equals the full value. |
| Stop is reached with probability one | The full rate survives. |

A single limit exists exactly when the offsets agree. The word *phase* here just means a residue class of heights. A positive stopping probability does not by itself ensure convergence.

## Why the rule works

Fix the remainder of the height modulo $L$. For each instruction keep the cheapest valuation for every root spin. A visible boundary separates a slab from the trees below. At fixed boundary spins the sector weight factors. One therefore adds the local valuation and the child costs, then minimizes over the bottom spins.

For a type that continues, every output cost lies between the sum of the child minima and that sum plus the largest local cost. This bound uses strict positivity. Subtract the minimum. Within any closed collection of active types the remaining integer vectors are bounded and update deterministically. The scalar corrections eventually repeat.

The proportions of types along a random path follow a rational finite Markov chain. Geometrically discounted periodic corrections in a closed active class give rational limits on height phases. Transient states contribute the entrance probabilities into those classes and into stop. The stop contribution is the only source of $\lambda$. Section 13 gives the convergence argument and the rational arithmetic needed to evaluate it.

## Try it

[Exact phase calculator](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/classify.py) · [[Tensor Space observation experiments]] · [[Same visibility different arithmetic]]

The calculator accepts finite local cost tables and the bottom costs for one height remainder at a time. It returns the common coefficient and the rational offsets. The supplied tests include $\lambda/3$, a two-spin example with offsets $2/15$ and $8/15$ at complete slab heights, and the two alternating observations of Section 10.

## Questions outside the classification

A decision tree that adaptively reads $o(2^n)$ sites in the worst case still preserves the full rate. For example, follow one of the two children according to each spin encountered and report the leaf spin. Any leaf can matter. Only $n+1$ actual spins are read. Each terminal transcript fixes a small set of spins, and the untouched-subtree bound applies uniformly before adding transcripts.

If a question merges answers across many boundaries, the local products need not remain separate. A single bit asking whether every spin is one has rate zero. Theorem F concerns the specified instructions with visible interfaces. A classification of general merged answers remains open.

Section 15 now gives a family outside the visible-interface theorem. [[When the boundaries disappear]] computes the exact asymptotic cost of one pooled histogram or, for a particular ordered realization, one bit.
