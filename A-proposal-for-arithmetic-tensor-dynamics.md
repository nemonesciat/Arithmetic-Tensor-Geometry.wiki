*Volume III · Research proposal for review · [[Arithmetic Renormalization]] · [[Volume III project one]]*

## When can a measurement become a state variable?

A measuring device returns one real number for a tensor. We can iterate the tensor before measuring it. Can we instead compose measurements and predict the behavior of a whole network? Which geometric data must accompany the number for that prediction to be exact?

The proposed subject is the dynamics of observations under specified tensor operations. Our first observable is the normalized coefficient valuation $G_p$. It is sensitive to the integral lattice and can be transcendental even in three coordinates.

**Working thesis.** The admissible ways of connecting tensors determine what must be remembered. Change the allowed connections and the smallest sufficient state may change, even with exactly the same notion of growth.

## A definition that can fail

Specify the arity, dimensions, integral lattices, interface bases and allowed wirings. Only include an operation when its output has a defined observation, or when a specified closing network produces one. In particular there is no canonical quadratic dynamics attached to every open tensor.

Call two same-type tensors equivalent if replacing one by the other in **every allowed experiment with one open slot** gives the same final observation. Include the identity experiment whenever defined. Require the experiments to be closed under insertion of compatible wirings.

This relation respects composition. Replace one operand at a time and absorb all other fixed operands into the surrounding experiment. Conversely every compositional state that predicts all observations must distinguish tensors separated by some experiment. The equivalence classes therefore give a minimal exact state up to relabelling. This is a statement about distinguishability. Effective representation, precision and runtime remain separate questions.

In particular a scalar law $F(G(X),G(Y))=G(X\star Y)$ exists exactly when independently replacing either argument by another of equal growth never changes the result. Proving injectivity modulo a symmetry only helps if the wiring respects that symmetry.

## Four investigations and their current answers

| Investigation | Result to review | Boundary |
|---|---|---|
| Reconstruction | [[Recovering a tensor from its own growth]] recovers a cyclic triple up to rotation. | A wiring can detect relative rotation. |
| Composition | [[Intrinsic tensor contraction]] gives exact addition on a closed family of summed contractions. | Even with full support the missing correction can be any positive integer. |
| Information cost | [[The state needed for repeated contraction]] gives the exact bit price for capped probes of a row and classifies two-sided matrix probes. | A transcendental scalar can be identical for every row in the test. |
| Dynamics | The same page derives rational drift and an eventually periodic correction for powers of every fixed non-nilpotent square interface. | The proof uses a repeated matrix and independent internal factors. |

For the first example of a scalar calculus, give each tensor a square matrix of labels whose primitive reduction fixes a common nonzero vector. Contraction adds growth rates. Drop the compatibility assumption and the exact state carries a primitive matrix up to a common unit as well as scalar growth. At each step multiply the matrices, extract the common prime power, and put its exponent into the growth. This is an explicit correction rule. The normalized matrix travels to the next step.

## What is genuinely dynamical here?

There are two scales. Quadratic iteration within a tensor produces $G$. Composing a chain of $n$ copies produces another sequence $G_n$. For the labelled family with a non-nilpotent matrix the prediction is

$$
G_n=n(G(T)+s)+r_n,
$$

where $s$ is rational and $r_n$ is bounded and eventually periodic. For transcendental $G(T)$, the per-copy limit remains transcendental. A matrix with nilpotent reduction can introduce positive drift. A nilpotent matrix over the integers terminates the chain. These distinctions are visible even for three tensors with the very same initial rate.

The main limitation is that the internal factor and the label dynamics separate exactly. The nontrivial corrections in this model come from ordinary matrix powers. The original cyclic rotation example shows a failure of scalar composition without that extra label structure, but uses copy tensors and a chosen basis.

## First mixing result and next experiment

[[When adding two transcendentals erases their growth]] gives a proposed rank-two example with two transcendental path rates and rational output $6/7$. It uses a product comparison at the level of initial forms. The new [[Four transcendental factors and a rational contraction]] gives a fixed-grid solution with a nonseparable valuation pattern. See [[A finite certificate for crossed contraction]] and [[The cost of remembering a wiring]].

### Original experiment for comparison

**Can a genuinely coupled sum of cyclic tensors create a new transcendental correction?** Give each pair of labels its own cyclic factor $T_{ij}$ instead of a shared $T$. A join now produces blocks

$$
\sum_j A_{ij}B_{jk}\,(T_{ij}\otimes U_{jk}).
$$

Start with two summands and positive weights. Choose the two cyclic triples from $(1,3,30)$, $(1,3,31)$ and their rotations. Vary one label at a time. Hold all incoming block rates fixed in the rotation tests. Compare 2, 3 and 5.

1. Compute actual polynomial content through small depths and record initial forms wherever term costs tie. Never infer an infinite limit from a long finite prefix.
2. Prove an invariant leading-form condition or exhibit the first failure. A sum of maps iterated is generally different from a sum of their iterates.
3. Compare the output with the minimum of the separate path rates, allowing an integer correction. Look for a certified irrational discrepancy without a product comparison. Either outcome distinguishes this from the separated model.
4. For Tensor Space, show the intermediate image and kernel, the residue at the first surviving precision and the measured cost at each length. Let the reader switch between identity, a weighted swap and a nilpotent matrix while keeping the initial growth fixed. See [[Tensor Space observation experiments]].

## Review and scope

Please test the doubled leading-form argument, the three external label pairings, the upper bound by marked polynomial divisibility and the quantifiers in the two-sided test. The full statements are written proposals with partial Lean coverage. The relevant sources are [Contraction.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Contraction.lean) and [ports.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ports.py).

Literature work before any priority claim should compare syntactic congruences and weighted automata, non-Archimedean matrix spectral radii, and tensor network contraction. The proposed research contribution to scrutinize is their precise interaction with the intrinsic valuation limits. Keep [[Encoding tensor operations in one number]] separate as an external representation method. This proposal extends the first Volume III project and leaves its one-bit questions active.
