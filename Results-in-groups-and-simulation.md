[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]

**What survives projection, relabeling or simulation?** VIII realizes operations inside groups. IX varies the number of inputs. XII compares systems by embeddings that respect iteration.

[Paper VIII](#paper-viii) · [Paper IX](#paper-ix) · [Paper XII](#paper-xii)

A Lean link identifies a supporting declaration. It may prove only one step under additional hypotheses. A dash means no specific declaration is mapped here. Use the statement link for the full hypotheses, and check the paper guide for the limits of formalization.

## Paper VIII

**Realizing multilinear operations by projection and transcendental growth by deletion**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-VIII-Realizing-operations-and-growth-by-deletion) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-viii-projection.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-viii-projection.tex)

**Lean companions** · [`Realization`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#realization) · [`Deletion`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-A-to-D#deletion) · [`Projected`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#projected)

Separate the finite tag counts from the transfer to a ternary map and the limiting valuation argument.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-viii-projection.tex#L34-L36) | A uniform group host for multilinear operations | [`realize`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Realization.lean#L20) |
| [Proposition 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-viii-projection.tex#L66-L68) | Smallest abelian host for the specified projected square | — |
| [Lemma 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-viii-projection.tex#L85-L87) | Disjoint tags and ordered representation counts | [`counts`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Deletion.lean#L18) |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-viii-projection.tex#L97-L103) | A projected square with transcendental growth | [`cyclic`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Deletion.lean#L25) |

## Paper IX

**How many inputs reveal a group law?**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-IX-How-many-inputs-reveal-a-group-law) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-ix-words.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-ix-words.tex)

**Lean companions** · [`WordProfiles`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#wordprofiles) · [`GroupSurvey`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#groupsurvey)

Local word evaluation and histogram transport support the group construction. The nonisomorphism argument is in the paper.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-ix-words.tex#L38-L40) | Nonisomorphic groups matching all lower arities | — |
| [Lemma 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-ix-words.tex#L59-L61) | Identity labels preserve two-variable identities | [`local_word`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/WordProfiles.lean#L22) |
| [Lemma 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-ix-words.tex#L70-L72) | Matching tuples below the separating arity | [`histogram`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/WordProfiles.lean#L41) |
| [Proposition 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/group-tensors/paper-ix-words.tex#L81-L91) | A separating word at arity m | — |

## Paper XII

**Comparing tensor powers under embeddings that preserve iteration**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XII-Comparing-tensor-powers-under-embeddings-that-preserve-iteration) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xii-embeddings.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xii-embeddings.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/catalysts.py)

**Lean companions** · [`FeedbackSpectrum`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#feedbackspectrum)

Period transfer is one direction of the comparison. The sufficiency constructions and catalyst conditions are stated in the paper.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Proposition 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xii-embeddings.tex#L62-L64) | Spectral points from tensor restrictions | — |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xii-embeddings.tex#L98-L106) | Permutation systems classified by period data | [`periodTransfer`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/FeedbackSpectrum.lean#L17) |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xii-embeddings.tex#L137-L139) | Separation of three binary rules at every power | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xii-embeddings.tex#L207-L214) | Complete comparison with field symmetry and loss | — |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xii-embeddings.tex#L232-L243) | When a fixed catalyst suffices | — |

[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]
