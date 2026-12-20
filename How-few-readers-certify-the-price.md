A reader for every linear functional would be exponentially many. Which smaller sets certify the full one-step cost for every linear transformation?

For dimension at least two the answer is a **strong blocking set** in the dual projective space. For every pair of independent vectors $v,w$ some reader must kill $v$ but not $w$. Equivalently the chosen points in every hyperplane span it. This suffices for the entire argument of [[The intrinsic cost of consistency]].

If a pair escapes, choose a linear action without eigenvectors over the base field sending $v$ to $w$, using extension-field multiplication in a suitable basis. The full price is $n$ symbols but the restricted readers can predict one step with the coset modulo the line through $v$, using $n-1$. The coset need not update.

[Alon, Bishnoi, Das and Neri](https://arxiv.org/abs/2305.15297) give explicit sets of size $O(qn)$. See Theorem 12 of [[Paper XXIV The cost of making a diagram commute]] for the application and a separate binary reversible result. The minimum for maintenance alone without a zero reader remains a research question.
