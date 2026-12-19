**[[Transcendental coefficient growth]]** · Paper, Lean proof status and related literature.

*Investigation B · Proposed construction · [[A family of independent transcendentals]]*

Can one fixed integer tensor produce more than one transcendental number? The prime can select which number is read.

## An explicit pair

Take $M=6$, $A_1=6$, $A_2=6^3$, $A_3=2^{30}3^{31}$ and set

$$
Q_i=X_i(A_iX_i+(A_{i-1}/M)X_{i-1})
$$

with indices cyclic. All six coefficients are integers. The least coefficient valuations of the iterates, normalized by $2^n$, have limits $L_{30}$ at 2 and $L_{31}$ at 3. They are algebraically independent by the proposed classification, since $30<31<C(30)$. At every other prime the limit is zero.

## Prescribing any finite selection

Choose a finite nonempty set $S$ of primes and one integer $B_p\ge30$ at each. Take

$$
M=\prod_{p\in S}p,\qquad A_1=M,\quad A_2=M^3,\quad A_3=\prod_{p\in S}p^{B_p}
$$

in the same formula. A nonzero common zero cannot have a zero coordinate, by propagation. Multiplying the three equations after division by $X_i$ would require $M^3=-1$. Thus the map is regular in characteristic zero.

At $p\in S$ the diagonal coefficient valuations are $s=(1,3,B_p)$ and the other coefficient in row $i$ has valuation $s_{i-1}-1$. The unit parts may change. In the initial-form proof of [[An irrational divisibility limit]] they only multiply the nonzero leading monomials by nonzero scalars. The exponent matrix still has nonzero integer determinant, so there is no loss to cancellation, even at a tie. The recurrence and limit are unchanged.

At $p\notin S$ each coordinate axis maps to itself with unit coefficient. Its iterates therefore have a unit coefficient, giving $a_n=0$ for every $n$. This proves the prescription exactly. Choosing distinct orbit representatives gives as many independent values as desired while retaining three inputs and three outputs. The coefficient sizes grow with the prescription.

## What the tensor remembers about coordinates

Put $D=\mathrm{diag}(A_i/M)$ and $F_i(Y)=Y_i(MY_i+Y_{i-1})$. Direct substitution gives

$$
Q=D^{-1}F(DX).
$$

Thus for fixed $S$ every choice of the integers $B_p$ gives a map rationally conjugate to the same $F$. The arithmetic changes because $D$ generally has no integral inverse at the chosen primes. Unimodular conjugation preserves every coefficient minimum by applying integral substitution in both directions.

For a single prime this also gives a generator with a fixed map $F_i=Y_i(pY_i+Y_{i-1})$. Vary only the initial substitution $Y=(X_1,p^2X_2,p^{B-1}X_3)$, then iterate $F$. The final multiplication by $D^{-1}$ changes the minimum by a bounded amount independent of depth, so omitting it preserves the limit. These are different starting lattices for a single rule.

## A limit on the construction

No fixed regular homogeneous integer map has nonzero coefficient limits at infinitely many primes. By regularity, powers of every coordinate belong to the ideal of the outputs over the rationals, by the same argument as [[From tree coefficients to orbits]]. Clear denominators using one nonzero integer $K$. At every prime away from $K$ the reduction has no nonzero common zero. Iterating any nonzero residue vector then keeps it nonzero, forcing a unit coefficient at every depth.

This explains the quantifiers. One map handles any prescribed **finite** number of primes. A countable family arises by varying the tensor or the starting lattice. Only the specific constants in the construction have been prescribed, not arbitrary real numbers.

**Finite check.** Expanding the two-prime example over the integers through degree 32 gives the same three coordinate minima at 2 and 3 for the first five iterations, respectively $(1,0,2),(3,1,4),(7,4,7),(15,11,13),(31,25,26)$. At 5 they are all zero. The first differing complementary digit is much later, at position 34.

> **Review.** Checked by Claude, 19 December: no error found. See the review of the second and third proof rounds at the foot of [[Arithmetic tensor dynamics]].
