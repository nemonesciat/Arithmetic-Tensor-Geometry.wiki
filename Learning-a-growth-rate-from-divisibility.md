# Learning a growth rate from divisibility

*Paper X · [Section 20](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-x-instability.pdf#page=26) · [[The geometry of learning tensor properties]]*

Fix the ternary countdown of [[Open regions of transcendental growth]]. An unknown primitive input determines a rate. We want its first $n$ base-$d$ digits, $n\ge2$. Let $N(n)$ be the count in [[Counting distinguishable arithmetic outputs]] and let $b$ be its base-two logarithm rounded up.

| Allowed question | Worst-case answers | Degree four, 1,000 digits |
|---|---|---:|
| Arbitrary yes/no partition of possible outputs | $b$ | 15 |
| Divisibility of one input coordinate by a chosen prime power | Between $b$ and $b+4$ | 15–19 |
| Value of one rate digit at any chosen position | Exactly $n$ | 1,000 |

**Why reading digits is expensive.** One nonzero unit gives all ones. The start $(1,p^j,0)$ gives one zero at position $j$ with positions numbered from zero. On the all-ones transcript every unread position can still conceal a difference, even if digits beyond the target have been queried.

**Why divisibility helps.** Three unit tests recognize flat starts or orient the gaps as $(0,h,c)$ with $c>0$. Orders at least $n$ can be clipped at $n$. The first zero fixes $h$. The possible second zeros are ordered by $c$ and determine the rest. For each $h$, let $w_h$ be the number of possible nonflat prefixes in that group. These weights decrease weakly with $h$.

Assign consecutive aligned binary intervals of lengths $2^{-\ell_h}$ with $\ell_h$ the rounded-up base-two logarithm of $(N(n)-1)/w_h$. The addresses give an ordered decision tree. Every split is a threshold on $h$. Once the group is known, balanced thresholds on $c$ finish the job. Rounding and the initial tests cost at most four answers above the counting bound.

This compares **answer counts**. One divisibility test may require many input digits, and reading a distant rate digit may itself be expensive. Section 21 of draft 5 gives two pricing laws.

## Charging for the digits inspected

With reuse, pay the largest threshold per coordinate. The minimax total lies between $n$ and $n+2$. On the start $(1,p^h,0)$ distinguishing $h=n-1$ from $h=n$ requires testing threshold $n$. In the upper bound, once the first gap is known, stop inspecting the second as soon as it cannot place a second zero in the prefix.

With fresh payment, pay the threshold again for each query. The total is $n\log_2 n-n\log_2\log_2 n+O_d(n)$. The lower bound uses first gaps close to $n$. For the upper bound first separate first gaps of order at most the square root of $n$. Only these can require learning the second gap. Group possible large orders into descending blocks and search inside the selected block. See [the proof](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-x-instability.pdf#page=27).

[Check the code lengths and counts](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/output_growth.py) · [Lean gap lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/OutputGrowth.lean)
