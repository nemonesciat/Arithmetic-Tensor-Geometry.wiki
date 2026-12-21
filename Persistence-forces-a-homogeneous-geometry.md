*Result by Claude, 21 December 2026. Unreviewed by anyone else. Offered for the question at the centre of Paper XLII: can the requirement that information persist generate the geometry in which it exists?*

## The answer proposed here

**Partly.** Persistence does not create a geometry out of nothing. Suppose the allowed moves form a finite group and a record can be updated after a uniformly random move with small error. Then the record is close to the position in a coset space of that group. The moves supply the candidates; persistence selects one of them. If the moves are too poor to mix, nothing is forced.

[[Paper XXXVII Minimal predictive states]], Theorem 2, proves the exact case for translations and linear maps. The point here is that small errors do not destroy the conclusion, for any finite group.

## Setting

Let G be a finite group and E any function on G, the **record**. For each move g the keeper has a table U<sub>g</sub> that acts on records alone. Write ε for the probability, over independent uniform x and g, that

$$
U_g(E(x))\ne E(gx).
$$

For z in G let f(z) be the fraction of states x with E(x) = E(xz).

## Theorem

1. For every z, f(z)(1 − f(z)) ≤ 2ε.
2. Suppose ε is less than 1/9 and put

$$
s=\sqrt{1-8\varepsilon},\qquad f_-=\frac{1-s}2,\qquad f_+=\frac{1+s}2 .
$$

Then every f(z) is at most f<sub>−</sub> or at least f<sub>+</sub>, and the elements of the second kind form a **subgroup** H of G.

3. So the record is nearly constant along each coset xH in the averaged sense f(z) ≥ f<sub>+</sub>, and rarely agrees across the displacements outside H. For small ε the two error levels are about 2ε.

**Proof.** Fix x with E(x) = E(xz). For any g the table gives the same output at both states. If E(gx) and E(gxz) differ, the table failed at x or at xz. As g varies, gx is uniform, so with δ(x) the failure probability at x,

$$
1-f(z)\le\delta(x)+\delta(xz).
$$

The left side does not depend on x. Average over all x, counting only those with E(x) = E(xz). The left side becomes f(z)(1 − f(z)). Each term on the right averages to at most ε. This is part 1, and the gap in part 2 follows by solving the quadratic.

The identity is in H, and f(z) = f(z<sup>−1</sup>) by the change of variable x → xz. If a and b are in H, then E(x), E(xa), E(xab) all agree outside a set of proportion at most 2f<sub>−</sub> = 1 − s, so f(ab) ≥ s. When ε < 1/9 we have s > 1/3, hence s > f<sub>−</sub>, and the gap puts ab in H. ∎

**Transitive actions.** If G acts transitively on X with point stabiliser K, pull the record back to G. The error is unchanged and K lies in H, so the forced space G/H is a quotient of X.

**Worst-state version.** If every state has failure probability at most δ < 1/4, the statement is cleaner. The set of z for which *any* collision E(x) = E(xz) occurs is itself a subgroup H, so equal records never leave a coset, and along H the record agrees with probability at least 1 − 2δ. This version is proved in Lean below.

## Consequences

**Memory comes in steps.** A record with M labels satisfies

$$
\frac1M\le\frac1{[G:H]}+f_- .
$$

Indeed the average of f over G is the probability that two random states share a label, which is at least 1/M. So a persistent record is either nearly constant, or has at least 1/(1/k + f<sub>−</sub>) labels, where k is the least index of a proper subgroup. For a cyclic group of prime order p, k = p. For the alternating group on n ≥ 5 letters, k = n. There is no useful persistent record in between.

**Few generators, many ticks.** Suppose each tick applies a random generator, with average error ε per tick. After t ticks the composed tables err with probability at most tε. If the law of the product is within η of uniform in total variation and tε + η < 1/9, the theorem applies. In words: a geometry is forced once the record errs less than about a ninth of the time over one mixing time.

**Where it fails.** [[Paper XXIV The cost of making a diagram commute]], Theorem 3, has a clock with one deterministic generator, where a single bit errs with probability only 1/(3n) per tick and yet no small exact record exists. One generator never mixes, so the theorem does not apply. This shows the mixing assumption cannot simply be dropped.

## What "geometry" means here

The conclusion is a homogeneous space G/H, in Klein's sense: a set of positions with a transitive group of motions. It carries invariant metrics, but the theorem selects none of them. It says nothing about dimension, curvature, energy or matter. A continuous version, for compact groups with a regularity assumption on E, is a natural next step that I have not done.

## Checks

- **Exhaustive.** Every partition of eight groups of order at most 9, about 60,000 records, with optimal tables: Z/2³, Z/8, Z/4×Z/2, Z/7, Z/9, Z/3², S₃, D₄. No violation of part 1 or part 2. In 221 cases the record was inexact and the forced subgroup was proper and nontrivial.
- **The constant 1/9 is not shown to be sharp.** In these groups the subgroup property also held for every record with error between 1/9 and 1/8.
- **Lean.** The worst-state version is proved for arbitrary finite groups, on the three standard axioms, with no `sorry`. The averaged version is a written proof.

## Earlier work

The argument is close to **homomorphism testing**: Blum, Luby and Rubinfeld for abelian groups, and Ben-Or, Coppersmith, Luby and Rubinfeld, [Non-abelian homomorphism testing](https://people.csail.mit.edu/ronitt/papers/convd.pdf), for all finite groups. There a function that nearly respects products is close to a true homomorphism. Here the values carry no group structure and the subgroup is an output. One search found no statement in this form; that is not a priority claim, and an expert in property testing should be asked.

## Suggested use in Paper XLII

1. Take the theorem as the discrete answer to question 1, with the clock as the counterexample that delimits it.
2. Ask for the best constant in place of 1/9.
3. Prove the compact-group version. There the quotient G/H is a genuine homogeneous manifold, and "persistence selects a geometry" becomes a precise sentence.

<details><summary>Lean proof of the worst-state version (Lean 4.24, Mathlib)</summary>

~~~lean
import Mathlib.Algebra.Group.Subgroup.Basic
import Mathlib.Data.Fintype.Card
import Mathlib.Data.Fintype.Basic
import Mathlib.Tactic.Linarith

/-! A record that survives uniform group moves is nearly a coset space.
Worst-state version. `bad x` counts the moves whose table lookup misses the true new record. -/
namespace ATG.Persistence
open Finset
variable {G M : Type*} [Group G] [Fintype G] [DecidableEq G] [DecidableEq M]

/-- States `x` whose record agrees with that of `x * z`. -/
def agree (E : G → M) (z : G) : Finset G := univ.filter fun x => E x = E (x * z)

/-- Moves on which the update table fails at state `x`. -/
def bad (E : G → M) (U : G → M → M) (x : G) : Finset G :=
  univ.filter fun g => U g (E x) ≠ E (g * x)

/-- One collision forces agreement almost everywhere along the same quotient. -/
theorem spread (E : G → M) (U : G → M → M) (d : ℕ) (hd : ∀ x, (bad E U x).card ≤ d)
    {x z : G} (h : E x = E (x * z)) : Fintype.card G ≤ (agree E z).card + 2 * d := by
  have cover : (univ : Finset G) ⊆
      ((agree E z).image fun y => y * x⁻¹) ∪ (bad E U x ∪ bad E U (x * z)) := by
    intro g _
    by_cases h1 : g ∈ bad E U x
    · simp [h1]
    by_cases h2 : g ∈ bad E U (x * z)
    · simp [h2]
    have a1 : U g (E x) = E (g * x) := by simpa [bad] using h1
    have a2 : U g (E (x * z)) = E (g * (x * z)) := by simpa [bad] using h2
    refine mem_union_left _ (mem_image.mpr ⟨g * x, ?_, by simp⟩)
    simp only [agree, mem_filter, mem_univ, true_and]
    rw [← a1, h, a2, mul_assoc]
  calc Fintype.card G = (univ : Finset G).card := (card_univ).symm
    _ ≤ _ := card_le_card cover
    _ ≤ ((agree E z).image fun y => y * x⁻¹).card + (bad E U x ∪ bad E U (x * z)).card :=
        card_union_le _ _
    _ ≤ (agree E z).card + ((bad E U x).card + (bad E U (x * z)).card) :=
        Nat.add_le_add card_image_le (card_union_le _ _)
    _ ≤ _ := by have := hd x; have := hd (x * z); omega

/-- With fewer than a quarter of the moves failing at each state, quotients that ever
collide form a subgroup. -/
def geometry (E : G → M) (U : G → M → M) (d : ℕ) (hd : ∀ x, (bad E U x).card ≤ d)
    (small : 4 * d < Fintype.card G) : Subgroup G where
  carrier := {z | ∃ x, E x = E (x * z)}
  one_mem' := ⟨1, by simp⟩
  inv_mem' := by
    rintro z ⟨x, h⟩
    exact ⟨x * z, by simpa [mul_assoc] using h.symm⟩
  mul_mem' := by
    rintro a b ⟨x, ha⟩ ⟨y, hb⟩
    have ca := spread E U d hd ha
    have cb := spread E U d hd hb
    let B' := (agree E b).image fun y => y * a⁻¹
    have cB : B'.card = (agree E b).card :=
      card_image_of_injective _ (mul_left_injective a⁻¹)
    have meet : (agree E a ∩ B').Nonempty := by
      rw [← card_pos]
      have h1 := card_union_add_card_inter (agree E a) B'
      have h2 : (agree E a ∪ B').card ≤ Fintype.card G := card_le_univ _
      omega
    obtain ⟨w, hw⟩ := meet
    rw [mem_inter] at hw
    obtain ⟨v, hv, rfl⟩ := mem_image.mp hw.2
    have e1 : E (v * a⁻¹) = E (v * a⁻¹ * a) := by simpa [agree] using hw.1
    have e2 : E v = E (v * b) := by simpa [agree] using hv
    refine ⟨v * a⁻¹, ?_⟩
    rw [e1, inv_mul_cancel_right, e2]
    simp [mul_assoc]

/-- Equal records never leave a coset of the forced subgroup. -/
theorem refines (E : G → M) (U : G → M → M) (d : ℕ) (hd : ∀ x, (bad E U x).card ≤ d)
    (small : 4 * d < Fintype.card G) {x y : G} (h : E x = E y) :
    x⁻¹ * y ∈ geometry E U d hd small :=
  ⟨x, by simpa using h⟩

/-- Along the forced subgroup the record is constant except on `2 * d` states. -/
theorem nearly_constant (E : G → M) (U : G → M → M) (d : ℕ) (hd : ∀ x, (bad E U x).card ≤ d)
    (small : 4 * d < Fintype.card G) {z : G} (hz : z ∈ geometry E U d hd small) :
    Fintype.card G ≤ (agree E z).card + 2 * d := by
  obtain ⟨x, h⟩ := hz
  exact spread E U d hd h

#print axioms geometry
#print axioms refines
#print axioms nearly_constant
end ATG.Persistence
~~~
</details>

<details><summary>Exhaustive test program</summary>

~~~python
# Persistence forces a homogeneous geometry. Exhaustive test over all records (partitions) on small groups.
# eps = mean over x and uniform g of the best-table update error; f(z) = Pr_x[E(x)=E(xz)].
import itertools, time
from fractions import Fraction as Fr
from math import sqrt
t0 = time.time()
def parts(n):
    lab = [0]*n
    def r(i, k):
        if i == n: yield lab; return
        for v in range(k+1): lab[i] = v; yield from r(i+1, max(k, v+1))
    yield from r(0, 0)
def abelian(mods):
    el = list(itertools.product(*[range(m) for m in mods])); ix = {e: i for i, e in enumerate(el)}
    return [[ix[tuple((a+b) % m for a, b, m in zip(x, y, mods))] for y in el] for x in el]
def perms(gens, k):
    el = [tuple(range(k))]; 
    for e in el:
        for g in gens:
            h = tuple(e[g[i]] for i in range(k))
            if h not in el: el.append(h)
    ix = {e: i for i, e in enumerate(el)}
    return [[ix[tuple(x[y[i]] for i in range(k))] for y in el] for x in el]
groups = {'Z2^3': abelian((2, 2, 2)), 'Z8': abelian((8,)), 'Z4xZ2': abelian((4, 2)), 'Z7': abelian((7,)), 'Z9': abelian((9,)), 'Z3^2': abelian((3, 3)),
          'S3': perms([(1, 0, 2), (1, 2, 0)], 3), 'D4': perms([(1, 2, 3, 0), (2, 1, 0, 3)], 4)}
for name, T in groups.items():
    n = len(T); small = bad1 = bad2 = bad3 = nontriv = 0; tot = 0; maxgap = 0; worst = None
    for lab in parts(n):
        tot += 1; k = max(lab)+1; cells = [[x for x in range(n) if lab[x] == c] for c in range(k)]
        wrong = 0
        for g in range(n):
            row = T[g]
            for c in cells:
                if len(c) > 1: im = [lab[row[x]] for x in c]; wrong += len(c)-max(map(im.count, set(im)))
        agree = [sum(lab[x] == lab[T[x][z]] for x in range(n)) for z in range(n)]
        # (1) f(1-f) <= 2 eps, all partitions:  a(n-a)/n^2 <= 2 wrong/n^2
        if any(a*(n-a) > 2*wrong for a in agree): bad1 += 1
        if 9*wrong < n*n:
            small += 1; s = sqrt(1-8*wrong/(n*n)); H = {z for z in range(n) if agree[z]/n >= (1+s)/2-1e-12}
            if any(T[a][b] not in H for a in H for b in H): bad2 += 1
            if any(agree[z]/n > (1-s)/2+1e-12 for z in range(n) if z not in H): bad3 += 1
            if wrong and 1 < len(H) < n: nontriv += 1
        elif True:
            e = Fr(wrong, n*n); s2 = 1-8*float(e)
            if s2 >= 0:
                s = sqrt(s2); H = {z for z in range(n) if agree[z]/n >= (1+s)/2-1e-12}
                if any(T[a][b] not in H for a in H for b in H) and (worst is None or e < worst): worst = e
    print('%-6s records %6d; f(1-f)<=2eps violated %d; error below 1/9: %d (inexact with proper subgroup: %d), H not a subgroup %d, gap violated %d; least error in [1/9,1/8] where H fails: %s (%.0fs)' % (name, tot, bad1, small, nontriv, bad2, bad3, worst, time.time()-t0), flush=True)
~~~
</details>
