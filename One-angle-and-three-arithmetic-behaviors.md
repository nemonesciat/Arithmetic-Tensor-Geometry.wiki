# One angle and three arithmetic behaviors

*[[Paper XIII Changing interactions]] · [Draft 2, Sections 8–10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xiii-changing.pdf#page=8) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/phase_memory.py)*

**Can a single integer interaction have chaotic real motion, local contraction and a transcendental rate?** Yes, with precise choices of what we observe. The circle attracts after removing positive scale inside a three-parameter family. The vertical output shrinks in the seven-adic metric. A normalized lattice index reads the history of the angle.

## Reproduce the experiment

Take $x_0=(2,11,0)$. Use the following three symmetric matrices as the output slices of $T_0$.

$$
\begin{pmatrix}2&-11&0\\-11&-2&0\\0&0&0\end{pmatrix},
\quad\begin{pmatrix}11&2&0\\2&-11&0\\0&0&0\end{pmatrix},
\quad\begin{pmatrix}0&0&-1\\0&0&2\\-1&2&0\end{pmatrix}.
$$

At each step take $L=T(x,-)$, then apply $L$ to the state and to every output column of the tensor. There is no gain parameter. Combine the first two coordinates as a complex number $z$ and put $\ell(z)=2\,\mathrm{Im}(z)-\mathrm{Re}(z)$. The iteration closes on the two quantities

$$
z'=z^3,\qquad d'=\ell(z)d^2,\qquad (z_0,d_0)=(2+11i,1).
$$

The upper two slices are complex multiplication followed by multiplication by $z$. The last slice is its original matrix multiplied by $d$. The last coordinate of the state stays zero, so a state-only measurement misses this entire contraction.

## Three readings of one history

1. **Real direction.** Write $u=z/|z|$ and $h=d/|z|$. Then $u'=u^3$ and $h'=\ell(u)h^2$. Initially $\sqrt5|h|=1/5$ and each step at least squares the bound. The circle $h=0$ attracts this orbit. Tripling is mixing with dense periodic points. The chosen angle never repeats and angular perturbations grow locally by a factor of three per step. Density of this particular angle orbit is open here.
2. **Local direction.** The first block stays invertible over the seven-adic integers. The vertical output tends to zero seven-adically. Its valuation is exactly the valuation of the index of the combined lattice.
3. **Arithmetic time average with geometric weights.** Let $D_n=v_7(d_n)$. Every step doubles $D_n$ and adds the current angular valuation. The limit is

$$
\lim_{n\to\infty}2^{-n}D_n=\frac13+\sum_{j\ge0}\frac1{2^{6\cdot7^j}-1}=0.34920634920657656\ldots
$$

The angular observation is $5\,\mathrm{Im}((2+i)^{3^m-1})$ at step $m$ starting from one. Its valuation adds one at every even step, then another at multiples of 6, another at multiples of 42, then 294, and so on. This is a sampled Lucas sequence. The nested denominators and positive tails give transcendence by Roth's theorem.

## Two controls

Replace the last slice's coefficients $(-1,2)$ by $(0,1)$ in the symmetric off-diagonal positions. The angular motion is unchanged. The seven-adic rate becomes zero. This shows that the choice of observation matters even when the entire observed real angle sequence is fixed.

Multiply the initial pair instead by seven. The entire pair now tends to zero seven-adically, with a common factor $7^{3^n}$. Remove this factor before measuring the intrinsic index. The original example already has contraction in the third direction without adding a common factor.

## Why use three coordinates?

Section 10 excludes a finite positive rate at this normalization for full-rank binary families linear in the current complex state with exact cubing. In that class the combined determinant divisor is a fixed integer times the squared radius. The unrestricted binary problem remains open.

**Next experiment.** Can the contracting direction feed back into the angle while preserving the exact arithmetic formula? [[Paper XIV Memory and angle]] solves the feedback problem for another system and leaves the simultaneous arithmetic question open.
