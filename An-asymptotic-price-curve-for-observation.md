A one-copy experiment has a cost and a benefit. How much do we miss if we only repeat the best one-copy experiment?

In $r$ copies of an $N$-site connected graph order let $a$ be the binary logarithm of the least denominator, and $b$ the negative binary logarithm of the retained fraction. Consider all points $(a/r,b/r)$. Allow larger budgets and smaller promised benefits, then take the closure. The upper boundary $F(x)$ gives the best asymptotic selection rate at budget $x$.

$$
H(\lambda)=\lim_{r\to\infty}\frac{1}{r}\max_S(b-\lambda a),\qquad
F(x)=\inf_{\lambda\ge0}(H(\lambda)+\lambda x).
$$

Least denominators multiply on product masks because cleared primitive numerators stay primitive under tensor products. Selection benefits add. Repeating blocks and padding with full masks proves the limit, and mixing block lengths gives convexity. Supporting lines recover the boundary. At zero budget the connected graph slice bound supplies a finite supporting slope.

**What the curve determines.** It determines comparisons by inclusion of these closed two-resource regions and the exponential norm price at every finite $q\ge1$:

$$
\lim_{r\to\infty} C_q(r)^{1/r}=2^{(\log_2 N-H(q))/q}.
$$

This is a restricted comparison inspired by [Fritz](https://arxiv.org/abs/1504.03661), [Christandl, Vrana and Zuiddam](https://arxiv.org/abs/1709.07851) and [Zuiddam](https://arxiv.org/abs/1807.00169). Completeness for general tensor conversion and the semiring axioms of a Strassen spectrum have not been established.

For the four-site star $H(\lambda)=\max(0,2-\lambda)$. For the 100-site example $H(2)$ is strictly positive although the one-copy value vanishes. See [[When two copies beat separate measurements]] and [[Paper XXIII Can internal observers tell two worlds apart]], Theorem 8. Theorem 10 gives the entire curve in [[Why pairs suffice at every depth]].
