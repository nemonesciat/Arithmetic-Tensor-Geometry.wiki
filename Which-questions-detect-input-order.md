*[[Permissible observations]] · [[Paper IV Transcendental arithmetic growth in integer spin systems]] · Theorem G and Proposition 4, proposed for review*

Two ordered tensors may agree on every equal-input update $W(x,x)$ yet disagree on $W(x,y)$. A question detects this difference if the **exact weight of some answer** differs. Detectability and survival of transcendence are separate properties.

| Question | Can detect input order? | Full rate for Paper IV unit models? |
|---|---|---|
| What is the root spin? | No | Yes |
| Are all spins equal to 1? | No | No. One answer isolates a unit. |
| What are the two child spins in order? | Yes, for suitable tensors | Yes. This reads two sites. |

## A complete test at fixed height

Fix an answer event $E$ independently of the weights. For each configuration forget left versus right at each vertex and form a histogram $m$ of the types (parent spin, unordered child pair). For mixed type $t$ record $l_t$, the number of times the smaller child spin occurs on the left. Let $N_E(m,l)$ count configurations in the event with those statistics.

The weight of $E$ is the same for **all** ordered realizations of every common diagonal map exactly when

$$
 N_E(m,l)=N_E(m,0)\prod_{t\text{ mixed}}\binom{m_t}{l_t}.
$$

This condition must hold for every histogram and every possible orientation count. In the polynomial for the answer weight, the coefficients on the left count configurations. Dependence only on the sums of the two ordered variables forces exactly the binomial expansion on the right. Conversely that expansion expresses the polynomial through those sums. Testing all positive integer weights suffices by polynomial identity.

[Small-tree check](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/detect.py). At height two with three spins, the question asking only for the left child spin fails a binomial test with count 3 where 2 was required. A failure provides a witness of possible sensitivity. Two particular tensors may still agree on the event.

## A finite test across every height

Suppose a question is computed from the leaves upward by a finite list of states. At each vertex the state is a function of its spin and its ordered child states. The final answer is a function of the root state. Keep the partition counts indexed jointly by root spin and state. For two tensors these counts evolve together by a polynomial map $G$.

For every answer use the difference $f$ of its two readouts. Generate an ideal from all the polynomials $f,f\circ G,\ldots,f\circ G^h$. Once a step adds nothing, substitution preserves the ideal, so every later equality follows by testing the finite list at the seed. The Hilbert basis theorem guarantees eventual stabilization. Paper IV also gives the version with variable weights. This uses [Bojańczyk's Hilbert method for equivalence](https://www.mimuw.edu.pl/~bojan/upload/journalssiglogBojanczyk19a.pdf). The test may be computationally expensive.

An exact answer difference can disappear on taking a valuation, minimizing over answers or dividing by the number of leaves. [[Same visibility different arithmetic]] demonstrates a difference that survives all three operations.

**Experiment.** [[Tensor Space observation experiments]] provides two small ordered matrices to compare before studying the full tensor.

## Forgetting internal spins

On a binary tree of height two, take $W_{i;jk}=8+[i=j](2-j)$ on spins 0 and 1. Ask whether the left pair of leaves are both 0. The successful weight is 22120. Reversing every local pair of inputs gives 22068. The weights agree modulo four and differ modulo eight. Now ask whether either pair of sibling leaves are both 0. That event is preserved by every subtree swap. Its weight is insensitive to orientation by Theorem G. Both questions have the same output size and neither reads any internal spin.

See [[A language for observations]] for the kernel test after recoding and [[When the boundaries disappear]] for the rate problem.
