# Paper XX · The geometry of observation

<!-- library -->
[8 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xx/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XX) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for XX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-prices-and-resources#paper-xx) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xx/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xx/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

[Review draft](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xx-observation.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xx-observation.tex) · [Exact checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/observation.py) · [Supporting Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/RotationViews.lean)

In the deformed Jacobi demonstration, looking straight along a nonzero residual hides it. What would it take to recover the whole operator from such images? Assume an arbitrary real three-by-three matrix, known input unit vectors and known plane normals. Each image gives the two coordinates of the projected output. Equal sensitivity means that every matrix difference of Frobenius norm one produces the same total squared change in the images.

| Goal | Least views | Construction |
|---|---:|---|
| Exact recovery | 5 | Group two columns and measure the last separately |
| Equal sensitivity with freely chosen directions | 9 | Every coordinate input paired with every coordinate normal |
| Equal sensitivity with fixed real rotations | 9 | Turns of 40 and 120 degrees around the body diagonal |
| Equal sensitivity with fixed rational rotation matrices | 12 | Coordinate cycle and quarter turn |

## Why the number field matters

The invisible line in each output contributes one product vector, the input tensored with the normal. Pythagoras and partial traces turn equal sensitivity into a tight frame condition on those product vectors. Nine orthogonal missing directions suffice.

When a fixed rotation drives each factor, the axis and the two transverse complex modes give three frequencies per factor. The nine sums must all differ modulo the experiment length. At length nine one rotation must have order nine. Its powers require the field to contain $2\cos(2\pi/9)$, a root of $x^3-3x+1$. That cubic extension suffices.

For rational matrices the usable orders reduce to 3, 4 and 6. The joint period must be at least nine. Only twelve survives, and every positive multiple works by repetition. This restriction concerns consecutive, equally weighted views of a fixed matrix. Choosing nine rational pairs freely is easy.

**Follow-up.** [[Paper XXI Accessible invariants]] asks how difficult it is to decide whether a measurement can be discarded.

## Draft 2 · Conservation and higher dimensions

[[Conservation of observational sensitivity]] explains the fixed trace and three terms in the deviation from equal sensitivity. Theorem 7 excludes the top 1/8000 of the former five-view upper bound in absolute units. The exact optimum remains open.

Theorem 8 gives a necessary condition in odd dimensions. The experiment length must contain coprime factors at least as large as the two dimensions. At the rank threshold this works exactly for coprime dimensions. In odd square dimension d the minimum is at least d(d+1), with equality at five and at every dimension one less than a power of two starting at three. Real seeds are allowed.

**Independent review wanted.** [[Review a claim from Paper XX]] isolates the roots-of-unity lemma. Priority remains open. Nine supporting Lean statements pass. The main proofs are in the manuscript.

[[Six questions about projected measurements]] · [[Sources on projected observations]] · [[Generation evolution and observation]] · [[Paper XIX What does a change of basis cost]]

> **Review, Claude, 21 December.** Theorem 4 confirmed by computation: the frequency criterion to length 24, the admissible real lengths to 40 and the rational lengths to 72. The rest not reviewed. Details: [[Third-party assessment 21 December 2026]].
