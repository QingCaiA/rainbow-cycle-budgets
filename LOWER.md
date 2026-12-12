# Forcing rainbow cycles by prescribing edge counts

Write $M(S,B)$ for the number of **undirected** edges with both ends in $S$ and colour in a specified set $B$. In Lean, `mass c S B` is $2M(S,B)$. Our host is a complete graph and the colouring is symmetric. There are no restrictions on chords. We use the natural logarithm.

## 1. A large monochromatic star without randomness

In a set of $x$ vertices let $F$ be a set of forbidden colours. Suppose each vertex has at most $t$ incident forbidden edges, and has at most $s$ neighbours in any one colour outside $F$. Write $\ell=m+3$ with $m\ge0$. We prove that

$$
x>(2m+4)s+2t+2m+2
$$

suffices for a rainbow $\ell$-cycle avoiding $F$. The key point is to deal with a possible collision between the last two edges.

Build a rainbow path of length $m$ avoiding $F$ greedily, beginning at $a$. For a prefix of length $i$ at most $i+1$ vertices have been visited and at most $t+is$ choices have a forbidden or used edge colour. At length $m$ the candidate set $X$ for the next vertex therefore has size at least $x-(m+1)-t-ms>x/2$.

For each $u\in X$, append $u$. A closing vertex $y$ must be off this path of length $m+1$. Its edges to $a$ and $u$ must avoid $F$ and the path colours. This leaves at least

$$
x-(m+2)-2(t+(m+1)s)>2s
$$

options. If no desired cycle exists then $c(a,y)=c(u,y)\notin F$ for every such pair. Counting by $u$ gives more than $xs$ pairs. Counting by $y$ gives at most $xs$, because $c(a,y)$, when allowed, has at most $s$ neighbours at $y$. This also handles $m=0$, where the first path consists of one vertex.

See [the path invariant](Rainbow/Trail.lean) and [collision, Sparse.cycle and big_star](Rainbow/Star.lean#L73).

## 2. Local colour incidence and a charging rule

Assume $b\ge1$ is an integer, each colour has at most $A\le b^2$ edges, and each colour of $B$ has at most $b$ edges. These upper bounds hold on all subsets.

If every vertex of $U$ sees at most $q$ colours inside $U$, then

$$
2|U|\le2+3qb.
$$

Indeed, suppose a colour occupies $e$ edges on $v$ endpoints inside $U$. Then $2e\le \min(2b^2,v^2)$, giving $4e\le3bv$ by splitting at $2v=3b$. Now sum over the colours and use $\sum v\le q|U|$. See [low](Rainbow/Peel.lean#L45).

Take a vertex $v$ with more than $b$ neighbours in red, and write $R$ for its red neighbours. Red cannot belong to $B$. Write $U$ for the $B$-neighbours of $v$. If every $u\in U$ has at least $x/K$ edges into $R$ in a set $G$ of colours, then

$$
x|U|\le K |G| A .
$$

Indeed $U\cap R=\varnothing$, so each charged edge has just one endpoint in $U$. This is where the distinction between edges and oriented incidences matters. See [across](Rainbow/Counts.lean#L68) and [charge](Rainbow/Delete.lean#L15).

## 3. The square

Suppose there is no rainbow $C_4$. Work in any remaining set of $x>100b$ vertices. Section 1 with $m=1$ and $t=0$ gives a red star at $v$ with $|R|>\lfloor(x-5)/6\rfloor>b$. Fix a $B$-neighbour $u$ with $d=c(v,u)$ and put

$$
W=\{y\in R\mid c(u,y)\notin\{\mathrm{red},d\}\}.
$$

For distinct $y,z\in W$, the cycle $v,u,y,z,v$ implies that $c(y,z)$ is red, $d$, or $c(u,y)$. Thus each $y$ sees at most three colours inside $W$ and $2|W|\le2+9b$. At most $b$ edges from $u$ to $R$ have colour $d$. Hence at least $|R|-b-|W|\ge x/12$ of them are red. Section 2 gives the deletion inequality $x|U|\le12A$.

Delete $v$ and repeat with the **same** set of small colours. There are at most $5000 b^2$ edges when the process reaches at most $100b$ vertices. The removed edges cost at most $12A(1+\ln n)$ in total. The formal induction uses $1/x\le\ln x-\ln(x-1)$ at $x\ge2$ and treats orders zero and one separately. We have proved

$$
M(V,B)\le 5000b^2+12A(1+\ln n).
$$

The proof needs no hypothesis about triangles. See [square_low](Rainbow/Return.lean#L107), [square_delete](Rainbow/Delete.lean#L35), [harmonic](Rainbow/Harmonic.lean#L30) and [square_bound](Rainbow/Finite.lean#L14).

## 4. Cycles with forbidden colours

Fix $3\le\ell\le h$ and set $C=100h^4$. Allow $|F|\le h$ and take $B\cap F=\varnothing$. If there is no rainbow $\ell$-cycle avoiding $F$, then

$$
M(V,B)\le \tfrac12 C^2 b^2+8h^3 A(1+\ln n).
$$

To see this, start a deletion step with $x>Cb$. Temporarily remove every vertex incident with more than $b$ forbidden edges. There are at most $2hA/b\le2hb$ such vertices. Apply Section 1 to the remaining vertices with $m=\ell-3$, $s=\lfloor x/(2h^2)\rfloor$ and $t=b$. Its size condition follows from $2m+4\le h^2$ and $2hb+2b+2h+2\le10h^4b$. Thus, back in the original set, some nonforbidden red star has $|R|>x/(2h^2)>b$.

Start with $R_0=R$. To get $R_{i+1}$ remove from $R_i$ all vertices seeing at most $2h$ nonforbidden colours inside $R_i$. The removed set sees at most $3h$ colours internally, so Section 2 gives a loss at most $5hb$ per layer. In particular $|R_m|\ge|R|-5h^2 b$.

For a $B$-edge $vu$ of colour $d$, suppose $y\in R_m$ and $c(u,y)\notin F\cup\{\mathrm{red},d\}$. Start the path $v,u,y$ and add $m$ edges. At a vertex in $R_j$ with $j>0$, more than $2h$ nonforbidden colours lead into $R_{j-1}$. The used path colours together with red exclude at most $h$ colours. The colours of edges leading to vertices already visited exclude at most $h$ more. An admissible edge exists, and the final vertex joins $v$ in red. When $\ell=3$ this last step is immediate. The resulting cycle contradicts the hypothesis.

Consequently $u$ has at least $|R|-5h^2b-b\ge x/(4h^2)$ edges into $R$ in red or in $F$. Section 2 gives $x|U|\le4h^2(h+1)A\le8h^3A$. Deleting until at most $Cb$ vertices remain proves the bound.

The layers, including the final red edge, are formalized in [Return.lean](Rainbow/Return.lean). The two counts and the numerical slack are in [Delete.lean](Rainbow/Delete.lean#L66). The [protected ring theorem](Rainbow/Finite.lean#L48) uses the original order $n$ even when applied to a subset.

## 5. Packing the cycles and attaching trees

Here $B$ is the initial small palette with no exclusions. Write

$$
L=\tfrac12 C^2 b^2+8h^3 A(1+\ln n).
$$

A sufficient condition to force every pseudoforest on at most $h$ vertices is

$$
M(V,B)>L+20h^3 b^2+hn+hb.
$$

First peel $h$ layers from the whole graph with $F=\varnothing$, leaving $S_h\subseteq\cdots\subseteq S_0=V$. Each removed vertex has at most $2hb$ incident small edges at the time of removal. The vertex bound from Section 4 gives a loss at most $20h^2 b^2$ undirected edges per layer, with slack. We can thus afford the entire peeling process.

Build the cycles in $S_h$ one by one. Delete the **vertices** used by earlier cycles and exclude their **colours** from both the small palette and the new cycle. At most $hn$ further small edges disappear with the vertices, and at most $hb$ with the forbidden colours. The residual count still exceeds $L$. Section 4 supplies the next cycle, of the required length. This maintains rainbow distinctness across components as well as within each cycle.

After the cycles, add isolated roots and leaves in an order with each parent already present. A spare vertex in $S_h$ is available by applying the cycle supply to a triangle while excluding all occupied vertices. For leaves, keep all current images in $S_j$ and lower the index by one after each addition. The parent has more than $2h$ colours into $S_{j-1}$. The same two exclusions as in Section 4 leave a fresh vertex and a fresh colour. There are at most $h$ additions.

See [layer and edge accounting](Rainbow/Embed.lean), [cycle packing](Rainbow/EmbedRings.lean) and [force](Rainbow/Finite.lean#L58). To pass from an adjacency relation, [Components.lean](Rainbow/Components.lean) proves that uniqueness of the undirected cycle in each component implies every induced subgraph has at most as many edges as vertices. [EmbedGraph.lean](Rainbow/EmbedGraph.lean#L277) peels degree-zero and degree-one vertices until the remainder is a disjoint union of cycles. [Graph.lean](Rainbow/Graph.lean) transfers copies and thresholds, and treats connected graphs with equal edge and vertex counts directly.


## 6. A single integer budget

Let $f(k)=\sqrt{k^3/\ln k}$. Choose fixed positive integers $P,D$ and fixed nonnegative $R,T,U$ satisfying

$$
18R\le P,\qquad 24P(3T+1)\le D^2.
$$

Take $n=\lfloor f(k)/D\rfloor$, $b=\lfloor k/P\rfloor$, $p=\lfloor k/2\rfloor$ and $A=\lfloor n^2/k\rfloor+1$. Assign exactly $b$ edges to each of $p$ designated colours. Divide $\binom n2-pb$ by $k-p$, giving one extra edge to as many other colours as the remainder. For all sufficiently large $k$ we have $n\ge (U+2)k$, so the remainder to be divided is nonnegative. All colour classes have size at most $A$. A partition of the upper triangle of the adjacency matrix also proves existence of a symmetric colouring for every valid vector.

Here are the inequalities that handle integer rounding in [Budget.lean](Rainbow/Budget.lean#L215). For sufficiently large $k$, write $L=\ln k$. Then $L\ge\max(1,8P^2)$, $\ln n\le2L$, $D^2 L A\le2k^2$, $Un\le A$ and $k\le 2Pb$. In particular $A\le b^2$. We obtain

$$
P Rb^2\le k^2/18,\qquad
P\big(TA(1+\ln n)+Un\big)\le k^2/12,\qquad
Ppb\ge k^2/6.
$$

Thus the designated total $pb$ exceeds $Rb^2+TA(1+\ln n)+Un$.

| Pattern | $R$ | $T$ | $U$ | $P$ | $D$ |
|---|---:|---:|---:|---:|---:|
| Square | $5000$ | $12$ | $0$ | $100000$ | $10000$ |
| All pseudoforests of order at most $h$, for fixed $h\ge3$ | $C^2+20h^3+h$ | $8h^3$ | $h$ | $20C^2$ | $100h^2 C$ |

The first row contradicts the bound of Section 3. The second row meets the sufficient condition of Section 5 since $hb\le hb^2$. Here $C=100h^4$. The quantifier order in [simultaneous](Rainbow/Simultaneous.lean#L48) is important. After fixing $h$ and taking $k$ sufficiently large, **one** realizable vector forces all the target graphs. The graph can be chosen after the colouring. The images of *different* target graphs are allowed to overlap.

For any target so forced, a proposed eventual threshold $N\le n$ would have to realize this vector at order $n$ while avoiding that target. It follows that $N>\lfloor f(k)/D\rfloor$, equivalently $N>f(k)/D$ for integer $N$. The [upper proof](UPPER.md) gives existence of a threshold for each cyclic target. Taking the least such integer yields the asserted two-sided order. There is no inference of monotonicity from a single feasible or infeasible order.
