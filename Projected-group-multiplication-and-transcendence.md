# Projected group multiplication and transcendence

**Follow-up.** [[Paper VIII Realizing operations and growth by deletion]] gives a diagonal mask with Liouville growth on a scaled input family. Its free-input limit is one.

*[[Finite groups as tensors]] · Research draft for review*

**Yes.** A fixed integral linear projection $P$ with $P^2=P$ can make $u\mapsto P(u^2)$ have transcendental normalized coefficient growth in a finite cyclic group ring. Even zero-one matrices suffice. Projection here can merge, copy and discard coordinates. Pure deletion is a stricter question below.

For a polynomial state take the minimum $p$-adic valuation over all group coordinates and polynomial coefficients and divide by $2^n$ at depth $n$. We use the written theorem of [[Paper I Transcendental coefficient growth]] for the map

$$
Q_i(X)=X_i(p^{s_i}X_i+p^{s_{i-1}-1}X_{i-1}),\qquad s=(1,3,B),\quad B\ge30.
$$

Indices are cyclic. Write $L_B$ for its Liouville limit. Every construction below uses the same projection at every depth.

## Eleven labels, any prime, free inputs

Work additively modulo eleven, retaining the three tags $a=(1,3,8)$. Their doubles are $(2,6,5)$ and the sums $a_i+a_{i-1}$ are $(9,4,0)$. These six labels are distinct and disjoint from the tags.

Fix the three tagged basis vectors under $P$. Send $e_{2a_i}$ to $2p^{s_i}e_{a_i}$ and $e_{a_i+a_{i-1}}$ to $p^{s_{i-1}-1}e_{a_i}$. Kill the remaining labels. The image is fixed pointwise. Squaring $\sum_i X_i e_{a_i}$ and projecting gives $2Q$, because each mixed pair occurs twice. By homogeneity its depth-$n$ iterate is $2^{2^n-1}Q^{\circ n}$. The answer is $L_B+v_p(2)$.

## Thirty-three labels, one fixed zero-one projection

Identify $C_{33}$ with $C_{11}\times C_3$. Encode $u_i$ by the fiber $(u_i,u_i,0)$ at tag $a_i$. Call this injection $E$. To read row $i$ of an arbitrary state, add

- position zero at tag $a_i$,
- all three positions at tag $2a_i$,
- position zero at tag $a_i+a_{i-1}$.

Call the readout $R$ and put $P=ER$. Then $RE=I$ and $P^2=P$. The square of a packed fiber contributes $(u_i^2,2u_i^2,u_i^2)$. The two mixed orders contribute $2u_i u_{i-1}$ at position zero. Hence

$$
R((Eu)^2)_i=2u_i(2u_i+u_{i-1}).
$$

Set $p=2$ and $D=\mathrm{diag}(1,4,2^{B-1})$. Substitution gives $R((EDX)^2)=2DQ(X)$. Starting at $EDX$ the state at depth $n$ is exactly

$$
2^{2^n-1}EDQ^{\circ n}(X).
$$

Packing preserves coefficient minima and $D$ shifts them by between zero and $B-1$. The limit is $1+L_B$. One fixed operator yields a family by varying the starting lattice. **The lattice matters.** With unrestricted $EX$ the inner map $u_i(2u_i+u_{i-1})$ reduces to a monomial map modulo two with nonzero iterates, so the answer is exactly one.

## Zero-one projection with unrestricted image coordinates

Here is a general realization argument. Given any homogeneous quadratic map $H$ with nonnegative integer coefficients in $r$ variables and $r$ outputs, choose tags whose unordered pair sums including doubles are distinct and avoid the tags. Powers of three starting at one work in a sufficiently large cyclic group. Add a cyclic fiber of size $2h-1$. Encode each variable by repeating it on positions $0$ through $h-1$ of its tag. Read position zero at each original tag for the retraction.

On a pair-sum fiber, the convolution multiplicities before counting the two mixed orders are

$$
1,2,\ldots,h-1,h,h-1,\ldots,2,1.
$$

Every integer from zero to $h^2$ is a subset sum. In sorted order each new entry is at most one plus the sum of earlier entries, so attainable intervals overlap or touch. For each output independently, select positions totaling twice the desired square coefficient or once the desired mixed coefficient. Choose $h$ large enough. Read those positions in addition to the original retraction and repack. Each matrix entry is zero or one, even when different outputs select the same position. The composite is idempotent and the induced square is $2H$. The two cyclic orders can be made coprime by choosing a sufficiently large prime tag modulus.

For $H=Q$, $p=2$, $B=30$, use the eleven tags' ambient group above with $h=65536$ and fiber order 131071, coprime to eleven. This gives a cyclic example with independent variables on the whole image. The zero-one condition alone imposes little expressive restriction once copying and merging are allowed.

## Where transcendence cannot occur

If the projected product is associative, ordinary powering in the image reduces to a fixed multiplication matrix for each fixed initial element. For polynomial inputs use the Gauss valuation on the rational function field of the inputs and the same Jordan argument as in [[The growth spectrum of a group]], applying the matrix to the initial vector on its cyclic span. A projection onto a subalgebra has this property.

If $P$ commutes with all left translations on the integral group ring then $P(x)=xP(1)$. Its trace is the group order times the identity coefficient of $P(1)$. An idempotent has trace equal to its rank, so the only possibilities are zero and identity.

For a pure coordinate mask retaining $S$ in an abelian group at two, start with independent variables on $S$. Modulo two a monomial follows the deterministic path $g,2g,4g,\ldots$ until it exits. Distinct starting variables prevent cancellation. A cycle inside $S$ forces zero growth. Without a cycle every coefficient is even by depth $|S|$, forcing normalized content at least $2^{-|S|}$ thereafter, possibly infinity. The arithmetic nature of a finite positive limit remains the next question.

## Scope and verification

Projected products occur in [Huang's work on Norton algebras](https://arxiv.org/abs/2101.05711), using orthogonal projection of entrywise multiplication. Our projection is generally oblique and acts after convolution. We claim no literature priority.

[Lean transfer proof](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Projected.lean) verifies the sparse fiber calculation, retraction and all-depth identity. Its sparse formula is written explicitly using the three possible left tags. The step from full convolution to that formula and the coefficient-valuation bridge are written arguments. [Independent finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/observations.py) use full pairwise multiplication on the occupied coordinates.
