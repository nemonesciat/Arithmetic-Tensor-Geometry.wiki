# Experiments for TensorScript

## Arithmetic homotopy · Proposed proof canvas experiment

[[Arithmetic homotopy and the cost of a proof]] gives the mathematics and [a reference replay](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/fa7eee8cae5ec6b8a51da8d2e3d3283370454de9/notes/applied-atg/path_cost.py). This is a design proposal for the [TensorScript proof canvas](https://github.com/nemonesciat/TensorScript/blob/main/wiki/Proof-Canvas.md). No new language syntax is assumed.

**Principle.** Preserve what the program computes, how it computes it and how two implementations were compared as distinct objects. Normalizing the maps too early destroys the evidence needed to calculate a schedule's price.

| Record | What a checker should validate |
|---|---|
| Problem | Domain, shape, exact input, modulus, observed entries, exempt endpoints, allowed edits and price convention |
| Trace | Ordered operations with persistent IDs, exact action and residue at each prefix. An example on the identity alone cannot establish a law for all matrices. |
| Square | Position of an adjacent swap, the rule justifying it and the unchanged surrounding trace. For this example use associativity of left and right matrix actions. |
| Surface | A chain of squares with matching boundaries. Recompute area and peak collisions, including both ends. |
| Cube | Two surfaces with the same boundary, a declared coherence rule and its independence premises. Keep an unproved obligation visible. |
| Optimality | A lower bound matched by the replay or a complete finite search for the stated instance. A successful trace alone proves an upper bound. |

**Interface.** Plot prefix counts on the two axes. Mark equal residues. Show a trace as a staircase and animate its replacement one square at a time. Keep the cursor at the changed prefix. A budget slider controls which schedules are accessible. Show the modulus and the cost convention beside the slider.

**Regression tests.** At three copies per leg modulo five, accept the seven-swap replay at cap two. At cap one reject its fourth trace, BAABAB, with collisions at prefix lengths 2 and 4. Reject a jump straight between the two endpoints even though their composites agree. Recompute every collision if the modulus changes. Modulo three no clean schedule exists, while modulo nine the clean graph has two components.

**Proof export.** Represent traces and rewrites as inspectable data. Export propositions about the data separately. Proof irrelevance in Lean's Prop should never cause the exporter to identify two different execution records. Label checked instances, general results, external premises and open obligations separately.

## Paper X · Seeing a difference at the first affordable depth

[[Paper X Arithmetic instability under a fixed cyclic mask]] has a [TensorScript 0.7 example](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/switch.tsr) and an [offline replay](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/instability.html). Run the script as in the [experiment guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/README.md). For a Tensor Space workshop, freeze the mask, set both exponents to four and advance the three class valuations together. At the tie the precision clock pauses. At depth six reveal 124 and 123 first with cap 123, then with cap 124. Ask why no later reading at the lower cap can distinguish the inputs. The replay implements the recurrence separately from Tensor Space.

*[[Generation evolution and observation]] · Volume III · Research draft for review*

The [experiment directory](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/notes/visibility) contains two programs checked with TensorScript 0.5. They run in the existing language. The proposals below are requests for future work.

## See one missing shortcut

[Open path.tsr](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/path.tsr). On four ordered vertices keep edges 12, 23, 34, 13 and 14. Observe which output occurs for each bracketing. The left path uses 13 and ends at 14. The right path needs 24, which was deleted. A covector reading 14 sees the associator. Delete that final observation and try a covector reading 13 instead. Both bracketings then look identical.

The program uses five-dimensional matrices for left multiplication and explicitly tests the intermediate basis product. [[Generation by pure deletion]] proves why this graph rule comes from permutation multiplication.

## See a parity change

[Open split.tsr](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/split.tsr). Four slots correspond to offsets 28, 52, 34 and 43 in a single row of the divided square. When all four agree, the two surviving products contribute two at input one. When the last two are zero the sum is one. The first vector respects the period-three constraint. The second is allowed by the period-nineteen refinement. It illustrates one row. Persistence for arbitrarily many steps needs the separate proof in [[Which refinements preserve transcendence]].

## Requested representation

- **Generation.** A sparse labeled product table and a mask with a trace of omitted outputs. Preserve an integral encoding independently from the mask. Test by replaying the five-edge example.
- **Evolution.** A family of equal-coordinate constraints, per-class integer scales and a step counter. Show the extracted scalar separately from the normalized state. Permit a symbolic character calculation or a certified finite extension for a persistence witness.
- **Observation.** Compare two histories through a capped valuation. Distinguish the first differing exact value from the first differing displayed value. For $b=4,m=2$ the common raw prefix is $0,2,6$ and the next readings are 14 and 13. A cap of 13 hides all differences forever. A cap of 14 separates them at depth three.
- **Proof boundaries.** Label a checked calculation, a theorem about all inputs, an external premise and an untested conjecture separately. A conditional comparison from the BSD release belongs in a proof map with its assumptions visible.

The point of this interface is to change one of the three inputs to the research question at a time. A changed observation should not silently change the dynamics. A different starting lattice should not be presented as a new multiplication rule.
