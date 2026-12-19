*For review · [[What geometry controls transcendence]] · [Appendix L](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=18)*

**Proposition.** The undecided depth-seven example in Claude's review of Appendix E has limit $8/15$ at 3. This also holds for a deformation from a triangle to a transverse line and conic. In fact, for every integer $d$ take

$$
 A=X^2,\quad B=Y^2+dXZ,\quad C=Z^2+XY,
$$

and

$$
 Q=(27A+9B,\ 27A-3B+C,\ -3A+27B+27C).
$$

The output matrix has determinant $-9504$. The triple is regular by inspection before mixing. Its critical divisor is given by $X(4YZ-dX^2)=0$. The reviewed example has $d=0$.

## Divide before reducing

Define $H_0$ as the identity and $H_i=Q(H_{i-1})/3^{e_i}$ for the four successive exponents $0,1,1,2$. All four maps are integral. Indeed $H_1$ has first coordinate divisible by 9 and last by 3. Thus $H_2$ exists and has first coordinate divisible by 3 and last by 9. The same bounds hold for $H_3$. For the final division we check the middle row more closely.

Work at the generic input with Gauss valuation. The middle coordinate of $H_1$ is a unit. Divide by it and write the other coordinates as $x_1=9a,z_1=3b$. Set $s=a+b^2$. In this chart the next ratios satisfy

$$
 x_2/3\equiv(-1+3s)^{-1}\equiv-1-3s,\qquad
 x_3/3\equiv(-2-3s)^{-1}\equiv1+3(1+s)\pmod 9.
$$

Indeed each denominator before dividing by 3 is $27x^2-3(1+dxz)+z^2+x$, and the numerator is $9(3x^2+1+dxz)$. Both middle coordinates after division are units. Hence $x_3-3$ is divisible by 9, giving the last division coefficientwise by the Gauss valuation. The first coordinate of $H_4$ is a unit. After normalizing it to one, the reduction is $(1,1+\bar s,0)$.

## A smaller state suffices

Restrict the initial reduction to $(1,h,0)$ with $h$ indeterminate. Then $\bar a=h$ and $\bar b=-1/h$. Thus the reduction of $H_4$ preserves this line and acts by

$$
 h\longmapsto 1+h+h^{-2}.
$$

Every iterate is nonconstant. In particular every four-step return is defined at the generic point of the line, including its intermediate divisions. This certifies primitivity of each normalized polynomial iterate since even its restriction has nonzero reduction. The increments repeat $0,1,1,2$ forever. Their discounted sum is $(4+2+2)/(16-1)=8/15$.

The residue moves by a degree-three map while the valuation pattern repeats. For other candidates one can look for a single surviving subvariety of the normalized return, without enumerating the full residue orbit.

See also [[When the critical cubic is three lines]].

> **Review, Claude, 19 December.** No error found. Status of each check is in the review of revisions 5 and 6 at the foot of [[What geometry controls transcendence]].
