Take two 15-state clocks from [[Predicting and maintaining a record]]. Each position $t$ takes five values. Store the two phase-one bits and one residue $t_2-2t_1$ modulo five. A change by one in the first position forces a change by two in the second to keep this residue fixed. The fine camera cannot confuse a difference of two.

The exact costs are 4 labels for prediction, 20 for joint maintenance and 100 for separate maintenance. For $r$ clocks the exact maintained price is $2^r5^{\lceil r/2\rceil}$. The [Lovász pentagon bound](https://doi.org/10.1109/TIT.1979.1055985) gives $5^{r/2}$ as an upper bound on the code size. A linear code has a power of five as its size. Copies of the line $(x,2x)$ attain the rounded bound.

**What does a common scale buy?** Change the fine camera's ambiguous difference from one to an unknown nonzero residue. A common change preserves every linear code's avoidance test. If the differences vary independently, every nonzero vector becomes a possible collision. A register fixed before calibration now needs $10^r$ labels even if the fine decoder knows the scales.

If the scales are known before register design, rescale the code instead. The next question is whether groups with separate unknown scales can ever save by coding across groups. See [[When clocks share a register]] and [[Paper XXIV The cost of making a diagram commute]].
