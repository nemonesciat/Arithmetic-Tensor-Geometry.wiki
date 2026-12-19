# Which arithmetic details survive rescaling

*Lead 9 of 12 · [[Arithmetic tensor dynamics]] · Research note, 19 December 2026*

Two Smith polynomials $A=1+2z^2+z^5$ and $B=1+2z^2+7z^{13}+4z^{21}$ have very different values at 1. At $z=c/\sqrt n$ both $n$th powers approach $e^{2c^2}$. Which observation will distinguish them?

## Comparing two prices cancels everything they share

Normalize each polynomial by its positive constant term to get $U,V$. Suppose their first difference is $U-V=\delta z^k+O(z^{k+1})$ with $\delta\ne0$. Then
$$
\log(U/V)=\delta z^k+O(z^{k+1}).
$$
This follows by writing $U/V=1+(U-V)/V$ and expanding the logarithm. At $z=cn^{-1/k}$ the ratio of the two normalized powers tends to $\exp(\delta c^k)$. For the example $k=5$ and the ratio tends to $e^{c^5}$ even though each individual power diverges. At the original scale the ratio tended to one.

## A distribution at the critical scale

For $A=a_0+a_mz^m+\cdots$ give each slot weight proportional to $z^{e_i}$. At $z=cn^{-1/m}$ the chance of exponent $m$ is $\lambda/n+o(1/n)$ with $\lambda=a_mc^m/a_0$. The chance that any of the $n$ slots exceeds $m$ is $O(n^{-1/m})$ by a union bound. The number equal to $m$ has generating function tending to $\exp(\lambda(u-1))$ in variable $u$. Thus the total exponent tends in law to $m$ times a Poisson variable of mean $\lambda$.

This is a concrete sense in which microscopic differences disappear. It concerns a changing probability law. The Gaussian window in [[The critical precision]] uses fixed probabilities.

**Question.** For general tensors can one define a distribution independent of the chosen product list? Equal prices at one point need not give equal distributions. A proposed notion of universality must specify which measurements agree and at what scale.
