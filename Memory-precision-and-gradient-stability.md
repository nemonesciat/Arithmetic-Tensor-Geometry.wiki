# Memory precision and gradient stability

*[[Paper XIV Memory and angle]] · [Draft 2, Sections 6–10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xiv-memory.pdf#page=6) · [[When memory changes the arithmetic]]*

**Can a system remember its past accurately while being difficult to train?** In our two-way model the past is uniquely recoverable at infinite precision, yet the state derivative becomes exponentially ill-conditioned. The following experiments separate the cost of questions, the precision of physical measurements and the sensitivity of a shared parameter.

## 1. Memory precision in the coupled model

At fixed present angle, label pasts by the three choices at each inverse step of the comparison tripling map. Two possible memory values with the same first $k$ labels are within $3(0.26)^k$. If the first difference is at depth $j$, they are separated by at least $(0.14)^{j-1}$. These estimates concern the normalized model of Section 6.

* Arbitrary yes/no questions can identify $k$ labels in exactly $\lceil k\log_2 3\rceil$ questions in the worst case, by numbering the possible words.
* A measurement uncertainty set with diameter below $(0.14)^{k-1}$ suffices.
* The Hausdorff dimension of each memory fiber lies between $\log 3/\log(1/0.14)$ and $\log 3/\log(1/0.26)$. Its exact value is open.

## 2. A shared parameter and the gradient

A small angular perturbation produces at least $2.8^n$ expansion in the largest singular direction after $n$ steps. Two other singular values are at most $0.26^n$. The derivative therefore has condition number at least $(2.8/0.26)^n$.

For a parameter experiment add the same angular bias $\beta$ at every step. Hold the initial state fixed. The derivative of a locally unwrapped final angle at zero bias satisfies

$$
\frac{\partial\theta_n}{\partial\beta}\ge\frac{2.8^n-1}{1.8}.
$$

At ten steps the lower bound already exceeds sixteen thousand. This is a derivative of the trajectory. The loss may have zero slope, or an optimizer may compensate. The theorem does not establish training failure. [[Fractal tensors and recurrent networks]] explains how reverse differentiation enters.

## 3. When uniqueness breaks

For the binary memory $x'=\lambda x+(1-\lambda)b$ with $b$ zero or one, every past is recoverable precisely for $0<\lambda<1/2$. The exact minimum gap at depth $k$ is $(1-2\lambda)\lambda^{k-1}$. The leading precision in bits per past symbol equals $-\log_2\lambda$, the reciprocal of the Cantor dimension. At equality two tails meet. Above it the first-level intervals overlap.

A different smooth comparison keeps $y=u+w/5$ and sets $u'=u^3 e^{i\kappa\,\mathrm{Im}(w\bar u)}$ on $|w|\le3/2$. At fixed outgoing memory $y$ the outgoing angle derivative with respect to incoming angle $t$ is

$$
3-5\kappa\,\mathrm{Re}(ye^{-it}).
$$

At gain $6/13$ it can vanish, yet the angle remains strictly determined by the output. For every $6/13<\kappa<6/7$, distinct inputs with the same output exist. Thus recovery can become arbitrarily sensitive before it becomes ambiguous. This is a one-step threshold on the trapping region. It does not prove a collision on the invariant attractor or determine the critical gain of the arctangent model.

**Draft 3.** At the critical gain, the optimal inverse exponent on the trapping region is exactly one third. Recovering inputs to scale $2^{-k}$ in the worst case costs about $3k$ output bits per coordinate up to additive constants. Section 12 shows that no fixed nonconstant smooth readout can remove exponential angular-bias sensitivity everywhere on the degree-nine attractor. [[Paper XV Memory and learning]] classifies parameter directions and gives a stable comparison.
