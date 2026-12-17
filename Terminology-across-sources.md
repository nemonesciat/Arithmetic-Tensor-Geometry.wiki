# Terminology across sources

*Last checked against the sources: 17 December 2026.*

The book has its own [glossary and notation page](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/reference.md), with page numbers. This page does a different job: it lines up the book's words with the words used in the research manuscripts and in outside expositions, so a reader can move between them.

**How this page was made.** Each row was filled by searching the text of the source for the term. "Book" means Volumes I and II as of reader drafts 0.55a and 0.23a. "Manuscripts" means the TeX of *Arithmetic tensor geometry*, *Adelic comparison*, *Simultaneous adelic comparison* and the *Extended Riemann hypothesis* paper. Definitions marked ⟨paper⟩ paraphrase the foundational paper's own definition. Where a cell says "not found", the search found no use; the idea may still be present under other words.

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

## Not yet in the book

Terms the manuscripts rely on that a search of both volumes did not find: *spectral point*, *asymptotic spectrum*, *mean width*, *geometric tensor functional*, *placed tensor*, *modular*, *tripod* (the tripod appears in the Volume II research bibliography, outside the chapters). A reader going from the book to the papers will meet these first.
