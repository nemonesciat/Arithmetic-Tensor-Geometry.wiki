# Prevalence and diversity of arithmetic growth

*[[Paper XI One tensor orbit three arithmetic spectra]] · [Sections 8–9](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xi-feedback.pdf#page=7)*

**Prevalence** asks how often a primitive input gives a transcendental rate under normalized Haar measure. **Diversity** asks how many different fractional rates can be distinguished at a specified precision. We have two explicit separations.

## The same prevalence allows different counts

In five variables at two, pad each indicated core by independent fourth powers to five coordinates. Take all primitive inputs.

| Quartic core | Number of occupied bins | Prevalence |
|---|---:|---:|
| Fourth powers alone | 1 | 0 |
| Ternary countdown | Asymptotic to $0.54433\,n^{3/2}$ | $6/31$ |
| Binary two-branch quartic | $3\cdot2^{n-1}$ | 0 |
| Two iterates of the original binary quadratic | $4^n$ | 0 |

The last row uses a simpler maximal example than the coupled one in [[Counting distinguishable arithmetic outputs]]. A primitive padding coordinate forces rate zero. In the countdown row both padding coordinates must be even and the primitive core must have unequal orders. The conditional probability is $(1/4)(7/8-1/8)/(31/32)=6/31$. For the last row, padding divisible by four lets the entire binary interval through.

Replacing the last row's padding by the ternary countdown keeps the full circle and gives positive prevalence, since a primitive nonflat ternary block wins whenever the binary block is even.

## The same spectrum allows different prevalence

Let $H_i=x_i(2x_i^3+x_{i-1}^3)$, $D_r$ diagonal with entries $2^{r_i}$ and $H_r=D_r^{-1}HD_r$. All lifts for nonnegative integer weights are integral and have identical fractional spectra. On primitive inputs outside the null coordinate planes the only rational case is when all shifted valuations equal $m=\max_i r_i$.

$$
\mu_{H_r}=1-\frac{2^{-(3m-\sum_i r_i)}}{7}.
$$

Compare $(t,t,t)$ with $(0,0,3t)$. The two diagonal changes have the same determinant. The relative conjugacy has determinant one and preserves the independent-slot tensor orbit. The prevalence changes from $6/7$ to $1-2^{-6t}/7$. The conjugacy changes the sampling lattice. An integral unimodular change of variables would preserve the primitive distribution.

The same set of possible values can thus describe quite different experiments. A natural next object is the distribution on the spectrum obtained by sampling starts, with a specified lattice and probability measure.
