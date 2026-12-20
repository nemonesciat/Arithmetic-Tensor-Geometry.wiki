# Six questions about projected measurements

[[Paper XX The geometry of observation]] · [[Sources on projected observations]]

### 1. What does a projection hide?

A difference $D$ escapes detection exactly when every $Dp_i$ is parallel to the corresponding viewing normal $f_i$, allowing zero. For a restricted class, intersect that invisible space with differences of admissible objects. In a Jacobi experiment, detecting a residual on one input and identifying every entry are different tasks.

### 2. How many views suffice?

For an unrestricted real $m$ by $n$ matrix with $m\ge2$ the exact number is $n+\lceil n/(m-1)\rceil$. Each plane or hyperplane gives at most $m-1$ independent equations. Split the columns into groups of at most that size. Within each group hide a different coordinate in each column. Observe their normalized sum with a spare normal. Subtracting known entries recovers every omission.

### 3. What does arithmetic change?

For equal sensitivity the missing product vectors must themselves form a tight frame, so at least $mn$ views are needed. A coordinate grid realizes equality over rational directions in every dimension. Restricting the rule that generates the grid changes the answer in dimension three.

### 4. What does stability cost?

Let $\lambda$ be the least observed squared energy of a unit matrix difference. In the injective case $\lambda\le N/n-1$ by normalizing the missing directions with the inverse square root of the input frame operator minus $\lambda I$. In three dimensions six views attain one. Five have optimum in $[1/2,2/3-1/8000)$. Theorem 7 makes the obstruction quantitative using the Gram matrix of four normals. See [[Conservation of observational sensitivity]] for the allocation of the fixed trace.

**Next experiment.** Use three input lines at 0, 60 and 120 degrees in the first coordinate plane with three different coordinate normals. Use the remaining input axis twice with two perpendicular normals. This gives $1/2$. Search for a better arrangement, then certify a bound. The stability objective and view labels should remain visible when rotating the scene.

### 5. Does adaptation help?

For unrestricted deterministic reconstruction with a total Euclidean error budget, the zero transcript fixes one branch. Opposite least-visible differences can be hidden by spending that budget on cancelling their answers. A fixed optimal design and least squares attain the same worst-case error. Revisit this under a prior or a structured difference set.

### 6. Can time supply views?

Use the body diagonal and first coordinate seeds. Fix the first rotation to cycle coordinates. For the other rotation set $t=\tan(\theta/2)/\sqrt3$. For rational $t=a/b$ in lowest terms charge $\max(|a|,b)$. At nine views the smallest achievable loss from ideal squared sensitivity two is $H^{-2+o(1)}$ at budget $H$ by Roth and continued fractions.

For a reproducible near miss use $t=4/19$. The loss lies between 0.00205 and 0.00822. The companion script minimizes a computable lower bound at small budgets. The exponent under a common matrix-entry budget with both axes free remains open.
