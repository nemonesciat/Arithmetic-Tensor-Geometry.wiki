# Terminology across sources

*Last checked against the sources: 17 December 2026.*

The book has its own [glossary and notation page](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/reference.md), with page numbers. This page does a different job: it lines up the book's words with the words used in the research manuscripts and in outside expositions, so a reader can move between them.

**How this page was made.** Each row was filled by searching the text of the source for the term. "Book" means Volumes I and II as of reader drafts 0.55a and 0.23a; the section "Now in the book" was added for draft 0.57 and the tables above were not re-searched against it. "Manuscripts" means the TeX of *Arithmetic tensor geometry*, *Adelic comparison*, *Simultaneous adelic comparison* and the *Extended Riemann hypothesis* paper. Definitions marked ⟨paper⟩ paraphrase the foundational paper's own definition. Where a cell says "not found", the search found no use; the idea may still be present under other words.

## The objects

| Idea | Book | Manuscripts | Eto | Gunter | Feng |
|---|---|---|---|---|---|
| A point where part of a tensor lives and where one party may act | **site** (Vol. I ch. 4) | **point** in the plane; "site" appears once in the foundational paper | position | position, point | **site** |
| One index slot of a tensor | "index"; "leg" is used in the book only for the side of a triangle | **leg**, also "factor" and "index" | **leg** | **leg** | index |
| A tensor together with positions for its indices | described, not named | **placed tensor** | placed tensor | "where the legs sit" | — |
| One index shared by exactly two points | **wire** (Vol. I ch. 4) | **wire** ⟨paper: a shared index on two points⟩ | wire | wire | wire |
| One index shared by a set of points | "common label", "shared index" | **shared label**, the diagonal D_I(d) | three-point label | shared index | shared bit |
| A separate linear map at each point | **local map**; **tensor restriction** (Vol. I ch. 4) | **tensor restriction**, written X ≤ Y ⟨paper⟩ | restriction, local map | — | restriction |
| A way of building a tensor from products | **recipe** | sum of restrictions of wire products | — | — | — |

## The measurements

| Idea | Book | Manuscripts | Eto | Gunter | Feng |
|---|---|---|---|---|---|
| Half the perimeter of the convex hull of a set of points | **half-perimeter** (Vol. I ch. 4) | Δ(I), half-perimeter; "width" | **mean width**, the "temperature" W(S); also half-perimeter | half-perimeter, width | half-perimeter |
| Cost of a product of shared indices | **price**, **cost** | **weighted wire length** w(Y) ⟨paper: sum of half-perimeter times log of dimension⟩ | — | cost, price | price, cost |
| Function that is additive on direct sums, multiplicative on tensor products, monotone under restriction | not found in either volume | **spectral point** ⟨paper, following Strassen⟩ | spectral point | — | spectral point |
| The functional the applications use | not found | **geometric tensor functional**, written P or H depending on the paper | functional H, "a soft logarithm of rank" | H | price |
| Rank of a tensor read as a matrix across a split of the points | **cut rank**, **flattening** (Vol. I ch. 4) | **flattening rank**; "cut rank" | — | "rank across a split" | — |
| A spectral point that also respects the 2-adic and size errors | not found | **modular** spectral point ⟨paper⟩ | modular spectral flat | — | — |

## The arithmetic

| Idea | Book | Manuscripts | Eto | Gunter | Feng |
|---|---|---|---|---|---|
| One way of measuring size: the ordinary absolute value or one prime's | **place** (Vol. II ch. 1 and 21) | **place** | place | "what one prime sees" | **place** |
| Size summed over all places | **height** (Vol. II ch. 5, 21) | height | height | global size | logarithmic height |
| Local sizes of a nonzero rational multiply to one | **product formula** (Vol. II ch. 4) | product formula; **adelic comparison** for tensors | **tensor product formula** | product-formula inequality | adelic comparison inequality |
| Diagonal form of an integer matrix under invertible integer row and column operations | **Smith normal form** (Vol. II ch. 4) | Smith normal form | elementary divisors | **Smith invariant factors** | — |
| An error small in size together with an error divisible by a high power of two | **two errors** (Vol. I ch. 4, Vol. II ch. 15) | **two-error** theorem: Y = Z + G + L | 2-adic and archimedean errors | rounding and wraparound | two kinds of error |

## Three warnings

1. **"Site" and "place" are different things.** A site is a position in the auxiliary plane. A place is a way of measuring numbers. Feng's paper makes the same distinction in its §5.7: the sites stay fixed while the places vary.
2. **"Leg" means two things.** In the manuscripts and in Eto and Gunter it is an index of a tensor. In the book it is so far only the side of a triangle.
3. **"Width", "price", "cost" and "H" overlap but are not interchangeable.** The half-perimeter is a property of the points. The weighted wire length is a property of one particular product of shared indices. The geometric functional is defined on every tensor. They agree on the simplest examples, which is why different authors can use one word for all three.

## Added 18 December 2026

- **"Price"** is the Tau Ceti formalization's word for the manuscripts' measurements ("arithmetic prices of placed tensors"). The book uses "price" from Volume I chapter 4 in the same sense.
- **"Relative cost"** in Sheshadri (arXiv 2612.00999) is the growth rate of the number of copies of one tensor needed to produce powers of another. It is not the book's "cost at a prime", which is a scaling factor. Both are called cost; they answer different questions.
- **"Character"** in Sheshadri is what the book and Strassen's literature call a spectral point, taken over a ring.
- **"Gap"** in *Arithmetic Tensor Geometry Done Right* is the local shortfall H + λ·log Fᵥ − Pᵥ, a nonnegative quantity whose weighted sum over the places is at most λ times the height. Compare the surplus on [[The adelic comparison theorem]].

## Now in the book

Draft 0.57 closed the gap this section used to list. Volume II Chapter 31 defines *spectral point*, *asymptotic spectrum*, *modular spectral point*, *placed tensor*, *leg* (in the manuscripts' sense, said to be the book's *site* for its point), *normalized mean width*, *geometric tensor functional* and the *tripod*.

Two things for a reader to watch, both reported in [issue 18](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/18):

- **One quantity has two names.** Chapter 31 writes W(S) for normalized mean width. Chapter 46 writes Δ(S) for half the perimeter of the convex hull. They are the same number, and the chapters do not say so. The manuscripts use Δ.
- **H and P change meaning.** In Chapter 31, H is the geometric functional of the adelic theorem and P_v a local functional. In Chapters 46–47, H is any member of a family of planar measurements and P their supremum. Chapter 31 uses natural logarithms; Chapters 46–47 use base two.
- **"The five lamps" named two different examples until draft 0.57.** They are now **the pyramid** (chapters 37–39: 1111, 1112, 1212, 2121 and 2222, the last with score two) and **the corner and four neighbors** (chapters 43–45: 1111 and the four addresses with a single 1).
- **Several letters are reused heavily in chapters 24–57**, D, W, B, P and H most of all. Issue 21 lists the meanings chapter by chapter.
- **New in draft 0.75a.** *Visitor* (an evaluation point), *saturation* (all integer points of a rational span), *height* E of a subspace as in Volume II chapters 6–9, *index* δ, *local cost* (c_p, C_p), *geometric cost* (G_p, allowing field extensions). The research papers' "local functional P_v" of chapter 31 is a different object from these local costs; the interlude after chapter 63 says so.
- **New in drafts 0.97a to 0.99.** *Drawer* or *address* (a coordinate), *share* (a squared entry over the squared length), *shelf* (the coordinates kept), *layer* and *type* (words with the same letter counts), *conditioning budget* (growth rate of the logarithm of a condition number), *filing* (adding entries whose addresses have the same sum or product), *bill* (a sum of squares), *energy* (the number of equal products), *testing row* (the vector representing an evaluation), *reference lamp* (a known phase). Standard names for all of these are on [[Classical names]].
