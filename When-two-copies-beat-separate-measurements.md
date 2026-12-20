Take $N\ge3$ sites. Connect two special sites $a,b$ at prime 2. At prime 5 require all sites except $b$ to agree. At prime 7 require all except $a$ to agree. The least cost of a nonempty proper one-copy choice is 10, attained by $a$.

Now select the two ordered pairs $(a,b)$ and $(b,a)$ together. Each alone costs 140. The pair costs just 70. To verify, put $u=10e_a$ and $v=5e_a+7e_b$ in the order. Then

$$
u\otimes v+v\otimes u-u\otimes u=70(e_a\otimes e_b+e_b\otimes e_a).
$$

The rows require divisibility by 10 and 14, proving optimality for that pair. Theorem 9 of [[Paper XXIII Can internal observers tell two worlds apart]] proves the full two-copy bound by considering occupied rows next to empty ones.

| Budget | Minimum rank | Minimum rank for product choices |
|---|---:|---:|
| 1–9 | $N^2$ | $N^2$ |
| 10–69 | $N$ | $N$ |
| 70–99 | 2 | $N$ |
| 100 or more | 1 | 1 |

**A Euclidean tie breaks.** At $N=100$ the best product choices have squared cost 10,000. The pair costs $70^2\cdot2=9,800$. Repeating on $m$ pairs gives a ratio of $(49/50)^m$ to the best separate choices. This ratio is optimal at every even depth. The threshold is 2 for one copy and about 2.004755 for two and asymptotically. See [[Why pairs suffice at every depth]].

[Executable checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/joint_selection.py) enumerate every mask at sizes three and four, and verify the large witness in an integral basis. [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/JointSelection.lean) checks the boundary implication, tensor identity in coordinates and numerical gap. See [[An asymptotic price curve for observation]].
