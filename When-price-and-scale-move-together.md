*Lead 8 of 12 · [[Arithmetic tensor dynamics]] · Research note, 19 December 2026*

What if the price of a digit falls as the tensor grows? Fix $c,\gamma>0$ and put $z_n=cn^{-\gamma}$, eventually below one. For an integral matrix with valuation polynomial $A(z)=a_0+a_m z^m+O(z^{m+1})$, where $a_0,a_m>0$ and $m\ge1$, the normalized cost is

$$
H_n=\frac{R_{z_n}(T^{\otimes n})}{a_0^n}
=\left(\frac{A(z_n)}{a_0}\right)^n.
$$

Taylor expansion gives $\log H_n\sim(a_m/a_0)c^m n^{1-m\gamma}$. Thus $H_n$ tends to 1 above $\gamma=1/m$, to $\exp((a_m/a_0)c^m)$ at equality and to infinity below it. Even in the last case $H_n^{1/n}\to1$. The rate loses the transition.

## A sufficient test beyond matrices

Suppose a flattening of an integral tensor has valuation polynomial $A$ and an explicit integral product list has cost polynomial $B$. If both start with the same $a_0+a_m z^m$ through order $m$, exactly the same trichotomy follows. Indeed

$$
A(z)^n\le R_z(T^{\otimes n})\le B(z)^n.
$$

The first inequality uses the same flattening at every site and Smith reduction. The second tensors the list. The logarithmic bounds agree to leading order. Neither equality at fixed price nor a classification of optimal lists is needed.

For example take the three-slot tensor $e_{111}+p^m e_{222}+p^{m+1}e_{133}$. Flatten along the first slot. The rows have disjoint supports and contents 1 and $p^m$. The coordinate list adds the higher term. The limiting critical value is $e^{c^m}$ even though the first flattening omits a whole product. Here another flattening gives the exact price.

If $a_0=0$, first factor out the common power of $p$ and record its cost separately. If there is no positive exponent there is no such transition.

**Open in this programme.** Can incompatible optimal lists at different powers produce a critical exponent other than the reciprocal of an integer? Specify a common normalization first. In particular one cannot replace the residue rank of a power by the power of the residue rank without proof. See [[Reading the cheapest digits first]].

[[Two exact arithmetic transitions]] computes a moving-precision limit for two Gaussian graph hierarchies. Its observable is the truncated Smith profile. The optimized tensor price of Paper III remains a distinct question.
