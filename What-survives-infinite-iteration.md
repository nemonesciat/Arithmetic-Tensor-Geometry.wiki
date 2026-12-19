# What survives infinite iteration?

*18 December 2026 · [[Volume III research]] · Short note for review*

Can an orbit stay bounded while its sensitivity escapes to infinity?

## A matrix that remembers a derivative

Start with $X_0=0$ and iterate $X_{n+1}=X_n^2+C$. Write $f_0(c)=0$ and $f_{n+1}(c)=f_n(c)^2+c$. Then $X_n=f_n(C)$. For $C=cI+N$ with $N^2=0$, polynomial expansion gives

$$
X_n=f_n(c)I+f_n'(c)N.
$$

At $c=-2$ the scalar orbit goes $0,-2,2,2,\ldots$ while its parameter derivative goes $0,1,-3,-11,-43,\ldots$ and thereafter obeys $w_{n+1}=4w_n+1$. Thus any nonzero such $N$ makes the matrix orbit unbounded. A Jordan block of size $m$ similarly records derivatives through order $m-1$, divided by factorials.

## Is the matrix parameter set connected?

**Yes, over the complex numbers in each fixed size.** Here is a short argument to check. Use Jordan form $C=P(D+N)P^{-1}$ with $D$ diagonal. If the orbit is bounded, every diagonal parameter lies in the ordinary Mandelbrot set $M$. Replace $N$ by $tN$ for $0\le t\le1$. For every positive $t$ this is a fixed similarity change, so boundedness survives. At zero the diagonal orbits are bounded directly.

Thus every admissible matrix meets a connected family $P\,\mathrm{diag}(M^m)P^{-1}$ by a continuous path. Each such family is connected by the classical connectedness of $M$ and contains the zero matrix. Their union with all the paths is connected. This argument needs no path-connectedness assumption on $M$.

## Let a tensor choose the multiplication

For a complex bilinear map $B$ represented by a three-index tensor, start at $v_0=0$ and iterate $v_{n+1}=B(v_n,v_n)+c$. Let $M_B$ contain the parameters for which this orbit stays bounded. Convergence is unnecessary. In several variables we make no identification with connectedness of a Julia set.

Try $(x,y)\mapsto(y^2+a,x^2)$. Then $x_{n+2}=x_n^4+a$. The even and odd subsequences follow the same quartic orbit one step apart. The slice $c=(a,0)$ therefore gives exactly the quartic Multibrot set.

**Next question.** For symmetric $B$ on two complex coordinates with $B(v,v)\ne0$ whenever $v\ne0$, must the full parameter set $M_B$ be connected? First check the literature on homogeneous polynomial maps and marked orbits. A disconnected slice alone would not settle this. Compare the derivative growth at the boundary with [[What the third and fourth derivatives remember]]. No link to the Riemann hypothesis is established.

Classical background: [Lau and Schleicher on Multibrot sets](https://www.math.stonybrook.edu/theses/thesis94-2/part1.pdf). No priority claim.
