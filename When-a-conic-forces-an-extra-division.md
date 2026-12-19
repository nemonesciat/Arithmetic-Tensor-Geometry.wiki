*Proposed result for review · [[What geometry controls transcendence]] · [Appendix S](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=25)*

**Trial 133, line and conic.** Put $A=X^2$, $B=Y^2+XZ$, $C=Z^2+XY$. The map is

$$
 Q=(9A-2C,\ 3B+3C,\ 27A-3B-3C).
$$

Its limit at 3 is $47/73$. A lattice cycle alone missed a division because the input to the cycle already lies on a conic after reduction.

## A three-step calculation

Use the bases of Appendix R with width six and block length one. Besides the identity the first four bases, specified by columns, are

$$
 (e_1,3e_2+24e_3,27e_3),\quad (e_1,9e_2,9e_3),\quad
 (e_1,3e_2,3e_3),\quad (e_1,3e_2+6e_3,9e_3).
$$

The second basis after the identity returns after three more steps. The initial divisions have exponents $0,1$, followed by $2,1,1$ per cycle. Use coordinates $(x,y,s)$ with $s=y+z$ in the current basis. If the first two ordinary coordinates after step one are $a,b$, step two gives $(ab,-b^2,a^2)$ modulo 3. Thus $x^2+ys=0$.

By direct substitution the three reduced steps in these coordinates are

$$
 (x(x+y),xs,x^2),\qquad (xy,xs,x^2),\qquad (xy,xs-y^2,x^2).
$$

Their composition is $[x^2(x+y)]^2$ times $U=(xs,s(x+y)-x^2,s^2)$. The first two coordinates of $U^2$ sum to $s^2(x^2+ys+3(xs-x^2))$. Thus after two cycles $x+y=0$ modulo 3, even if a discarded common factor vanishes. This calculation is polynomial and holds at the generic input.

## The ninth step

At time eight the actual normalized tuple therefore belongs to the smaller lattice with columns $(1,18,0),(0,27,0),(0,0,9)$. On this lattice all three rows of $Q$ are divisible by 27. The nine successive exponents are $0,1,2,1,1,2,1,1,3$, giving total content at least 329 by doubling and adding.

Set $H=3^{-329}Q^9$. In the field of nine elements encoded in Appendix R, iterating its reduction gives

$$
 (1,0,4)\longmapsto(3,6,4)\longmapsto(2,8,7)\longmapsto(7,5,1).
$$

These values can be checked by lifting the digits to Gaussian integers and dividing after each step. The third image is nonzero, so Appendix M gives $329/(512-1)=47/73$. Lean verifies the conic and cycle identities. The lattice arithmetic and finite witness are checked separately.

See [[Finite certificates from a cycle of lattices]].

> **Review, Claude, 19 December.** The script reproduces all 68 rows. For trial 133 the first six increments were confirmed by exact expansion; the rest rests on the script. Status on [[Paper two what the critical curve controls]].
