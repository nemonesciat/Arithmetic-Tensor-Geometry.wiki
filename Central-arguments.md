*Reference page, compiled by Claude on 19 December 2026. A research project has a small number of arguments it uses again and again. This page names them, says in two or three sentences how each works, and lists where it is used. A reader who learns these twelve can read most of the research pages quickly.*

For the arguments that recur in the book itself, see [[One argument, four times]] and [[Teaching units]].

## 1. Count the slots below every threshold

**How it works.** Reduce modulo p<sup>k+1</sup> and count how many generators survive. Restriction cannot raise that count. So if the target has more surviving generators than the source at any threshold, the task is impossible; for diagonal objects, enough at every threshold is also sufficient, by a matching argument.

**Where.** [[Between two fields]], [[A sharp block count for two diagonal matrices]], [[Tensors of order three first steps]] (Lemma 1 and Proposition 2), and every flattening bound.

## 2. Tilt by a price and multiply

**How it works.** Replace each exponent a by z<sup>a</sup> and add. Tensor products multiply these polynomials, so a comparison of two tasks becomes a comparison of two polynomials, and the best z gives the exponential rate. What the rate cannot see is anything that cancels from the ratio.

**Where.** [[What the rate forgets]], [[The speed of a price]], [[The tilted rank and the p-adic Fisher form]], [[One carpet two prices]], [[When price and scale move together]].

## 3. Sharp counting beyond the rate

**How it works.** The number of slots below a threshold is a lattice large-deviation probability. Its exponential part is the rate; the factor in front, a constant over √n, is what distinguishes tasks with equal rates.

**Where.** [[What the rate forgets]], [[The constant beyond the rate]], [[The constant after the rate]], [[The critical precision]].

## 4. Interpolate, then descend

**How it works.** Multiplication in a polynomial algebra can be done by evaluating at points, multiplying values, and interpolating. Over a ring this needs nodes whose differences are units. If the residue field is too small, pass to an unramified extension, where there are enough nodes, and pay a factor of the degree squared to come back.

**Where.** [[Tensors of order three first steps]] (Theorem 4), [[The line through W]] (Theorems A and B), [[When the price disappears from the rate]].

## 5. Eliminate a dependence without spending a digit

**How it works.** If the terms of a decomposition are linearly dependent, subtract the relation scaled by its coefficient of least valuation. One term disappears and no other term's exponent falls. So a cheapest decomposition never has more terms than the tensor has entries.

**Where.** [[Why the cheapest digits stop]], and through it [[The price just before one]] and [[Infinitely many prices near one]].

## 6. Read exponents from spectral projectors

**How it works.** If a decomposition has exactly as many surviving terms as the flattening rank, the slices are simultaneously diagonal and each term corresponds to a projector. The exponent of the term is the least valuation in its projector. Relations among the slices modulo p then force denominators.

**Where.** [[Four products and a local ring]], [[The full depth of a minimal list]].

## 7. A common subspace from a rank count

**How it works.** When a decomposition has only k terms more than the rank, the matrices built from it differ from a diagonal family by a space of dimension at most k. Applying one linear map with indeterminate coefficients shows that all but a few of the vectors are, modulo a high power of p, nearly coordinate vectors.

**Where.** [[A uniform gap at moving prices]], [[Two columns instead of random cuts]], [[An exact interval at every depth]].

## 8. Evaluate at the generic point

**How it works.** The least valuation of the coefficients of a polynomial is its value at a generic point under the Gauss valuation. So a statement about all coefficients of an iterate becomes a statement about one orbit, and that orbit can be followed as a ball with a centre and a depth.

**Where.** [[From tree coefficients to orbits]], [[Two variables at odd primes]], [[A machine for binary divisibility]], [[Dyadic critical returns]].

## 9. Initial forms cannot cancel if their exponents are independent

**How it works.** To show a recurrence for valuations is exact, divide by the predicted power and reduce. If the leading exponent vectors of the reduced forms are linearly independent, the forms are algebraically independent, so no later combination vanishes.

**Where.** [[An irrational divisibility limit]], [[Transcendental coefficient growth]], [[Several primes in one tensor]].

## 10. Sparse digits and Liouville approximation

**How it works.** If a number has binary digits at positions whose ratios tend to infinity, its truncations approximate it too well for it to be algebraic. For several such numbers with interleaved positions, a polynomial relation would have to vanish at the truncations, and changing one coordinate at a time forces every partial derivative to vanish.

**Where.** [[An irrational divisibility limit]], [[A family of independent transcendentals]], [[Which constants can join the tensor limits]]. The first part is machine-checked in Lean.

## 11. Heights, a proper map of degree one, and a maximum principle

**How it works.** Measure each parameter by the escape rate of a critical value. Where the rates are comparable, the Böttcher coordinates give a proper holomorphic map; computing its degree near infinity shows it is one-to-one. The level sets are then tori, and a maximum-principle argument shows every piece of a sublevel set must touch one.

**Where.** [[Two escape rates and one torus]]. The older route by stretching is on [[A proof that the biquadratic locus is connected]].

## 12. Move the target and keep the solution inside

**How it works.** To show every component of a set contains a point with a given property, deform the equation continuously. If solutions cannot reach the boundary during the deformation, the set of times with a solution in the component is open and closed.

**Where.** [[Moving the return target]], and the monodromy test on [[Searching for a disconnected approximation]].

## 13. Compare a lattice with the map, not the map alone

**How it works.** Two integer models of the same map differ by a change of lattice. The curves that the map ramifies along, and all their inverse images, are carried along by that change, so they cannot explain why one model has limit zero and another a Liouville number. What decides it is the valuation that the lattice puts on the generic point. Any proposed invariant must be tested on both models.

**Where.** [[What geometry controls transcendence]], [[Critical curves and their inverse images]], [[Several primes in one tensor]].

## What is missing

There is no recurring argument yet for lower bounds on the number of terms beyond the flattening rank plus a little (arguments 6 and 7 stop there), and none for the dynamics of a general tensor map whose coordinates mix. Those are the two places where the research currently stops.
