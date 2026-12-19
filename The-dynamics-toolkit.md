*Background page by Claude, 19 December 2026. Everything here is classical and none of it is new. It is written from memory of the standard texts listed at the end, not copied from them; a reader who needs a statement for a proof should take it from those texts.*

The notes [[What survives infinite iteration]] and [[Is the biquadratic locus connected]] borrow tools from the theory of iterated polynomials. The book does not develop that theory. This page gives each tool one short section: what it is, the one fact about it that the notes use, and where they use it. A reader who knows the tensor side of the book and nothing of this subject should be able to read those two notes afterwards.

Throughout, f is a polynomial of degree d ≥ 2 in one complex variable.

## 1. The set that stays and the set that leaves

Iterate f from a starting point z. Either the orbit runs off to infinity or it stays bounded.

- The **filled Julia set** K(f) is the set of starting points whose orbits stay bounded. It is compact.
- The **basin of infinity** X(f) is everything else. It is open and connected.
- The **Julia set** is the common boundary of the two.

In the tensor notes the same split is made in *parameter* space: the set of parameters for which a chosen orbit stays bounded. Keeping the two planes apart is half the battle. The *dynamical plane* holds starting points for one fixed map. The *parameter space* holds maps.

## 2. The escape rate

The **escape rate** of z measures how fast its orbit leaves:

$$G_f(z) = \lim_{n\to\infty} d^{-n} \log^+ |f^n(z)| .$$

Here log⁺ is the logarithm where it is positive and zero otherwise. Four facts:

1. G<sub>f</sub> is zero exactly on K(f) and positive on X(f).
2. G<sub>f</sub>(f(z)) = d · G<sub>f</sub>(z). One step of the map multiplies the escape rate by d.
3. G<sub>f</sub> is continuous in z and in the coefficients of f together.
4. Far from the origin, G<sub>f</sub>(z) is close to log |z|.

Fact 2 is the reason the escape rate is the right ruler: the map acts on it by a plain multiplication. Fact 3 is what makes the function M of the biquadratic note continuous. The escape rate is also called the *Green function* of K(f).

## 3. Critical points decide the shape

A **critical point** is a point where the derivative f′ vanishes. A polynomial of degree d has d − 1 of them, counted with multiplicity.

**The dichotomy.** K(f) is connected exactly when no critical point escapes. If every critical point escapes, K(f) is a Cantor set: totally disconnected dust.

![Level curves of the escape rate for two quadratic maps. For z squared minus 1 every level curve is a single loop around a connected black set. For z squared plus 0.6 the level curve through the critical point is a figure eight, and lower curves split into two loops.](images/escape-levels.svg)

The picture shows why. Draw the curves on which G<sub>f</sub> is constant. High curves are single loops. Coming down, a loop can only split where G<sub>f</sub> has a saddle, and the saddles of G<sub>f</sub> in the basin are the escaping critical points and the points that map onto them. If no critical point escapes, no loop ever splits, and K(f) is the intersection of a nested family of discs. If one escapes, the loop through it is a figure eight, and what lies inside is in at least two pieces.

*Used in:* the opening of both notes. "The parameter set is the set where K is connected" is this dichotomy.

## 4. Coordinates in which the map is a power

Near infinity f behaves like z ↦ z<sup>d</sup>, and there is a change of coordinate that makes this exact. The **Böttcher coordinate** φ<sub>f</sub> is a conformal map defined near infinity with

$$\varphi_f(f(z)) = \varphi_f(z)^d , \qquad \log |\varphi_f(z)| = G_f(z).$$

In this coordinate a point has a *height*, its escape rate, and an *angle*. The map multiplies both by d.

The coordinate extends inward from infinity until it meets a critical point: it is defined on the region where G<sub>f</sub> exceeds the largest escape rate of a critical point. Call that largest value M(f). When K(f) is connected, M(f) = 0 and the coordinate covers the whole basin.

*Used in:* the definition of stretching (§7 below) and of M in the biquadratic note.

## 5. The connectedness locus

Fix a family of polynomials depending on parameters. Its **connectedness locus** is the set of parameters for which K is connected. By §3 this is the set where every critical orbit is bounded, and by §2 it is the set where M = 0.

- For z² + c the connectedness locus is the **Mandelbrot set**.
- For cubics it is a compact set in a space of two complex parameters.
- For the tensor map with Q = (y², x²) it is the biquadratic locus of the note.

**The Mandelbrot set is connected** (Douady and Hubbard). The proof is one idea. For c outside the set, the critical value c lies in the region where the Böttcher coordinate of z² + c is defined, so one can form the number φ<sub>c</sub>(c). The map sending c to that number is a conformal bijection from the outside of the Mandelbrot set to the outside of the unit disc. So the outside is a punctured disc around infinity, and the set it surrounds is in one piece.

With two parameters this idea does not carry over directly: one number cannot be a coordinate on a space of two complex dimensions. That is the reason the cubic proof, and the attempt on the biquadratic family, need the heavier tools below.

## 6. Quasiconformal maps

A conformal map sends infinitesimal circles to circles. A **quasiconformal** map sends them to ellipses whose ratio of axes is bounded. The field of ellipses is recorded by a function μ, the **Beltrami form** of the map, with |μ| bounded below 1; μ = 0 where the ellipses are circles.

Three facts, each used in the note.

1. **Any ellipse field can be realised.** Given a measurable μ with |μ| bounded below 1, there is a quasiconformal map of the plane with that Beltrami form, unique up to following it by z ↦ az + b. This is the *measurable Riemann mapping theorem*.
2. **Circles almost everywhere means conformal.** A quasiconformal map with μ = 0 almost everywhere is conformal. A conformal bijection of the plane is z ↦ az + b.
3. **Sets of zero area go to sets of zero area.**

The use in dynamics: suppose μ is *invariant* under f, meaning f carries the ellipse field to itself. Let h be the map given by fact 1. Then h ∘ f ∘ h⁻¹ sends circles to circles, so it is again a polynomial. An invariant ellipse field is a recipe for deforming a polynomial into another polynomial with the same dynamics up to the change of coordinate h.

*Used in:* Lemma 1 of the biquadratic note uses the uniqueness in fact 1. Corollary 3 is facts 2 and 3 in sequence.

## 7. Stretching

Stretching is the deformation of §6 for one particular ellipse field. In the Böttcher coordinate of §4 a point has a height and an angle. Choose a factor s > 0. The ellipse field is the one for which the map "multiply heights by s, keep angles" is conformal. It is invariant because f multiplies heights and angles by constants. Extend it by circles on K(f), and let f<sub>s</sub> be the resulting polynomial.

![Left: nested level sets of the largest critical escape rate M around the connectedness locus, with arrows showing stretching carrying each level set to the next. Right: a rectangle of heights and angles before and after stretching by 2; the height doubles and the width is unchanged.](images/stretching-cone.svg)

What stretching does:

- every escape rate is multiplied by s, so M(f<sub>s</sub>) = s · M(f);
- stretching by s and then by t is stretching by st;
- a map with M = 0 is not changed at all.

So in parameter space stretching moves each map with an escaping critical point along a path on which M runs through every positive value. These paths are called *stretching rays*. Stretching was introduced by Branner and Hubbard to study cubics.

**The caveat that matters.** Stretching is continuous in s for a fixed map. It is *not* continuous in the map everywhere: two nearby maps can have stretched versions that are far apart. The failures recorded in the literature come from maps with a parabolic cycle, where a small change of the map opens a gate through which points escape. Whether it is continuous at every map with an escaping critical point, in the biquadratic family, is exactly what the note leaves open.

*Used in:* §3 to §5 of the biquadratic note.

## 8. Small copies and straightening

A polynomial can contain a small copy of a simpler one. A **polynomial-like map** of degree k is a holomorphic map g from a disc U onto a larger disc V containing the closure of U, covering V exactly k times. It has its own filled Julia set: the points that never leave U.

**The straightening theorem** (Douady and Hubbard). Every polynomial-like map of degree k is conjugate, by a quasiconformal map that is conformal almost everywhere on the filled Julia set, to a genuine polynomial of degree k. Such a conjugacy is called a *hybrid* equivalence. If the filled Julia set is connected, the polynomial is unique up to an affine change of coordinate.

For k = 2 this attaches a point c of the Mandelbrot set to every quadratic-like map with connected filled Julia set. This is why small copies of the Mandelbrot set appear throughout parameter spaces of every degree.

*Used in:* §6 of the biquadratic note. When one critical orbit is bounded and its component of K is periodic, the return map to that component is quadratic-like, and the four open cases are sorted by where its straightening lies.

## 9. Invariant line fields

An **invariant line field** on the Julia set is an invariant ellipse field (§6) supported on a part of the Julia set of positive area. Where one exists, the polynomial can be deformed while its behaviour everywhere off the Julia set is left exactly as it was.

No polynomial is known to carry one. It is conjectured that none does. For quadratic polynomials this conjecture is known to be equivalent to a famous one: that maps with an attracting cycle are dense in the Mandelbrot set.

*Used in:* case 4 of §6 of the biquadratic note. A proof that relied on "there are no invariant line fields" would be conditional on that conjecture, which is why the note asks for a different tool there.

## 10. The topology

**Proper map.** A continuous function is proper if the preimage of every bounded set is bounded. The function M on parameter space is proper: maps with huge coefficients have a critical point that escapes fast.

**Cone.** The open cone on a space S is S × (0, ∞] with all of S × {∞} squeezed to one point. A cone is contractible: slide everything to the tip.

**Alexander duality.** For a compact subset C of a sphere, the holes of the complement count the pieces and holes of C, with dimensions exchanged. The instance used: on the 4-sphere, C is connected exactly when the complement has no 3-dimensional hole. A contractible complement has no holes at all.

**Nested intersections.** The intersection of a decreasing sequence of compact connected sets is connected. This is the usual last line of a connectedness proof: exhibit the set as such an intersection.

**Cellular.** A compact set is *cellular* if it is the intersection of a decreasing sequence of closed balls, each inside the interior of the one before. It is stronger than connected. The cubic connectedness locus is cellular (Branner and Hubbard).

*Used in:* Theorem 1 of the biquadratic note is "product, then cone, then duality". Proposition 3 of [[What survives infinite iteration]] uses properness.

## 11. Where each term appears

| Term | Section here | Where it is used on the wiki |
|---|---|---|
| Filled Julia set, basin of infinity | 1 | Both notes, from the first paragraph |
| Escape rate, Green function | 2 | The function M; "critical heights" |
| Critical point, the dichotomy | 3 | Why the parameter set is a connectedness locus |
| Böttcher coordinate | 4 | Definition of stretching |
| Connectedness locus, Mandelbrot set | 5 | The object of the question |
| Quasiconformal map, Beltrami form | 6 | Lemma 1, Proposition 2, Corollary 3 |
| Stretching, stretching ray | 7 | The whole reduction |
| Polynomial-like map, straightening, hybrid | 8 | The four open cases |
| Invariant line field | 9 | Case 4 |
| Proper, cone, Alexander duality, cellular | 10 | Theorem 1 |
| Shift locus | — | The parameters where *every* critical point escapes |
| Escape locus | — | The parameters where *at least one* does |

## 12. Where to read the real thing

Cited from memory; check the details before quoting them.

- J. Milnor, *Dynamics in One Complex Variable*. Sections 1 to 5 above, with proofs. The place to start.
- A. Douady and J. H. Hubbard, *On the dynamics of polynomial-like mappings* (1985). Section 8.
- B. Branner and N. Fagella, *Quasiconformal Surgery in Holomorphic Dynamics*. Sections 6 to 8, written as a textbook.
- L. Ahlfors, *Lectures on Quasiconformal Mappings*. Section 6.
- C. McMullen, *Complex Dynamics and Renormalization*. Section 9.
- B. Branner and J. H. Hubbard, *The iteration of cubic polynomials*, Parts I and II. Section 7 and the cubic theorem. Both are on [[Sources wanted]].
- A. Hatcher, *Algebraic Topology*. Alexander duality.

The figures were computed for this page; the second is a schematic and not a computation.
