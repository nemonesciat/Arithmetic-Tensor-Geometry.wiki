*Volume III research programme · [[Arithmetic Renormalization]] · [[Permissible observations]]*

**Learning a property.** [[The geometry of learning tensor properties]] compares the cost of learning two one-bit properties and gives conditions for a sharp price.

Related results · [[The minimum memory of a tensor]] and [[Visual proofs of arithmetic memory]]

**When is one observation complete?** [[Recovering a tensor from its own growth]] · [[Recovering products from one growth rate]] · [[Encoding tensor operations in one number]]

> Which properties belong to a tensor, which belong to the questions we ask of it, and which emerge only through the interaction between the two?

## One tensor, several experiments

Take a weighted binary tree. Keeping every spin produces unit weights in our sixteen-spin example. Summing everything gives a Liouville divisibility rate. A single yes/no answer can leave exactly one third of that rate. Two different ordered rules for the same quadratic map can agree at every ordinary depth yet differ once the child positions become distinguishable.

The object of study is the tensor together with its permitted transformations, the geometry on which it is used, the evidence available to the observer and the chosen readout. A property is intrinsic only relative to stated equivalences. Integral coordinate changes, rational changes, relabelling and forgetting input order are different operations.

**Start with** [[A language for observations]] for notation, [[The economy of observations]] for costs and [[When the boundaries disappear]] for a worked theorem.

## Survey of properties

| Property | What must be held fixed? | A test or obstruction | Status here |
|---|---|---|---|
| Rank and multilinear structure | Field, slots and invertible changes in each slot | A flattening rank gives a lower bound for tensor rank. Identifying inputs can annihilate an alternating part. | Baseline comparison |
| Integral divisibility | Prime and integral lattice | Apply an invertible integral change and its integral inverse to compare common ideals | [[Several primes in one tensor]] |
| Sensitivity to order | Permitted input swaps and readout | Count orientations at each unordered histogram | [[Which questions detect input order]], proposed criterion |
| Local geometry | Base point, normalization and admissible perturbations | Compare rank with successive return ranks and the trace | [[Three binary spins at two]], necessary tests |
| Exact boundary information | Which outside networks may be attached | Find two records separated by a legal continuation or prove no continuation separates them | [[Which boundary data survive every gluing]] |
| Growth and arithmetic type | Prime, seed, geometry and denominator for normalization | Compare minimum sector valuations before and after merging | [[When the boundaries disappear]], proved in draft for specific models |
| Convergence and phases | Height sequence and observation rule | Compare rational offsets on residue classes | [[Which questions preserve transcendence]], visible interfaces |
| Cost of preserving information | Available side information, precision and permitted probes | Minimize one resource with the others constrained | [[The economy of observations]], partial bounds |
| Robustness | Which perturbations are small in which metric | Vary unit parts while fixing valuations, then vary geometry alone | Open beyond individual examples |

## Five investigations

1. **Identify the property.** Specify its domain and transformation group. For each generator either prove invariance or exhibit a separating pair. A change of basis must also transport the external question if the intention is to compare the same experiment.
2. **Determine detectability.** For a family of allowed probes identify indistinguishable tensors. Record the first separating height and the first prime-power precision. Seek a small certificate that they agree forever. Begin with ordered versus repeated inputs.
3. **Determine survival under scale.** Compare retaining complete boundary records, retaining a statistic and erasing them. Classify the limiting value, the arithmetic type and convergence separately. The outstanding test is a finite-state rule merging answers at every scale with no sparse cut.
4. **Price a repair.** When a property is lost, find the smallest additional report that makes it recoverable for every permitted outside continuation. Compare extra digits, queries, memory and geometric restrictions. Test whether the optimal repair composes under gluing.
5. **Separate geometry from arithmetic.** Fix the shape and vary only unit parts. Then keep weights fixed and change the arrangement of the same number of probes. Finally keep the diagonal rule fixed and vary the ordered tensor. Compare the resulting attainable regions.

## A reproducible research record

For each claimed separation publish the two inputs, spaces and prime, a diagram of the accessible positions, the question, the resulting sums and the smallest checkable witness. For a positive theorem also give the quantifiers, a proof, the role of each hypothesis and a nearby failure when known. Distinguish enumeration at finite precision, written proof and checked Lean statements.

In Tensor Space begin with [[Tensor Space observation experiments]]. A useful next display would put the original contraction, the partition into answers and the sums after merging side by side. Let the learner predict the first lost distinction before revealing the answer. For researchers export the two sector vectors and their difference so every visual claim can be replayed exactly. Large integers should travel as decimal strings with explicit prime and precision. This is a proposed feature.

## Priorities

[[Volume III project one]] now addresses the first two targets for one concrete tensor. See [[The price of one bit]] for the proved intervals and the remaining controller question.

The first target is the minimum query density for a specified surviving fraction under one-bit observations. The second is the same problem under all subtree swaps. The third is to classify which boundary summaries admit a bounded repair for every legal continuation. A failure in any of these tests would delimit what a universal theory can promise.
