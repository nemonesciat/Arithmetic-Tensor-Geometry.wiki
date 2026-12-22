# Paper XIV Memory and angle

<!-- library -->
[3 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xiv/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XIV) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for XIV](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-feedback-and-memory#paper-xiv) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xiv/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xiv/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

*Review draft 3 · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xiv-memory.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xiv-memory.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/phase_memory.py)*

**Can a fractal record of the past survive when memory changes the future?** In this model it can. The first memory example in [[Changing tensors and attractors]] was a recorder. Here the stored value also steers the expanding angle.

**Draft 3.** Sections 11–13 establish the critical inverse exponent and an exponential sensitivity result for every nonconstant fixed smooth readout. [[Paper XV Memory and learning]] extends this to a criterion on parameter directions.

**Draft 2.** Sections 6–10 give [[When memory changes the arithmetic]] and [[Memory precision and gradient stability]]. These include the degree-nine model, a sensitivity bound for a shared phase bias and two separate thresholds for loss of information. [New checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/memory_rate.py).

## The original feedback rule

Use a unit complex number $u$ for angle and a complex number $w$ with $|w|\le3/2$ for memory. Set

$$
w'=u+w/4,\qquad u'=u^3 e^{i\delta},\qquad
\delta=2\arctan(\mathrm{Re}(w\bar u)/16).
$$

Varying the memory at a fixed angle changes the new angle. The current angle also determines what gets written into memory. The map traps the disk strictly inside itself.

The proof bounds how much two candidate previous angles can differ if their new memories agree. The angle equation then forces them to coincide. A contraction on bounded sequences of angular corrections identifies the resulting dynamics with the classical tripling solenoid, the space of compatible pasts of the tripling map. A second contraction keeps the observed angle fixed and proves that the memory values over each such angle form a Cantor set. This second step matters because the conjugacy can change the angle.

## A finite integer description

Take two complex variables $z,y$, viewed as four real coordinates, and set $S=|z|^2$, $R=\mathrm{Re}(y\bar z)$, $Q=16S+iR$ and $E=256S^2+R^2$. Iterate

$$
(z',y')=(4z^3Q^2,(y+4z)SE).
$$

The coordinate polynomials are homogeneous of degree seven with integer coefficients. Divide both outputs by $|z'|$ to recover the circle and memory dynamics. This gives one fixed tensor with seven input slots acting on oriented rays. Paper XIII uses a different update in which a bilinear tensor itself changes.

## What does it cost to read the past?

At a fixed present angle there are $3^k$ possible labels for the first $k$ inverse choices in the comparison model. Distinguishing every label requires at least $\lceil k\log_2 3\rceil$ bits. A memory uncertainty set of diameter below $8^{-k}/10$ suffices to identify those labels by the inverse estimate. Finding the optimal precision remains open.

The coefficient 16 can be replaced throughout the construction by any integer $b\ge4$, with $256$ replaced by $b^2$. The proof provides sufficient conditions. A bifurcation at four has not been established.

See [[Fractal tensors and recurrent networks]] for related work and [[One angle and three arithmetic behaviors]] for the separate seven-adic result.
