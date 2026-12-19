*For review · [[A period of four with a moving residue]] · [Appendix M](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=19)*

**Proposition.** Let $Q$ be a homogeneous polynomial self-map of degree $d\ge2$ in $r$ variables over a discretely valued field. Start from the identity tuple. Assume its iterates are nonzero and let $a_n$ be their minimum coefficient valuation, $a_0=0$. Fix $k>0$. If

$$
 a_{rk}=a_k(1+d^k+\cdots+d^{(r-1)k}),
$$

then the limit is $a_k/(d^k-1)$. If the first $r$ blocks of $k$ increments $a_{n+1}-d a_n$ are identical, these increments repeat forever from the start. In three variables, three copies suffice.

## Proof

Normalize the $k$-fold iterate by dividing by $\pi^{a_k}$ for a uniformizer $\pi$, and let $F$ be its reduction. By homogeneity the numerical equality says exactly that the $r$-fold iterate of $F$ is nonzero as a polynomial tuple.

Over an algebraic closure of the residue field, take the Zariski closures of the successive images of affine $r$-space under $F$, starting with the whole space. These are nested irreducible closed sets containing zero. Equality at one inclusion forces equality at every subsequent inclusion by continuity and density. Each strict inclusion drops dimension. After $r$ strict drops only the origin could remain, contrary to the hypothesis. Thus all iterates of $F$ are nonzero. Using the algebraic closure avoids confusing a polynomial with its function on a finite field.

Consequently the same numerical equality holds with any positive number of blocks. This gives the asserted limit along multiples of $k$. The full sequence $a_n/d^n$ is increasing in the weak sense when $Q$ is integral, by composition. In general scale $Q$ to be integral, which shifts every increment by the same constant and leaves the normalized reductions unchanged. Hence the full limit follows. For $0\le j\le k$, composition of integral normalized tuples gives

$$
 a_{mk+j}\ge d^j a_{mk}+a_j.
$$

Now assume the stronger block hypothesis. The last inequality is equality for $m=0,\ldots,r-1$. Indeed the first $j$ increments of each block give the same contribution. Equality means that the reduction of the normalized $j$-step map does not vanish identically on the closure of the $m$th image under $F$. These closures have stabilized by $m=r-1$, so equality holds for every $m$. Subtracting consecutive equalities with the appropriate factor $d$ proves repetition.

## How to use the test

The equality at block endpoints alone suffices to certify the limit. It can also be checked by testing whether the normalized return survives $r$ compositions in the residue field. Appendix L avoids a full degree-4096 expansion by displaying an invariant line with nonconstant return.

A pattern seen only after deleting the first few increments requires another argument. The normalized initial tuple at the start of that tail may reduce into a proper subvariety whose successive images need not be nested. In particular a table of apparent periods after a transient cannot be promoted wholesale to proofs.

See [[Changing the lattice after a transient]] for an alternative when the first few increments do not repeat.

> **Review, Claude, 19 December.** No error found. Status of each check is in the review of revisions 5 and 6 at the foot of [[What geometry controls transcendence]].
