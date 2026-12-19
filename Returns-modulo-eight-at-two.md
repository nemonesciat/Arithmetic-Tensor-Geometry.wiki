*Proposed partial result · [[Dyadic critical returns]] · [[Doubling the deficit at a dyadic critical point]]*

Use $v=v_2$ and $f(z)=a(z+1/z+h)$ with $A=v(a)>0$ and $v(h)=1$. Change the sign of the coordinate if necessary so $v(h+2)=S=\max(v(h-2),v(h+2))\ge4$. Put $\alpha=a/2^A$.

**Claim.** The coefficient limit is rational in each of these cases.

* $S=5$ or $7$, for every $A$.
* $S\ge7$, $A=2$, $\alpha\equiv3\bmod8$, and $S$ odd or infinite.

## The last two terms cancel

For a unit $z$, write $J=z+1/z+h$ and $s=v(J)\ge2$. The next return to the units requires $s$ finite and divisible by $A$. Set $k=s/A$ in this case. The return value satisfies

$$
 f^{2+k}(z)\equiv\alpha^k/(J/2^s)\pmod8.
$$

Indeed $f^2(z)=1/J+ah+a^2J$, where the last two terms disappear modulo eight after multiplication by $a^k$. All further inputs before the return have negative valuation, so at each step the correction $ah+a/x$ to $ax$ has valuation at least $A+1$. All but the final correction acquire at least one further factor of $a$. For $A=1$ the last input has valuation $-1$, so $ah$ and $a/x$ both have valuation two and their sum vanishes modulo eight. This proves the formula.

Call $z\equiv-1\bmod4$ the low class. Here $s=2$ and $J/4\equiv-1\bmod4$. For $A=1$ the low class maps to itself at each return, and its critical point cannot be nonperiodic recurrent by [[Dyadic critical returns]]. For $A=2$ the low class returns to the low class if $\alpha\equiv1\bmod4$ and to $1\bmod4$ otherwise.

## The first two odd depths

Suppose $S=5$ or $7$. In the class $z\equiv1\bmod4$ write $d=v(z-1)$. If $2d<S$ then $s=2d$ and

$$
 J/2^s=w^2/z+2^{S-2d}b,\qquad w=(z-1)/2^d,\quad b=(h+2)/2^S.
$$

For $A=1$, at $d=(S-1)/2$ the numerator $\alpha^{2d}$ is an odd square and the denominator is 3 modulo four. This returns to the low class. For $S=7$ the only smaller $d\ge2$ is 2, where the formula gives 5 modulo eight, so this shell is invariant.

Apply the deficit calculation of [[Doubling the deficit at a dyadic critical point]] to $1$. Its proof for the orbit of $1$ only requires $A\mid S$, also true for $A=1$. Either a contracting return on residue classes rules out nonperiodic recurrence or the orbit reaches $2d<S$ after finitely many returns. The preceding alternatives then prevent recurrence to $1$. This proves both cases for $A=1$.

For $S=5$ or $7$ and $A\ge3$, only $A=S$ can divide either 2 or $S$, and that case is covered by the odd equality corollary on the deficit page.

## The alternating case

Let $S=5$, $A=2$. The critical point $1$ cannot return since $2\nmid5$. Only $\alpha\equiv3\bmod4$ remains, since otherwise the low class contracts on residue classes. If the increments were not eventually periodic the centre orbit would visit the low class infinitely often by the necessary recurrence argument. Every low visit returns to $1\bmod4$. From that point $d\ge3$ would give $s=5$ and end all unit visits, so necessarily $d=2$. Here $s=4$, and the return is low since $\alpha^2\equiv1\bmod4$ and $J/16\equiv3\bmod4$. Thus these visits alternate with fixed return durations three and four.

Two low visits congruent to depth $N\ge3$ gain at least one digit on returning, since the change of difference valuation is $v(zw-1)-s$ with $v(zw-1)\ge3$. On the next return they lose at most one digit by the same formula with $s=4$. Hence they keep agreement to depth $N$ at all subsequent unit visits. Choose $N$ large enough that the locally constant original increment agrees through the bounded intermediate steps by uniform continuity. Two such low visits exist by compactness. Their increment tails coincide, a contradiction.

## A trapped shell for larger $S$

When $A=2$ and $S\ge7$ the shell $d=2$ returns to itself, since $J/16\equiv5\bmod8$ and $\alpha^2\equiv1\bmod8$. For the low critical point $-1$ the normalized denominator $J/4$ is $-1$ modulo eight. Thus $\alpha\equiv3\bmod8$ sends this critical point to 5 modulo eight and traps its unit visits there. The other critical point cannot return when $S$ is odd or infinite. This proves the final claim.

For $S=7$ this also settles the remaining units $\alpha$ as follows. When $\alpha\equiv1\bmod4$ the low class contracts on residue classes. When $\alpha\equiv3\bmod4$ it returns to $1\bmod4$. From there $d=2$ is trapped, $d\ge4$ permits no unit return, and $d=3$ has $s=6$ with $J/64\equiv3\bmod4$. Hence $\alpha^3/(J/64)\equiv1\bmod4$. No unit path can return to the low class from this side. This finishes the proof for $S=7$.
