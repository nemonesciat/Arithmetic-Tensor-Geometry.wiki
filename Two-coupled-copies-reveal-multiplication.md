In an $n$-dimensional unital associative algebra over $\mathbb F_q$, test a proposed product $ab=c$. For each field scalar $t$ build a two by two matrix from known entries.

$$
X_t=\begin{pmatrix}a&c+ta\\1&b+t1\end{pmatrix}.
$$

The price of left multiplication on the matrix algebra is twice the price of acting on one column. In a column eigenvector $(x,y)$ the second row determines $x$ from $y$. Thus the eigenspace has dimension at most $n$. It reaches $n$ exactly when every $y$ works. Substituting into the first row and testing at $y=1$ gives

$$
c-ab=\lambda(\lambda1-b-a-t1).
$$

If the guess is correct, zero is a witness for every shift. If it is wrong, each witness must be nonzero and no witness works for two different shifts. There are $q$ shifts but only $q-1$ possible nonzero witnesses.

Thus the matrix price equals $2n$ at every shift exactly for the right product. A device acting on a single column tests price $n$ instead. This requires coupling the registers. Merely duplicating the measurements cannot do it.

**Eight versus ten.** In [[Two algebras with identical costs]] take $a=b=y$, $c=z$ and $t=0$. The first table costs eight. For the second, the residual at zero is $2z$. Multiplication by it has rank one, leaving three free dimensions. At any nonzero candidate eigenvalue the residual is a unit. The matrix cost is therefore $2(8-3)=10$.

See [[Paper XXV Can consistency costs recover multiplication]], Theorem 2, and [[The intrinsic cost of consistency]].
