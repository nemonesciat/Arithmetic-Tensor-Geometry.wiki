Sample a uniform state, a uniform scalar linear functional including zero, and a uniform action from $s$ linear actions independently. Start with the correct current label. If the exact price is $D$ labels and only $M$ are supplied, the next reading has error probability at least

$$
\frac{q-1}{2s q^2}\max(0,1-M/D).
$$

In each label cell match disjoint pairs whose difference $v$ is sent outside its line by some action. A maximal matching leaves at most the size of a largest common scalar subspace unmatched per cell. For each matched pair choose a witnessing action. A random reader kills $v$ but detects its image with probability $(q-1)/q^2$. One member of that pair must then be predicted wrongly.

For one binary action, halving the label budget costs at least one wrong reading in sixteen on average. The bound concerns a single update with a specified sampling law. Compare the rare errors in [[Predicting and maintaining a record]]. See [[Paper XXIV The cost of making a diagram commute]], Theorem 10.
