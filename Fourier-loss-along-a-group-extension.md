# Fourier loss along a group extension

*[[Finite groups as tensors]] · Research draft for review*

The worst denominator of inverse Fourier transformation cannot distinguish the two extensions of $C_2$ by $C_2$. The full list of integral losses can.

## A price for lifting the quotient

Let $N$ be normal in $G$. In characteristic zero, lift a quotient basis vector to the average of its coset. Multiplying two such averages gives the average for the product coset, since each target element occurs $|N|$ times. This is a multiplicative section of the group-ring quotient into the ideal with unit the average of $N$. Its denominator is exactly $|N|$ on a single basis vector. It is the unique linear section whose outputs are constant on cosets, by summing coefficients over each coset.

Thus with this symmetry requirement the cost is $v_p(|N|)$, even for a split extension. A group section in the split case gives another integral lift if symmetry is dropped. The price depends on what the lift is required to preserve.

## Four channels of Fourier loss

Work over the Gaussian integers localized at $\pi=1-i$, with $v_\pi(2)=2$. The ordinary character matrix takes group coefficients to their Fourier values. Smith exponents are the powers of $\pi$ on the diagonal after invertible integral row and column operations. They measure channel-by-channel divisibility requirements up to integral basis changes.

| Extension | Smith exponents | Worst loss in binary digits |
|---|---|---|
| $C_4$ | 0, 1, 3, 4 | 2 |
| $C_2^2$ | 0, 2, 2, 4 | 2 |

For the split group the two-by-two character matrix reduces by subtraction to diagonal entries one and two up to sign. Tensor two copies. For the cyclic group the entries are $i^{ab}$ for indices zero through three. The first exponent is zero. All entries reduce to one modulo $\pi$, while a two-by-two minor is $i-1$, giving second exponent one by the determinantal divisors. The inverse is the conjugate transpose divided by four. Conjugation preserves the valuation, so pairing smallest with largest exponents gives sum four, proving the table.

Thus the intermediate losses detect a change of extension even though the uniform cost in [[What a Fourier basis costs]] is identical. The exponents are measured over a common splitting ring. The next question is which extensions remain indistinguishable by the entire list.
