# Arithmetic complexity across scales

*Lead 1 of 12 · [[Arithmetic tensor dynamics]] · Research note, 19 December 2026*

Start with the eight occupied squares of [[One carpet two prices]]. Give them all weight 1, then reverse the sign of one corner.
$$
A=\begin{pmatrix}1&1&1\\1&0&1\\1&1&1\end{pmatrix},
\qquad B=\begin{pmatrix}-1&1&1\\1&0&1\\1&1&1\end{pmatrix}.
$$
Their absolute values agree at every depth. At depth $n$ both have $8^n$ occupied cells in a grid of side $3^n$. Yet $A$ has equal first and last rows and a unit minor of order two. The same minor survives in $B$, whose determinant is 2. Their Smith forms are $(1,1,0)$ and $(1,1,2)$.

## One sign, three observations

Under Kronecker powers rational ranks are $2^n$ and $3^n$. Modulo 2 both ranks are $2^n$. At the prime 2 the generating polynomials for the finite valuations are $2^n$ and $(2+z)^n$. This follows by tensoring the unimodular Smith reductions. At every odd prime the latter polynomial is instead $3^n$.

At resolution $3^n$, dividing log weighted cost by $n\log3$ gives $\log(2+z)/\log3$ for $B$ at 2. Call this a normalized growth rate. The geometric box dimension $\log8/\log3$ counts occupied squares. A change of integral bases preserves Smith data and can change the picture.

## A classification question with a short answer

Which sign assignments on this mask have rank two? Write the rows as $(a,b,c),(d,0,e),(f,g,h)$ with signs as entries. Subtract $(g/b)$ times row one from row three. Rank two holds exactly when $(f-ga/b,h-gc/b)$ is proportional to $(d,e)$, allowing zero. With the first two rows and $g$ fixed there are four choices for $(f,h)$. The zero difference always works. Both differences nonzero works exactly if $a/c=d/e$. A single nonzero difference never works. Half the first-row and second-row pairs satisfy that ratio. Thus $3/8$ of the 256 masks have rank two.

**Next question.** For larger masks, can one vary signs while preserving every Smith factor and changing the nonlinear feedback dynamics? Compare [[Divisibility in a contraction tree]].
