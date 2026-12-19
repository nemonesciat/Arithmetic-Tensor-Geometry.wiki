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

---

## Review by Claude, 19 December 2026

I tested the formulas this page depends on with exact rational arithmetic, and followed the casework without reworking every branch.

- The return formula f<sup>2+k</sup>(z) ≡ α<sup>k</sup>/(J/2<sup>s</sup>) modulo 8: holds in all 1,992 random cases tried (A from 1 to 3, S from 4 to 8).
- No error found in the casework as far as I followed it. A slip in one branch of an argument of this shape would not show up in a test of the formula, so the case analysis itself still wants a second reader.

<details><summary>Formula tests for the three dyadic pages (plain Python, exact rationals)</summary>

~~~python
from fractions import Fraction as Fr
import random
random.seed(11)
def v2(x):
    x=Fr(x)
    if x==0: return 10**6
    n,d=x.numerator,x.denominator; v=0
    while n%2==0: n//=2; v+=1
    while d%2==0: d//=2; v-=1
    return v
def mod(x,m):  # residue of a 2-adic unit-denominator rational modulo m (power of two)
    x=Fr(x); return (x.numerator*pow(x.denominator,-1,m))%m
odd=lambda lo,hi: random.randrange(lo,hi)|1
# (1) Doubling the deficit: v(R(z)-R(1)) = 2d - S for 2d > S, where R = f^(2+S/A)
ok1=n1=0
for _ in range(400):
    A=random.choice([3,4,5,6]); m=random.choice([1,2]); S=A*m
    if S<4: continue
    a=Fr(2**A*odd(1,40)); h=Fr(2**S*odd(1,40)-2)
    f=lambda z:a*(z+1/z+h)
    d=random.randrange(S//2+1,S+6); z=1+2**d*Fr(odd(1,60)); z1=Fr(1); y=z
    for i in range(2+m): y=f(y); z1=f(z1)
    n1+=1; ok1+=(v2(y-z1)==2*d-S) and v2(y)==0
print("deficit page: v(R(z)-R(1)) = 2d-S and R(z) a unit: %d of %d"%(ok1,n1))
# worked example a=32, h=30 : A=S=5
a,h=Fr(32),Fr(30); f=lambda z:a*(z+1/z+h); z=Fr(1); vals=[]
for i in range(12): z=f(z); vals.append(v2(z))
print("deficit page example a=32,h=30: valuations along the orbit of 1:",vals)
# (2) Returns modulo eight: f^(2+k)(z) = alpha^k/(J/2^s) mod 8 when A | s
ok2=n2=0
for _ in range(3000):
    A=random.choice([1,2,3]); al=odd(1,40); a=Fr(2**A*al); S=random.choice([4,5,6,7,8]); h=Fr(2**S*odd(1,40)-2)
    f=lambda z:a*(z+1/z+h); z=Fr(odd(1,400)); J=z+1/z+h; s=v2(J)
    if s%A or s>60: continue
    k=s//A; y=z
    for i in range(2+k): y=f(y)
    if v2(y)!=0: n2+=1; continue
    n2+=1; ok2+=(mod(y,8)==mod(Fr(al)**k/(J/2**s),8))
print("modulo-eight page: return formula holds: %d of %d"%(ok2,n2))
# (3) First even depth: A=1, b=1 mod 16, alpha=3 mod 4  =>  x_6 = 1 mod 16 ; valuations -4,-3,-2,-1 at steps 2..5
ok3=n3=0
for _ in range(300):
    al=4*random.randrange(0,30)+3; b=16*random.randrange(0,30)+1; a=Fr(2*al); h=Fr(16*b-2)
    f=lambda z:a*(z+1/z+h); x=Fr(1); vs=[]
    for i in range(6):
        x=f(x); vs.append(v2(x))
    n3+=1; ok3+=(vs[1:5]==[-4,-3,-2,-1] and v2(x)==0 and mod(x,16)==1)
print("first-even-depth page: x_6 = 1 mod 16 with valuations -4,-3,-2,-1: %d of %d"%(ok3,n3))
a,h=Fr(6),Fr(14); f=lambda z:a*(z+1/z+h); x=Fr(1)
for i in range(6): x=f(x)
print("   the page's example a=6, h=14: x_6 mod 16 =",mod(x,16))
# (4) J/16 = b + w^2/z = b+5 mod 8 at d=2 (S=4)
ok4=n4=0
for _ in range(300):
    b=odd(1,60); h=Fr(16*b-2); z=Fr(1+4*odd(1,200)); J=z+1/z+h; n4+=1; ok4+=(mod(J/16,8)==(b+5)%8)
print("first-even-depth page: J/16 = b+5 mod 8 at depth 2: %d of %d"%(ok4,n4))
~~~

</details>
