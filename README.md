# Prescribed colour counts force rainbow cycles

[中文说明](README.zh-CN.md) · [Lower bound](LOWER.md) · [Upper bound](UPPER.md) · [Claim audit](CLAIMS.md) · [Prior work](PRIORITY.md) · [Kernel transcript](verification/check.txt)

**For every fixed simple pseudoforest $H$ with at least one cycle,**

$$
g(H,k)=\Theta_H\!\left(\sqrt{\frac{k^3}{\ln k}}\right).
$$

A pseudoforest has at most one cycle in each connected component. Different components may have cycles of different lengths, and arbitrary trees and isolated vertices are allowed. In particular, the result applies to every fixed cycle and every connected unicyclic graph.

Here $g(H,k)$ is the least integer $N$ such that for **every** $n\ge N$, **every** ordered list of $k$ nonnegative colour counts summing to $\binom n2$ is realizable on $K_n$ without a rainbow copy of $H$. A rainbow copy uses different colours on every pair of its edges, even across components. Extra edges are allowed. [Wu and Yan's Definition 1.3](https://arxiv.org/pdf/2309.05606v1#page=2) uses infinity if no such $N$ exists.

## The square question

[Jun Yan's Warwick seminar, 19 May 2023, slide 31](https://warwick.ac.uk/fac/sci/maths/people/staff/yan/distribution_of_colours_in_rainbow_h-free_colourings.pdf#page=31) asked for the order of $g(C_4,k)$. Put $f(k)=\sqrt{k^3/\ln k}$. The proof gives, for all sufficiently large $k$,

$$
\frac{f(k)}{10000}<g(C_4,k)\le801 f(k).
$$

The key estimate concerns a designated set of small colours, each used at most $b$ times. Suppose no colour has more than $A\le b^2$ edges, with integer $b\ge1$. In any colouring of $K_n$ without a rainbow square, the designated colours together cover at most

$$
5000 b^2+12 A(1+\ln n)
$$

edges. The proof finds a vertex with many neighbours of one colour, bounds how many small-colour edges can meet that vertex, then deletes it. Prescribing enough small-colour edges violates this bound. A version that tolerates forbidden colours lets us choose successive cycles and still grow trees from their vertices.

There is also a **single realizable distribution** at $n=\lfloor f(k)/(10000h^6)\rfloor$ that forces every pseudoforest on at most $h$ vertices, for each fixed $h\ge3$ and all sufficiently large $k$. Each pattern has its own embedding.

## Checked statements

| Result | Lean 4 declaration |
|---|---|
| Undirected square, with no free graph parameter | [Graph.four_cycle](Rainbow/Four.lean#L13) |
| Every fixed simple cycle | [cycle_threshold](Rainbow/Threshold.lean#L179) |
| Connected graph with as many edges as vertices | [Graph.unicyclic_threshold](Rainbow/Graph.lean#L151) |
| At most one cycle per component, at least one overall | [Graph.component_threshold](Rainbow/Components.lean#L132) |
| A single budget forcing all bounded-order pseudoforests | [simultaneous](Rainbow/Simultaneous.lean#L48) |
| Finite counting and embedding estimates | [square_bound, cycle_bound, force](Rainbow/Finite.lean) |
| Every sufficiently large order, all budgets, no rainbow cycle | [upper](Rainbow/Upper.lean#L65) and [realize](Rainbow/Realize.lean#L179) |

The order of the upper bound and the triangle result were already proved by [Wu and Yan](https://arxiv.org/abs/2309.05606). This project proves both sides in Lean. Its upper argument adapts their cut construction with a different spending rule. The lower argument extends beyond the Gallai triangle setting. The [comparison](PRIORITY.md) identifies earlier formalizations as well. We make no claim of worldwide priority, a first formalization or optimal constants.

The broader question for all graphs of degeneracy two remains outside this proof. Two cycles in the same connected component, including cycles joined by a bridge, are not covered.

## Reproduce the checks

Use Git, Python 3.10+ and [elan](https://github.com/leanprover/elan). The toolchain is Lean 4.19.0, with mathlib at [c44e0c8](https://github.com/leanprover-community/mathlib4/tree/c44e0c8ee63ca166450922a373c7409c5d26b00b). [The manifest](lake-manifest.json) pins all nine packages. From a fresh checkout, fetch only the imported modules and their dependencies.

~~~sh
git clone https://github.com/QingCaiA/rainbow-cycle-budgets.git
cd rainbow-cycle-budgets
lake exe cache get Mathlib.Algebra.BigOperators.Group.Finset.Basic Mathlib.Algebra.BigOperators.Ring.Finset Mathlib.Algebra.Order.BigOperators.Group.Finset Mathlib.Analysis.SpecialFunctions.Log.Basic Mathlib.Data.Finset.Card Mathlib.Data.Finset.Max Mathlib.Data.Finset.Prod Mathlib.Data.Finset.Range Mathlib.Data.Finset.Union Mathlib.Data.Fintype.Basic Mathlib.Data.Fintype.Card Mathlib.Data.Nat.Choose.Basic Mathlib.Data.Nat.Find Mathlib.Tactic.Linarith Mathlib.Tactic.Ring
python verify.py
~~~

The verifier uses only the Python standard library. For a compatible existing dependency cache, run `python verify.py --packages PATH_TO_PACKAGES` with the directory holding the pinned package checkouts and build artifacts. Add `--record` to write the transcript after success. The recorded verification used this cache mode. It recompiles every local source into an empty temporary directory with one Lean process at a time, then runs [Audit.lean](Audit.lean) and [Replay.lean](Replay.lean). With a standard Lake checkout the individual checks can also be run as follows.

~~~sh
lake build
lake env lean -j1 -DwarningAsError=true Audit.lean
lake env lean -j1 -DwarningAsError=true --run Replay.lean
~~~

[Recorded result](verification/check.txt#L838) for the fresh build and kernel replay on 12 December 2026

* 28 library modules, 150 explicitly named public theorems and lemmas
* 563 declarations replayed, including 447 theorem declarations counting private and generated lemmas
* Axiom union `propext`, `Classical.choice` and `Quot.sound`
* [SHA-256 list of verification inputs](verification/check.txt#L870)

AI-assisted research note prepared with OpenAI Codex. The Lean proofs were kernel checked. The research has not been peer reviewed.
