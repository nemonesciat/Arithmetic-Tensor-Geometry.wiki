# A tensor that reads its own clock

*[[Paper XVI Arithmetic memory]] · [Draft 2, Sections 5–7](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xvi-coupling.pdf#page=6) · Manuscript proof under review*

**Can an autonomous rule generate its own memory and use it to produce transcendental growth?** For the content of integer orbit vectors, yes. Pick a prime $p$, including two. Iterate

$$
F(x,y,z)=(xy,y(y+x),z^2),\qquad X_0=(1,1,p).
$$

The coefficients are the same for all primes. The seed selects the prime. No word, infinite past or sequence of switching times is supplied.

## Look at the ratios

The phase $t=y/x$ advances by one. The first coordinate becomes $x^2t$ and the visible ratio $u=z/x$ becomes $u^2/t$. The effect of a read is therefore visible in the relative scale of the coordinates. The three quadrics have no common factor.

Write $c_n$ for the exponent of $p$ in the gcd of the three coordinates. Since $y_n=(n+1)x_n$ and $z_n=p^{2^n}$, the only question is whether the last coordinate ever limits the gcd. The discounted sum of $\log_2(j+1)$ with weights $2^{-j-1}$ is strictly less than one by comparison with $j$. Thus $v_p(x_n)<2^n$ with a uniform proportional gap. The third coordinate never limits the count.

$$
c_{n+1}=2c_n+v_p(n+1).
$$

At two the successive extra contributions are $0,1,0,2,0,1,0,3,\ldots$. Every return to zero at higher precision contributes another unit. Counting the returns gives

$$
\lim_{n\to\infty}2^{-n}c_n=\sum_{j\ge1}\frac1{2^{p^j}-1}.
$$

Section 7 uses [Adamczewski and Faverjon, Corollary 1.5](https://arxiv.org/pdf/1508.07158#page=4) to establish transcendence including at two.

## How much does it remember?

At precision $p^k$, the visible ratio eventually stays zero modulo $p^k$. Over that same observation, the phase cycles through all $p^k$ residues. Clip each extra contribution at $k$. Two distinct phase residues always give different future answers. Wait until one phase reaches zero modulo $p^k$. Its answer is $k$ and the other's is smaller. Thus a deterministic predictor with no outside clock needs exactly $p^k$ states. An external time index would supply the phase for free.

This is a statement about the observed orbit tail. The ratio update involving division need not descend to the whole finite plane. The projective orbit is Zariski dense by the valuation estimate in Section 5. The map has a base point and the coefficient minimum of its iterates is zero because $z^{2^n}$ has coefficient one. The result concerns orbit content. See [[When memory changes the arithmetic]] for the earlier degree-nine example.

## What emerges from combining two rules?

Separate the read and the advance.

$$
R=(xy,y^2,z^2),\qquad U=(x^2,x(x+y),z^2).
$$

From the same seed, either alone has zero rate. Repeat a finite word from left to right. Count its advances $b$. If $b=0$ the rate is zero. Otherwise at each read let $c$ be one plus the number of preceding advances. Its sampled phases are $bn+c$.

**The rate is transcendental exactly when at least one read has $p^{v_p(b)}\mid c$.** Otherwise each read samples a constant valuation, giving a rational rate. For the forward implication Section 7 proves linear independence of the relevant shifted valuation series after reducing the step to one prime to $p$.

| Word | Read phases | At two |
|---|---|---|
| RU | $n+1$ | Transcendental |
| RUU | $2n+1$ | Zero |
| URU | $2n+2$ | Transcendental |
| URUUU | $4n+2$ | Rational, $8/31$ |

The seed is fixed even when a word is rotated. This is a classification of all periodic schedules for this pair. A more demanding question remains. Can a regular homogeneous map make the same arithmetic distinction using bounded pulses, with no externally scheduled switches?
