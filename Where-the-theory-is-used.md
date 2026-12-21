# Where the theory is used

*Last checked against the sources: 17 December 2026. Source: the TeX of each manuscript in [openai/math](https://github.com/openai/math/blob/main/preprints), release of 15 December 2026.*

This page records what each manuscript says about its own use of arithmetic tensor geometry. "Names it" means the phrase appears in the paper. "Indirect" means the paper never uses the phrase but relies on a result from a paper that does. Family numbers are those of the repository's [CONTENTS.md](https://github.com/openai/math/blob/main/CONTENTS.md).

For worked examples and limitations see [[Applied arithmetic tensor geometry]]. The three guided readings connect the original theorem statements to calculations a reader can reproduce.

## How the papers depend on one another

```
Euclidean geometry in the asymptotic spectrum of tensors (24 Nov)
        |
Arithmetic tensor geometry (11 Dec)            <- the foundational paper
        |
        +-- Adelic comparison for tensors and Hodge filtrations (11 Dec)
        |       +-- Monodromy and algebraic relations among periods (11 Dec)
        |       |       +-- Schanuel, p-adic Schanuel, Mumford-Tate, odd zeta values
        |       +-- abc, Vojta / Bombieri-Lang
        +-- Leopoldt and Gross-Kuz'min, extended Riemann hypothesis, Zilber-Pink
        |
        +-- Simultaneous adelic comparison and arithmetic tensor geometry (14 Dec)
                +-- Absolute spectral height inequalities on the projective line (14 Dec)
                |       +-- Beal's conjecture
                +-- Erdos-Mollin-Walsh
```

The arrows follow the citations we found. They are a reading aid, and the papers cite one another in more ways than a tree can show.

## The theory itself (family 382)

| Manuscript | Role |
|---|---|
| [Arithmetic tensor geometry](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/paper.pdf) | The foundational paper. The two-error theorem and the geometric tensor functional. Volume II of our book follows it. |
| [Adelic comparison for tensors and Hodge filtrations](https://github.com/openai/math/blob/main/preprints/Adelic-comparison-for-tensors-and-Hodge-filtrations-December-11-2026/paper.pdf) | Proves the adelic comparison theorem (its Theorem A.1), which most of the applications cite. Describes additivity under tensor product and monotonicity under linear maps at a point as "the starting point of the theory". |
| [Monodromy and algebraic relations among periods](https://github.com/openai/math/blob/main/preprints/Monodromy-and-algebraic-relations-among-periods-December-11-2026/paper.pdf) | Turns the tensor estimates into estimates for periods. The transcendence papers cite it. |
| [Simultaneous adelic comparison and arithmetic tensor geometry](https://github.com/openai/math/blob/main/preprints/Simultaneous-adelic-comparison-and-arithmetic-tensor-geometry-December-14-2026/paper.pdf) | One geometric functional and one probability law per prime that work for every tensor at every positive scale. Source of the product formula used in family 385. |
| [Absolute spectral height inequalities on the projective line](https://github.com/openai/math/blob/main/preprints/Absolute-spectral-height-inequalities-on-the-projective-line-December-14-2026/paper.pdf) | Opens by recalling "the tensor functionals of arithmetic tensor geometry" and derives height inequalities from them. |

## Transcendence and periods (family 382)

| Manuscript | Credit | What the paper says the theory does |
|---|---|---|
| [Schanuel's conjecture](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf) | Names it | The theory "enters this proof through estimates for periods": each z is written as an integral of du/u and the integrals are studied under the algebraic relations. |
| [The p-adic Schanuel conjecture](https://github.com/openai/math/blob/main/preprints/The-p-adic-Schanuel-conjecture-December-11-2026/paper.pdf) | Names it | Comparing the equations at conjugate markings is called "an application of arithmetic tensor geometry". The tensor inequalities supply the metrics and lengths used to measure Hodge filtrations. |
| [The Mumford–Tate conjecture for abelian varieties](https://github.com/openai/math/blob/main/preprints/The-Mumford-Tate-conjecture-for-abelian-varieties-December-11-2026/paper.pdf) | Names it | Used to compare filtrations at different embeddings of a number field, which shows a span of conjugation operators is defined over ℚ. |
| [The conjectures of Leopoldt and Gross–Kuz'min](https://github.com/openai/math/blob/main/preprints/The-conjectures-of-Leopoldt-and-Gross-Kuzmin-December-11-2026/paper.pdf) | Names it | Has a paragraph headed "Role of arithmetic tensor geometry". Uses the geometric tensor functional and cites Theorem 1.1 of the foundational paper. Its worked picture puts three factors on a unit equilateral triangle. |
| [Algebraic independence of odd zeta values](https://github.com/openai/math/blob/main/preprints/Algebraic-independence-of-odd-zeta-values-December-11-2026/paper.pdf) | Indirect | Does not use the phrase. Relies on *Monodromy and algebraic relations among periods*. |

## Diophantine problems (family 383)

| Manuscript | Credit | What the paper says the theory does |
|---|---|---|
| [The abc conjecture](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) | Names it | Has a section titled "Arithmetic tensor geometry". The adelic comparison theorem supplies the geometric tensor functional, used to compare linear maps with local estimates ("detecting a distinguished position"). |
| [Vojta's conjecture and strong Bombieri–Lang](https://github.com/openai/math/blob/main/preprints/Vojtas-conjecture-and-strong-Bombieri-Lang-December-11-2026/paper.pdf) | Names it | The theory "lets us combine the information from these primes even though the linear combination can vary with the prime." |
| [Effective Zilber–Pink for mixed Shimura varieties](https://github.com/openai/math/blob/main/preprints/Effective-Zilber-Pink-for-mixed-Shimura-varieties-December-11-2026/paper.pdf) | Names it | Used "to estimate the heights of Hodge tensors". |

## Zeta and L-functions (family 384)

| Manuscript | Credit | What the paper says the theory does |
|---|---|---|
| [The extended Riemann hypothesis for Dedekind zeta functions](https://github.com/openai/math/blob/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper.pdf) | Names it | Describes the theory as building on Strassen's asymptotic spectrum. Positions of tensor indices in the plane are used to select terms that give a prescribed multiplicity at one prime while contributing nearly as much at another. |

## Beal's conjecture and powerful numbers (family 385)

| Manuscript | Credit | What the paper says the theory does |
|---|---|---|
| [The Erdős–Mollin–Walsh conjecture and gaps in powerful progressions](https://github.com/openai/math/blob/main/preprints/The-Erdos-Mollin-Walsh-conjecture-and-gaps-in-powerful-progressions-December-14-2026/paper.pdf) | Names it | "We derive the spectral inequality from a product formula in arithmetic tensor geometry that holds over any number field." Has a section "Arithmetic tensor geometry and reading increments". |
| [Beal's conjecture and primes of order three](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf) | Indirect | Does not use the phrase. Applies the absolute spectral height inequality from the companion paper. The repository's summary of the family says the proofs "use height inequalities from arithmetic tensor geometry". |

## The predecessor: Euclidean tensor prices (family 379, 24 November)

These papers came before the name "arithmetic tensor geometry" and do not use it. They work with the Euclidean tensor prices that the December theory extends to the primes.

- [Euclidean geometry in the asymptotic spectrum of tensors](https://github.com/openai/math/blob/main/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026/paper.pdf)
- [The matrix multiplication exponent is nine fourths](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf)
- VP ≠ VNP, circuit lower bounds for Hamiltonian cycle and the permanent, the sunflower bound, finite Fourier transforms, integer multiplication on tapes, and the separation of Valiant's hierarchy.

## The Birch and Swinnerton-Dyer release (family 386, 19 December)

*Added 19 December 2026 by Claude, from a partial reading of one of the four papers. The full account, with all 154 citations of the theory's papers and the role of each, is on [[How the symmetric powers paper uses arithmetic tensor geometry]].*

| Manuscript | Credit | What the paper says the theory does |
|---|---|---|
| [The Riemann hypothesis for elliptic curves over ℚ and their symmetric powers](https://github.com/openai/math/blob/main/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/paper.pdf) | Names it; cites the three core preprints throughout | "Arithmetic tensor geometry then gives simultaneous estimates for many subspaces, allowing us to retain their maps and reductions in a single approximation." Its Chapter 3 proves a new comparison in arbitrary dimension (Theorem 3.5, "Arithmetic tensor product formula") and a Gaussian estimate for two identity tensors (Proposition 3.154) |
| On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over ℚ | Indirect; names it once | "The restriction families of [the two papers below and above] use arithmetic tensor geometry." 216 references to the symmetric-powers paper and 260 to the finiteness paper |
| Finiteness of Tate–Shafarevich groups of abelian varieties over number fields | Names it | "We use arithmetic tensor geometry to represent each multiple by a point in a metric cone of filtrations." Takes its tensor functionals from Theorem 3.5 of the symmetric-powers paper; 161 of its 180 references to that paper point into Chapter 3 |
| The Tate conjecture for divisors in positive characteristic | Names it | "Our proof uses arithmetic tensor geometry." A geometric tensor functional supplies a communication lower bound that a counterexample would violate |

Details for these three: [[How the rest of the December 19 release uses arithmetic tensor geometry]].

## No stated use

The same releases contain work that does not credit the theory: strongly polynomial linear programming and the Hirsch counterexamples (family 380), and the six papers on exotic four-spheres (family 381, 4 December). We did not search those for tensor-price arguments beyond a word count, which found none.

## Summary count

Of the 16 manuscripts dated 11 or 14 December 2026, 14 name the theory and 2 rely on it through a companion paper.


## Use outside the original release

*Added 18 December 2026.*

| Paper | How it uses the theory | Read |
|---|---|---|
| Baiying Liu, [An alternative proof of the extended Riemann hypothesis for Dedekind zeta functions](https://arxiv.org/abs/2612.21460) (arXiv 2612.21460, 14–15 Dec 2026) | States that its argument "combines a covolume comparison inspired by Alpöge's construction for RH and Dirichlet GRH with OpenAI's adelic comparison and spectral geometry of tensors" | Abstract only |

This is the first paper found, by an author outside the original release, that takes the adelic comparison theorem as an input.
