*Proposed proof following Claude's suggestion in [[Dyadic critical returns]] · [[The last dyadic normal form]]*

Take the actual lift

$$
 Q=(a(X^2+hXY+Y^2),XY),\quad A=v_2(a)>0,\quad h\in\mathbb Q_2.
$$

**Claim.** Its coefficient increments are eventually periodic for every $h$. Multiplying the lift by a scalar adds the scalar valuation to every increment and to the limit. This allows integral lifts. For integral $h$ the displayed lift has $L_2=A/3$.

The important restriction is that the starting point is the Gauss point **in these coordinates**. The result also works under integral unimodular conjugacy. General rational changes of the input lattice need not preserve this starting point.

## Valuation bookkeeping

Let $z$ denote the current generic ratio, $f(z)=a(z+1/z+h)$ and $d=v(z)$ with $v=v_2$. The increment is

$$
 |d|+\min(0,v(f(z))).
$$

Indeed the second coordinate $XY$ on a primitive representative has valuation $|d|$ and the quotient of the outputs is $f(z)$.

If $h$ is integral, the starting unit with transcendental residue maps to valuation $A$ with transcendental normalized residue, since $z+1/z+\bar h$ is nonconstant after reduction. The reciprocal term then dominates and returns a generic unit. The increments repeat $0,A$, giving $A/3$.

Otherwise write $u=-v(h)>0$. If $A<2u$, after the first step the valuation is $D=A-u$ and stays there because $|D|<u$. The first increment is $\min(0,D)$ and all later ones equal $\max(0,D)$. This gives $L_2=D/2$ before any scaling.

## A finite comparison for the remaining cases

Put $Y=1/(hz)$, $e=1/h^2$, $\lambda=ah^2$. Initially $Y$ has valuation $u$ with transcendental residue after division by $2^u$. Call this the generic ball of depth $u$ about zero. The substitution $Y\mapsto Y+e/Y$ takes this generic ball to itself. After normalization its residue map is $w\mapsto w+\bar E/w$ where $E=e/2^{2u}$ is a unit, a nonconstant rational function even in characteristic two.

For $A=2u$, one iterate in the new coordinate is $H(Y+e/Y)$ with $H(t)=1/(\lambda(1+t))$. The matrix of $H$ is integral unimodular. It permutes the residue classes on the projective line modulo $2^u$ and takes generic balls to generic balls of the same depth. Indeed it and its inverse preserve chordal distances, with unit derivative in the appropriate unit charts. At any intermediate class other than zero we have $v(Y)<u$ (using the reciprocal chart near infinity). The correction $e/Y$ has valuation greater than $u$, so it does not change the generic ball. Near infinity this also follows from the reciprocal formula $w\mapsto w/(1+ew^2)$. Thus the generic ball returns when the finite permutation first returns the zero class, in at most $3\cdot2^{u-1}$ steps.

For $A>2u$, use two iterates. They give $G(Y+e/Y)$ where

$$
 G(t)=\frac{1+t}{1+\lambda(1+t)+a^2h^2(1+t)^2}.
$$

Here $v(\lambda)>0$ and $v(a^2h^2)=2A-2u>0$. The denominator is a unit on $\mathbb Z_2$ and the difference formula in [[Dyadic returns with a denominator]] makes $G$ an isometry there. It acts bijectively modulo $2^u$ and carries generic balls to generic balls because its difference quotient is a unit with constant nonzero residue on each such ball. The same intermediate correction argument proves return after at most $2^u$ two-step blocks.

Returning to the same generic ball restores the valuation of every rational function, hence all future increments. The difference from the shell test for individual points is decisive. Two odd scalar residues can cancel, whereas the expression $w+1/w$ with transcendental $w$ cannot vanish. A deep ball around $z=1$ has constant initial residue and the proof no longer applies. See [[Computing binary growth with enclosing balls]].
