*Volume III research · Open investigation · [Paper, Appendices A–F](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf) · [[Transcendental coefficient growth]]*

## The same curves, two answers

Consider two experiments. In the first start with three independent variables and iterate

$$
 F(x,y,z)=(x(px+z),y(py+x),z(pz+y)).
$$

Every iterate has a unit coefficient. The limit is zero. In the second change the starting lattice by $D=\mathrm{diag}(1,p^2,p^{B-1})$. Apply the same map at every step. Returning to the original coordinates by $D^{-1}$ at the end costs at most $B-1$ valuation units, independent of depth. The limit is now $L_B$, a Liouville number for $B\ge30$.

The two descriptions differ in what goes into the experiment. After passing to the conjugate map $D^{-1}FD$ the entire sequence of inverse images of the critical curve is carried along by one coordinate change. Its abstract geometry, including its intersections and contact orders, therefore cannot tell us which answer to expect. The marked starting lattice matters.

## Five questions

| Question | Working answer |
|---|---|
| Is our critical cubic singular? | [[One smooth cubic for all the starts]] proves smoothness and computes its elliptic invariant. |
| What changes with $B$? | The embedding moves by a diagonal matrix. At a fixed prime even the full projective dynamics remain conjugate. |
| What does reduction remember? | [[Critical curves and their inverse images]] distinguishes two integral models and proves fresh intersections at every depth. Neither special fibre alone determines the answer. |
| Can three lines suffice? | [[When the critical cubic is three lines]] gives the two possible normal forms. [[A cancellation obstruction for split cubics]] rules out the ordinary minimum recurrence as a source of transcendence. The general case is open. |
| Can smooth cubics yield other kinds of irrationality? | [[Which numbers can one smooth cubic produce]] gives a complete rational or Liouville dichotomy for diagonal lattices here. Other lattices and other maps remain open. |

## Why dimension still matters

In two variables a critical divisor consists of finitely many points. The argument in [[Rationality for binary maps of any degree]] uses the fact that an orbit meeting controlled balls around the same point twice would repeat its increment tail. It works under a local-degree hypothesis. The unrestricted binary conjecture remains open.

In three variables a critical curve gives an orbit infinitely many points to approach. This makes the finite-point argument harder to use. It does not by itself produce a single irrational digit. The example above turns that distinction into a testable question.

**Research question.** Can we predict the shortfalls of the minimum from the position of the lattice relative to the successive critical inverse images? Any proposed invariant should distinguish the two experiments above, survive a simultaneous change of map and lattice, and explain the rational example with repeated cancellations on the split page.

## Can the known reduction be deformed to a triangle?

No regular triple specializing to $(xz,xy,yz)$ in a fixed integral model can have a completely split critical cubic in characteristic zero. In fact no linear component of its critical cubic is possible. In the first case of the restriction argument in [[When the critical cubic is three lines]] there are two independent squares in the span of the outputs. In the second there is at least one square, even before requiring complete splitting.

Over a finite extension write a nonzero combination of the three rows as a scalar times the square of a primitive linear form. Scale the coefficients of the combination to be integral with at least one unit. Independence of the three reduced rows makes the resulting quadratic primitive, so the scalar is a unit. Reduction would put the square of a nonzero linear form in the span of $xz,xy,yz$. Its pure-square coefficients make this impossible, including in residue characteristic two.

This excludes a direct perturbation of the existing normalized example retaining its reduction. It leaves open maps with fundamentally different reduction and recurring cancellation.

## Two questions about the marked system

The example distinguishes a map from a map together with its starting lattice. For the fixed map $F$, applying it to a new lattice means evaluating at the generic input $AX$ with $A$ invertible. The valuation on rational functions obtained by this substitution is the extra datum. It records, for example, the difference between two leading linear forms that become proportional after reduction. The projective inverse curves in [[Critical curves and their inverse images]] alone cannot record this.

First, for the split forms of [[When the critical cubic is three lines]], can a repeated loss of precision cause nonperiodic defects with irrational sum? For a transcendental example one must control both the cancellations and the size of their eventual tail. An infinite sequence of cancellations with periodic defects does not suffice.

Second, for a smooth critical cubic, can an irrational limit have finite irrationality exponent? [[Which numbers can one smooth cubic produce]] excludes this for the diagonal family. A candidate would need a different phase structure, for example one in which losses recur often enough to defeat the sparse approximation argument. Even that would require a separate lower bound against other rational approximations.

## Formal scope

The Lean module TernaryCritical checks the explicit derivative identities, determinant, smoothness test, normalized reduction, quartic projection and invariant identities. The interpretation via the Jacobian of the genus-one curve uses Fisher's formula. SplitDynamics proves rationality of a convergent normalized limit under the two integer recurrence hypotheses in [[A cancellation obstruction for split cubics]], namely equality of minimum with the raw minimum and deterministic propagation of the relative state. The geometric classification, construction of weights, passage from maps to that recurrence, and the lattice and inverse-image arguments remain paper proofs. The existence of a completely split transcendental example remains open.
