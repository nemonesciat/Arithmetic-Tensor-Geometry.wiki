# What a Fourier basis costs

*[[Finite groups as tensors]] · Research note 5 · 19 December 2026*

The complex block decomposition in [[Group tensors in the asymptotic spectrum]] looks free if every invertible linear change of coordinates is allowed. What if every possible block answer must decode integrally?

Work over a splitting extension of the $p$-adic numbers with valuation ring $O$, normalized by $v(p)=1$. Choose a stable lattice for each irreducible by summing the translates of an initial full lattice. In a lattice basis every representation matrix is integral. For $x=\sum_g a_g e_g$ encode $X_\rho=\sum_g a_g\rho(g)$.

## Exact uniform loss for this decoder

The least valuation of a nonzero scalar clearing all inverse denominators on arbitrary integral block tuples is $v_p(|G|)$. Indeed,

$$
a_g=\frac{1}{|G|}\sum_\rho d_\rho\,\mathrm{Tr}(\rho(g^{-1})X_\rho).
$$

To check the identity on $x=e_h$, the numerator is the trace of left translation by $g^{-1}h$ in the regular representation, since each irreducible occurs with its dimension as multiplicity. The permutation has no fixed point unless $g=h$, when every point is fixed. This proves sufficiency. For necessity take one in the trivial block and zero elsewhere. Every coefficient is $1/|G|$.

The quantifier matters. Encoded integral inputs already decode exactly. The loss concerns arbitrary errors or answers in the full product of block lattices. For $C_4$ and $C_2^2$ the uniform loss is two binary digits for both, although their modular subranks differ.

## The next price question

For an allowed lattice of errors $E$, take the minimum of the numerator valuations over its generators and all $g$. Subtract this minimum from $v_p(|G|)$ and clip at zero to obtain the loss in valuation units. This follows by linearity, with a generator attaining the worst case. If only whole base-$p$ digits can be purchased, round up.

Which restrictions on errors are preserved by the next multiplication? A lattice closed under errors alone need not absorb cross terms with an encoded input. Test the left and right products as well. This connects the price to the permissible transformations in [[The minimum memory of a tensor]].
