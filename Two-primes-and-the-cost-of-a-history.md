# Two primes and the cost of a history

*[[The geometry of resource exchange]] · [Paper XVIII, Section 10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xviii-resources.pdf#page=9)*

How much does a second prime save? For the experiment in [[The price of restricting the seed primes]], take two distinct odd primes. At least one must be three or five modulo eight, otherwise the pulse prefix 110 cannot be realized.

Let $H_m$ be the least worst-case primitive height covering all allowed histories at horizon $m$. Write

$$
h_m=\frac{\log_2(1+\log H_m)}m .
$$

For one compatible prime this tends to one. For every compatible pair the new manuscript proves

$$
\liminf h_m=\frac12,\qquad \limsup h_m=1-\frac1\omega .
$$

The first equality settles the price along infinitely many horizons. The second isolates the unsolved arithmetic input to the all-horizons price.

## A lattice behind the experiment

Choose signs so the generators $u,v$ are five and one modulo eight and four respectively. Consider the lattice of integer exponent pairs satisfying

$$
u^a v^b\equiv1\pmod{2^m}.
$$

Its index is $2^{m-2}$. Let $\lambda_m$ denote its shortest nonzero Euclidean length. The two independent exponents let us use a planar area argument. Extending the shortest vector to a reduced basis gives a covering bound. Taking determinants with that same vector gives the reverse bound. Section 8 compares covering every odd residue with covering the pulse words. Together they yield

$$
h_m=1-\frac{\log_2\lambda_m}{m}+O\left(\frac{\log m}{m}\right).
$$

The shortest direction must change infinitely often. A fixed direction would eventually require its exponent multiplier to double at every step. At a switch two independent short vectors bound the area of a fundamental cell, forcing the shortest length to be comparable to the square root of the index. These are the cheap horizons.

The remaining quantity $\omega$ is the limsup of $v_2(u^av^b-1)/\log_2\|(a,b)\|_2$ as exponent length grows. Excellent approximations to one create unusually short lattice vectors. Those can make the remaining independent direction expensive. For three and five we have not established $\omega=2$.

## More than two primes

[Section 14](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xviii-resources.pdf#page=14) treats any $s$ distinct odd primes with a compatible generator. In the exponent lattice the relevant length is now the smallest radius containing $s$ independent vectors, the last successive minimum. Its binary logarithm divided by $m$ gives the height exponent up to an error of order $(\log m)/m$. For $s\ge2$ the lower limit lies between $1/s$ and $1/2$. Equality with $1/s$ for every larger family remains open here.

The [finite computation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/rank_cover.py) finds, at horizon ten, worst-case word heights of 244,140,625 for three and five, 5,625 after adding seven, and 539 after adding eleven. The tensor remains binary throughout.

[Exact checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/exchange.py) use integer lattice reduction through horizon 256 for three pairs. These test the implementation and finite inequalities. They cannot decide a limiting exponent.
